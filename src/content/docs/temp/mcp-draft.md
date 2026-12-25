---
title: MCP draft
---

# Pattern

## Servers

- tool: it is an action `server.registerTool(name, config, handler)`
  - config: `{description, inputSchema: Zod schema, annotations: { readOnlyHint, destructiveHint, idempotentHint}}`
    - invalid input from client: The SDK rejects the arguments before your handler runs
  - handler:
    - happy path: return content list `[{type: 'text'/'image'/'audio', text}]`
    - sad path: `{content, isError: true}`
- Logging, progress, and cancellation:
  - progress, logging, and the cancellation signal — live on `ctx.mcpReq`
  - Progress handler (emits 'notifications/progress' each step)
    1. Client calls tool with `_meta.progressToken`. When client pass `onprogress` callback, SDK puts `progressToken`
    2. Handler reads `ctx.mcpReq._meta?.progressToken`. undefined 'progressToken' when client do not pass 'onprogress()'
    3. For each step: `ctx.mcpReq.notify({ method: 'notifications/progress', params: { ... } })`
    4. Return final result
  - Abort (cooperative cancellation via `AbortSignal`):
    - `ctx.mcpReq.signal` is an `AbortSignal`. The SDK aborts it when:
      - the client sends `notifications/cancelled`, or
      - the connection drops
    - handler loop checks `signal.aborted` → true → stop early and return (or throw)
    - Check before each unit of work. Cancellation is cooperative — the SDK doesn’t kill your loop; you must stop.
    - NOTE: Pass the same signal into I/O: `fetch(url, { signal: ctx.mcpReq.signal })`
      - if aborted, `fetch()` promise rejects with `AbortError`.
  - Log to the client: Deprecated. Log to stderr (stdio servers) or use OpenTelemetry instead.
  - Server Log:
    - your code logs:
      - Winston logger (all levels → `stderr`, so stdio MCP stays clean)
      - stdout is reserved for MCP JSON-RPC on stdio
    - SDK diagnostics:
      - Route SDK internal 'debug' & 'warn' logs by using 'logger' key `McpServer(..., { logger: mcpLogger })`
      - `mcpLogger = {debug, warn}`
- Elicitation
  - Pattern: multi-round-trip elicitation (`inputRequired`). The handler can run twice
  - Unlike older version, server do not `await` elicit input; it returns the ask, client retries
  - Deprecated: mode: url (only 'form' (default) is valid); sampling (asking client's LLM), root (access to clients data)
  - mental model:
    - call tool → no answer? return "please fill this form"
    - call tool again (same args + form answer) → use answer → delete → final result
  - Round 1 (ASK):
    1. Read input response for key 'justification': `inputResponse(ctx.mcpReq.inputResponses, "justification")`
    2. `kind` is "missing" → user hasn’t answered yet.
    3. Return input required (`elicitation/create`): `return inputRequired({ inputRequests: { justification: inputRequired.elicit({ message, requestedSchema: zod schema})}})`
    4. Not final tool result. The host shows the form; the client will **retry** the same `tools/call` with the answer attached
  - Round 2 (ACT):
    1. Same handler runs again; now key is present: `inputResponses.justification`
    2. `kind` is 'elicit'
    3. if 'action' is 'cancel' or 'reject' -> stop execution; no failure; do not return 'isError: true'
    4. validate the form schema: `acceptedContent(ctx.mcpReq.inputResponses, "justification", deleteJustificationSchema)`
    5. validate the business rule -> fails -> normally not an error; ; do not return 'isError: true'
- Elicitation (multi-round flow) + `requestState` + Codec
  - `inputResponses` are per round only (replaced, not accumulated). Anything you learned earlier must be put into `requestState` yourself.
  - Pattern/Flow (destination -> nights):
    - Round 1: `state=undefined`. return `inputRequired({ …, requestState: mint({ step: "awaiting-destination" }) })`
    - Round 2: (client echoes `requestState`). Reads destination & returns `inputRequired({ …, requestState: mint({ step: "awaiting-nights", destination }) })`
    - Round 3: `state = { step: "awaiting-nights", destination: "Lisbon" }` finish using `state.destination` + nights
  - Why codec?:
    - requestState round-trips through the client. On the way back it is untrusted — a client could edit it
    - Codec signs the payload so tampering fails verify (and SDK rejects it)
    - It’s signed, not encrypted — don’t put secrets in the payload.
- resource: read-only (file, database row) `server.registerResource(name, URI, metadata, callback)`
  - metadata: `{title, description, mimeType: "text/markdown"}`
  - callback: `(uri) => {contents: [uri, mineType, text]}`. Here 'contents' is plural
  - `resources/list`: advertises URI with metadata
  - `resources/read` on URI runs the callback
  - resource template: `new ResourceTemplate(template, {list})` registers a whole URI pattern instead of one URI
    - unbounded: never appears in 'resources/list' since nothing to enumerate `ResourceTemplate('users://{userId}/profile', { list: undefined })`
      - `resources/templates/list` → still shows products://{id}
    - bounded: `ResourceTemplate('teams://{teamId}/roster', { list: async () => ({ resources: [{ uri, name}, ...]})`
    - callback: `(uri, { ...args }) => ...`
- skills: `(await loadSkills(skillsRoot)).attach(server)`
  - Pattern:
    - Skills live on disk as folders with SKILL.md (+ optional references)
    - `loadSkills(skillsRoot)` builds a catalog once. MCP stores metadata per skill file (SKILL.md):
      - path: relative path under 'skillsRoot' folder: 'skill://acme/billing/refunds/SKILL.md', 'skill://git-workflow/SKILL.md'
      - digest: content hashes (checksums) at load time. On 'resources/read', SDK re-reads file and checks it still matches; if you edited the file without `await SkillCatalog.reload()`, the read fails instead of serving unverified bytes
      - frontmatter: the YAML header in SKILL.md (name, description). That’s what clients see in 'skills/list'
    - `SkillCatalog.attach(server)` publishes them on that MCP server as skill://… resources
    - Clients list skills with `skills/list` and read each file with `resources/read`
  - `reload()`:
    - `await skills.reload(); => { added: [], removed: [], changed: [], listChanged: false }`
    - If the rescan fails, `reload()` rejects and the old catalog keeps serving.
    - A server that stays connected (on stdio, or in stateful 2025-11-25 HTTP session) then sends its clients `notifications/resources/list_changed` itself
    - it only applies to HTTP `createMcpHandler`; stdio notifies attached clients automatically.
    - 'listChanged' stays false for body-only edits. It’s true only when a skill is added/removed or name / description in the frontmatter changes.
  - `SkillSource`: (per-caller skills; Unlike `loadSkills` (one fixed folder catalog))
    - Pattern:
      - `skillEntry(skillPath, files: Record<fileName, fileContent>)` builds skill metadata (URI, digests, frontmatter)
      - Get Context from 'ctx.mcpReq.envelope.clientInfo.name' or 'ctx.http.authInfo'
      - Define `skillsFor(ctx: ServerContext): Skill[]`
      - `SkillSource` methods (`list / get / read / listResources`) all go through `skillsFor`
        - list → skills/list (Client asks “what skills exist?”)
        - get → skills/get (Client asks for one skill’s metadata)
        - read -> resources/read (there is no skills/read)
        - listResources -> resources/list. Optional; if omitted, skills don’t show up there
      - `new SkillsExtension({ source }).attach(server)` publishes it
    - Note: only one skills extension per server — folder loadSkills and SkillSource can’t both attach.
- prompts
  - Skills = packaged how-to docs the agent can load. APIs: skills/list, skills/get, then resources/read
  - Prompts = ready-made message templates the host can fill and send to the model. APIs: prompts/list, prompts/get
  - `server.registerPrompt(name, config, callback)`
    - config: `{description, argsSchema: Zod schema describing the arguments}`
    - callback: return messages `messages: [{role, content: {type:'text', text}}]`. role: 'user' or 'assistant'
  - pattern: prompt + completable
    1. Wrap one arg with `completable(schema, suggestFn)`
    2. Client types into that field → sends `completion/complete` with the partial value
    3. SDK runs `suggestFn(value)` → returns matching suggestions
    4. Client picks a value → `prompts/get` with full args → your callback returns messages
- Server Error:
  - Return `isError: true` from a tool handler to report a failure the model should see. (Recommended)
  - Inside tool handler - `throw new Error('...')`: SDK catches and converts it to same `isError: true `shape.
  - Error class:
    - Unlike tool - resource, prompt, and completion callbacks have no isError channel
    - base class: `throw new ProtocolError(ProtocolErrorCode, message)`
    - `ResourceNotFoundError(uri, message?)` subclass of 'ProtocolError'
  - Choose between tool error and protocol error:
    - Model drives `tools/call`, so a failure it can recover from — a missing record, a bad argument, a transient upstream fault — belongs in `isError: true` with a message that names the fix
    - The host application drives `resources/read`, `prompts/get`, and `completion/complete`, so failures there are protocol errors addressed to the caller's code.
- Context
  - Flow:
    1. Client calls something like skills/list or resources/read.
    2. Transport delivers that JSON-RPC request to your McpServer.
    3. SDK builds a ServerContext for that request (ctx.mcpReq, optional ctx.http, etc.).
  - On modern protocol, the request carries `_meta` envelope. The SDK lifts it to `ctx.mcpReq.envelope`, which can include `clientInfo` (name/version from the client)
  - `ctx` is passed as second argument to tools and resources call
  - `ctx.mcpReq.envelope`: “who is this client (protocol identity)?”.
    - On the 2026 protocol, each request can carry reserved `_meta` fields. The SDK pulls those out into envelope.
    - Typical contents: client name/version, capabilities, protocol version
  - `ctx.http.authInfo`: “who is this user (authenticated)?”
    - Only exists on HTTP transports, and only after your server validated a token (Bearer/OAuth). Then the SDK puts the verified result on ctx.http.authInfo.
    - Contents: token, clientId, scopes ["refund": "read"], expiresAt
    - On stdio server, ctx.http is usually undefined.

## Serving

- Serve over stdio
  - `serveStdio` boots MCP server factory over stdio process
  - Client starts the server. Server/Node process does not stay running on its own waiting for connections.
    - Client/parent owns the pipes: write JSON-RPC to server/child's stdin; read from server/child's stdout
  - 'console.log' breaks the protocol. Client sees garbage mixed into messages and can fail to parse or disconnect.
  - When the client is done, it closes its write end of the pipe → the child’s stdin hits EOF → StdioServerTransport closes → with no other keep-alives, that Node process exits. The client process keeps running; only the spawned MCP server goes away.
  - Stdio pattern = long-lived session; one process per client session; stateful connection
    - The client starts node dist/index.js once, keeps stdin/stdout open, and sends many JSON-RPC messages on that same process: initialize → tools/list → tools/call → resources/read → ...
    - “When the client is done” means the session ends, for example:
      - you Disconnect / quit Inspector
      - Cursor stops or reloads the MCP server
      - Inspector CLI finishes its one-shot run and exits
  - Auth: usually none (local)
  - Mental Model:
    - client opens a two-way pipe to a helper program; Not a daemon listening on a port
    - One client connection = one server process lifetime
    - stdout = protocol only; stderr = human logs
- `npx @modelcontextprotocol/inspector node dist/index.js` spawns 'node dist/index.js' as the server instance, talks to it over stdio(, and opens a UI)
- Serve over HTTP
  - Unlike stdio patter, here the server is a normal web process that already listens on a port.
  - Client sends HTTP requests (POST /mcp (one JSON-RPC msg)) to a URL
  - Auth: Often Bearer / OAuth → `ctx.http.authInfo`
  - Stateless (per-request) HTTP — common modern shape:
    1. Client POSTs one JSON-RPC message
    2. Handler runs factory() → fresh (or request-scoped) McpServer
    3. `PerRequestHTTPServerTransport` lives for that exchange only
    4. Response goes back as JSON (or upgrades to SSE if the server streams progress / notifications)
    5. That micro-transport closes when the HTTP exchange ends
  - Session-ish HTTP (Legacy):
    - It keep a session id / SSE listen stream open so the server can push `list_changed` etc

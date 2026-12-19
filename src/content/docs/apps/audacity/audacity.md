---
title: Audacity 3.7.9
---

- PlayHead / Recording Head: vertical marker
- Timeline: master time ruler at the top
- Track: a full horizontal audio lane
- Clip: a distinct block of audio inside a track
- Region: A highlighted selection of time (creates loop)/audio

## Actions

| keyboard/mouse             | action       |
| -------------------------- | ------------ |
| `R`                        | record       |
| `spaceBar`                 | play / pause |
| PlayHead + `cmd + I`       | split clip   |
| multiple clips + `cmd + J` | join clips   |
| double click a clip        | select clip  |

## Clean Audio

1. Effect -> Vol & Compression -> Normalize ![Normalize](./normalize.png)
2. Effect -> EQ & filters -> Filter Curve EQ ![Filter Curve EQ](./filter-curve-eq.png)
3. Effect -> Legacy -> Legacy Compressor -> User Presents -> Ritesh ![Legacy Compressor](./legacy-compressor.png)
4. Effect -> OpenVINO AI effect -> Noise Suppression ![Noise Suppression](./noise-suppression.png)

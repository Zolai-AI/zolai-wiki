# Zolai Tone System

> **Canonical reference**: [linguistics/phonetics_ipa.md](../linguistics/phonetics_ipa.md)
> This file is a short summary. For IPA tone letters, Chao numbers, grapheme mappings, and implementation rules, use the canonical reference.

## Overview

Zolai (Tedim) is a tonal language. Tone distinguishes meaning even when spelling is identical.

## Practical 4-Tone Model

| Tone | Label | IPA (approx.) | Chao | Description | Example (analysis) |
|---|---|---|---|---|---|
| T1 | High | ˥ | 55 | High level | `ká` |
| T2 | Mid | ˧ | 33 | Mid level | `kā` |
| T3 | Low | ˩ | 11 | Low level | `kà` |
| T4 | Falling | ˥˩ | 51 | High falling | `kâ` |

> IPA/Chao marks are analysis notation; ordinary Zolai text usually leaves tone unmarked.

## ZVS Extended Analysis

ZVS/ZCLS sources describe a more detailed 14-toneme system combining pitch and length/contour. Use the canonical reference for the full map and status notes.

## Minimal Pair Example

- `van` (Mid-Low/short) = thin
- `ván` (High/long, analysis) = sky

## Implementation Notes

- Do not guess tone from plain text alone unless a labeled model/data source exists.
- Store tone as explicit metadata (`T1..T4`, `P1S..`, or Chao) when available.
- For TTS/ASR, keep segmental IPA and tone labels separate fields.

## Sources

- `zolai-wiki/linguistics/phonetics_ipa.md`
- `zolai-wiki/grammar/phonology_complete.md`
- `data/reference/grammar/lesson_02_Tone_Sandhi_Tedim_Zomi_Toponyms.md`

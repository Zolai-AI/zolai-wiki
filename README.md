# Zolai Wiki — Knowledge Base
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-blue.svg)

Authoritative knowledge base for Tedim Zolai (ZVS 2018) language.

## Contents
| Category | Files | Description |
|----------|-------|-------------|
| `grammar/` | 20+ | Grammar rules, patterns, tone system |
| `vocabulary/` | 15+ | Domain vocabulary, compound words |
| `linguistics/` | 5+ | Linguistic analysis, phonology |
| `culture/` | 12+ | Cultural context, customs |
| `translation/` | 8+ | Translation patterns, examples |

## Key Documents
| File | Description |
|------|-------------|
| `grammar/tone_system.md` | 4-tone system (T1-T4) + 19 sandhi rules |
| `grammar/Zolai_Grammar_Vol1.md` | Complete grammar reference |
| `grammar/Zolai_Sinna.md` | Language learning textbook |
| `vocabulary/compound_words_reference.md` | 30+ compound words |
| `grammar/article_analysis_tangthu.md` | Full interlinear glossing |
| `grammar/article_analysis_hehhuai.md` | Poem analysis with glossing |
| `grammar/biography_analysis_tual_khaw_mang.md` | Biography with vocabulary |

## Zolai Language Quick Reference

### 4 Tones (like Chinese)
| Tone | Name | Example | Meaning |
|------|------|---------|---------|
| T1 | High | khem | lie/deceive |
| T2 | High Falling | (sandhi only) | — |
| T3 | Low | khem | thin/weak |
| T4 | Creaky | zu | rain (with guah-) |

### Tone Sandhi (19 rules)
- T1 + T3 → T2 + T3
- T3 + T1 → T2 + T1
- T3 + T3 → T2 + T3
- T3 + T4 → T3 + T2
- T4 + T1 → T4 + T1 (unchanged)

### ZVS 2018 Forbidden Forms
| Forbidden | Correct | Meaning |
|-----------|---------|---------|
| pathian | pasian | God |
| ram | gam | earth/land |
| fapa | tapa | life/son |
| bawipa | topa | Lord |
| siangpahrang | kumpipa | Savior |
| cu/cun | tua | that (conj) |
| suah | suahtakna | holiness |
| nunnak | nuntakna | life |

### Core Grammar
- **Word order**: SOV (Subject-Object-Verb)
- **Ergative**: `in` marks transitive agent
- **Negation**: `kei` (all persons), `lo` (literary, standalone)
- **Questions**: `hiam` (yes/no), `diam` (rhetorical), `bang hang` V S `hiam` (content)
- **Future**: `ding`, neg: `kei ding`
- **Pronouns**: `a` (agreement before verb), `amah` (emphasis standalone)

## Data Sources
All content derived from:
- Bible parallel corpus (31,102 verses, EN↔ZO)
- Zolai Sinna (language textbook)
- Zolai Grammar Vol 1
- ZVS 2018 Standard Format
- /Zomi online resources
-  dictionary (trilingual)
- Zomi Daily corpus (modern)

## Related Projects
- **zolai-core**: Python toolkit + RAG brain
- **zolai-web**: Learner platform (Next.js)
- **zolai-datasets**: Corpora & datasets
- **MCP server**: native route in **zolai-core** — https://mcp.zolai.space/mcp (`zolai-mcp-server` is the legacy Worker)
- **zolai-landing**: https://zolai.space

## License
MIT — All content open source for Zomi language preservation.

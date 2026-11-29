# Zolai (Tedim) Phonetics & IPA Reference

> Canonical reference for Zolai/Tedim sound, spelling, and tone notation.  
> Purpose: give writers, developers, TTS/ASR systems, and language learners a single IPA-aware map for Zolai graphemes and tones.  
> Sources: ZVS/ZCLS conventions, `grammar/phonology_complete.md`, `linguistics/tedim_pau_language_reference.md`, `grammar/tones.md`, Zolai Sinna/Zolai Gelhmaan Bu notes.  
> Last updated: 2026-05-14

---

## 1. Scope and Conventions

- **Language**: Zolai / Tedim (ISO 639-3: `ctd`, Glottolog: `tedi1235`).
- **Orthography**: Latin-based Zolai alphabet. Spelling is largely phonemic, but tone is only partly marked in ordinary text.
- **IPA**: International Phonetic Alphabet. IPA values below are broad/phonemic unless noted.
- **Tone**: Zolai is tonal. Everyday orthography usually leaves tone unmarked; tone is disambiguated by context, doubled vowels in some forms, or explicit analysis notation.

When sources disagree, prefer this file's **grapheme inventory** and mark tone details as **analysis notation** rather than ordinary spelling.

---

## 2. Consonant Inventory

### 2.1 Single Consonants

| Grapheme | IPA | Type | Voicing | Place | Manner | Example | Gloss |
|---|---|---|---|---|---|---|---|
| `b` | /b/ | consonant | voiced | bilabial | plosive | `bu` | book/rice |
| `c` | /t͡ɕ/ ~ /t͡s/ | consonant | voiceless | alveolo-palatal/alveolar | affricate | `ci` | salt (dialectal/loan realization varies) |
| `d` | /d/ | consonant | voiced | alveolar | plosive | `dam` | cultivate |
| `f` | /f/ | consonant | voiceless | labiodental | fricative | `falam` | Falam (loan/name) |
| `g` | /ɡ/ | consonant | voiced | velar | plosive | `gam` | country |
| `h` | /h/ | consonant | voiceless | glottal | fricative | `hi` | this/is |
| `j` | /d͡ʒ/ | consonant | voiced | postalveolar | affricate | `jek` | lean (loan/rare) |
| `k` | /k/ | consonant | voiceless | velar | plosive | `ka` | I |
| `l` | /l/ | consonant | voiced | alveolar | lateral approximant | `la` | song/month |
| `m` | /m/ | consonant | voiced | bilabial | nasal | `ma` | front |
| `n` | /n/ | consonant | voiced | alveolar | nasal | `na` | you |
| `p` | /p/ | consonant | voiceless | bilabial | plosive | `pa` | father/male |
| `r` | /r/ ~ /ɾ/ | consonant | voiced | alveolar | trill/tap | `rua` | bamboo |
| `s` | /s/ | consonant | voiceless | alveolar | fricative | `sa` | meat/animal |
| `t` | /t/ | consonant | voiceless | alveolar | plosive | `ta` | son/child |
| `v` | /v/ | consonant | voiced | labiodental | fricative | `va` | go |
| `z` | /z/ | consonant | voiced | alveolar | fricative | `zo` | Zomi/Zolai |

> **Notes**
> - `c`, `f`, `j`, `q`, `r`, `w`, `x`, `y` appear in loans, names, or dialectal forms. In native Zolai orthography, `c` is rare and often represented by `ch`/`s` depending on source; treat with care.
> - `r` is commonly a tap [ɾ] in casual speech and trill [r] in careful speech.

### 2.2 Digraphs and Multigraphs

| Grapheme | IPA | Type | Notes | Example | Gloss |
|---|---|---|---|---|---|
| `ng` | /ŋ/ | nasal | velar nasal; very common syllable initial/coda | `ngai` | love |
| `ph` | /pʰ/ | aspirated plosive | aspirated bilabial | `pha` | good/beautiful (context) |
| `th` | /tʰ/ | aspirated plosive | aspirated alveolar | `tha` | new/kind (context) |
| `kh` | /kʰ/ | aspirated plosive | aspirated velar | `kha` | bitter (context) |
| `ch` | /t͡ʃʰ/ or /t͡ɕʰ/ | aspirated affricate | postalveolar/alveolo-palatal; realization varies by dialect | `cha` | tea/eat (context) |
| `hs` | /sʰ/ ~ /ʃ/ | fricative/cluster | source-dependent; treat as special cluster in legacy texts | `hsa` | (archaic/loan) |
| `hl` | /l̥/ ~ /hl/ | voiceless lateral | voiceless lateral onset in some analyses | `hla` | month/moon (variant) |
| `hm` | /m̥/ ~ /hm/ | voiceless nasal | voiceless bilabial nasal onset | `hmuh` | see (variant) |
| `hn` | /n̥/ ~ /hn/ | voiceless nasal | voiceless alveolar nasal onset | `hnih` | two (variant) |

> **TTS/ASR rule**: when tokenizing, match multigraphs before single letters: `ng`, `ph`, `th`, `kh`, `ch`, `hs`, `hl`, `hm`, `hn`.

### 2.3 Marginal/Loan Letters

| Grapheme | IPA | Status | Example |
|---|---|---|---|
| `q` | /k/ | loan/foreign | `Quran` |
| `w` | /w/ | loan/foreign | `week` |
| `x` | /ks/ or /z/ | loan/foreign | `X-ray` |
| `y` | /j/ | loan/foreign/glide | `Yangon` |

---

## 3. Vowel Inventory

### 3.1 Monophthongs

| Grapheme | IPA | Height | Backness | Rounding | Example | Gloss |
|---|---|---|---|---|---|---|
| `a` | /a/ | open | central | unrounded | `pa` | father |
| `e` | /e/ | close-mid | front | unrounded | `ne` | you (obj, context) |
| `i` | /i/ | close | front | unrounded | `inn` | house |
| `o` | /o/ ~ /oʊ/ | close-mid | back | rounded | `zo` | Zomi |
| `u` | /u/ | close | back | rounded | `nu` | mother |

### 3.2 Vowel Length / Double Vowels

Double vowels are written in Zolai and may indicate length, a tone contrast, or a lexical distinction depending on the word and source.

| Grapheme | IPA (broad) | Notes | Example | Gloss |
|---|---|---|---|---|
| `aa` | /aː/ | long/contrastive A | `laan` | (context-dependent) |
| `ee` | /eː/ | long/contrastive E | `teel` | (context-dependent) |
| `ii` | /iː/ | long/contrastive I | `ziing` | (context-dependent) |
| `oo` | /oː/ | long/contrastive O | `zoo` | (context-dependent) |
| `uu` | /uː/ | long/contrastive U | `tuum` | (context-dependent) |

> **Caution**: Do not assume every doubled vowel is only length. In ZVS tone analysis, long/short interacts with pitch.

### 3.3 Diphthongs and Vowel Sequences

| Grapheme | IPA (broad) | Notes | Example |
|---|---|---|---|
| `ai` | /ai/ | diphthong/sequence | `zai` |
| `au` | /au/ | diphthong/sequence | `hau` |
| `ei` | /ei/ | diphthong/sequence | `nei` |
| `ia` | /ia/ | sequence | `sia` |
| `ua` | /ua/ | sequence | `tua` |
| `ui` | /ui/ | sequence | `mui` |
| `oi` | /oi/ | sequence | `loi` |

---

## 4. Tone System

Zolai is tonal. There are two useful ways to describe tone:

1. **Practical pedagogy**: 4 pitch categories (high, mid, low, falling/contour) — easy for learners.
2. **ZVS analysis**: 14-toneme system combining pitch levels and length/contour — useful for linguistic analysis and TTS labeling.

### 4.1 Practical Tone Categories

| Label | Description | IPA Tone Letter (approx.) | Chao Tone Number (approx.) | Example | Gloss |
|---|---|---|---|---|---|
| `T1` High | high level | ˥ | 55 | `ká` (analysis) | context-dependent |
| `T2` Mid | mid level | ˧ | 33 | `kā` (analysis) | context-dependent |
| `T3` Low | low level | ˩ | 11 | `kà` (analysis) | context-dependent |
| `T4` Falling | high-to-low / falling | ˥˩ | 51 | `kâ` (analysis) | context-dependent |

> IPA tone letters and Chao numbers are **analytical notation**. Ordinary Zolai spelling usually does not write them.

### 4.2 ZVS 14-Toneme Analysis (Reference)

| Toneme | Pitch | Length/Contour | Suggested IPA | Notes |
|---|---|---|---|---|
| P1S | High | Short | ˥ | |
| P1L | High | Long | ˥ː | |
| P2S | Mid-High | Short | ˦ | |
| P2L | Mid-High | Long | ˦ː | |
| P3S | Mid-Low | Short | ˨ | |
| P3L | Mid-Low | Long | ˨ː | |
| P4S | Low | Short | ˩ | |
| P4L | Low | Long | ˩ː | |
| C1 | Contour | Falling | ˥˩ | |
| C2 | Contour | Rising | ˩˥ | |
| C3 | Contour | Mid-falling | ˧˩ | |
| C4 | Contour | Mid-rising | ˩˧ | |
| C5 | Contour | High-falling-short | ˥˧ | source-dependent |
| C6 | Contour | Low-rising-short | ˨˦ | source-dependent |

> **Status**: The exact 14-toneme labels vary across sources. Treat this table as an analysis map; confirm with primary ZVS/ZCLS materials before using in production TTS training labels.

### 4.3 Tone in Orthography

- **Unmarked in normal text**: `van` can mean different things by tone.
- **Double vowel**: sometimes indicates length and may correlate with tone.
- **Context**: particles like `hi`, `hiam` affect prosody.
- **Analysis markup**: use Chao tone letters or `T1..T4`/`P1S..` in linguistic data, not in user-facing spelling unless explicitly requested.

---

## 5. Syllable Structure

Canonical shape:

```text
(C)(C)V(V)(C)(T)
```

- **C**: consonant
- **V**: vowel
- **T**: tone (phonological, usually unmarked)

Examples:

| Word | Syllables | Onset | Nucleus | Coda | IPA (broad) | Gloss |
|---|---|---|---|---|---|---|
| `ka` | ka | k | a | - | /ka/ | I |
| `inn` | inn | - | i | nn/n | /in/ | house |
| `ngai` | ngai | ng | ai | - | /ŋai/ | love |
| `khua` | khua | kh | ua | - | /kʰua/ | village |
| `zawn` | zawn | z | aw | n | /zau̯n/ (approx.) | (context) |

---

## 6. Pronunciation Rules for Implementers

1. **Longest-match tokenization**: recognize `ng`, `ph`, `th`, `kh`, `ch`, `hl`, `hm`, `hn`, `hs` before single letters.
2. **Apostrophe**: treat apostrophe as glottal stop marker/separator when present; do not drop silently.
3. **Case-insensitive mapping**: `Ngai`, `NGAI`, `ngai` map to same phonemes.
4. **Unknown graphemes**: preserve in output and mark as `unknown` for TTS/ASR; do not guess silently.
5. **Tone**: unless an explicit tone field exists, produce segmental IPA and leave tone unspecified or `T?`.
6. **Punctuation**: keep punctuation separate from phoneme tokens.
7. **Loanwords**: allow `f, j, q, w, x, y` passthrough mappings.

---

## 7. Machine-Readable Mapping

The canonical machine-readable map should live alongside code as JSON:

- `zolai-core/data/phonetics/zolai_phonetics.json` — grapheme-to-IPA, digraphs, tone labels, examples.
- `zolai-core/zolai/foundation/phonology.py` — runtime helpers using the same inventory.

Minimum schema:

```json
{
  "language": "ctd",
  "name": "Zolai/Tedim",
  "graphemes": [{"grapheme": "ng", "ipa": "ŋ", "type": "digraph"}],
  "tones": [{"id": "T1", "label": "High", "ipa": "˥", "chao": "55"}]
}
```

---

## 8. Known Gaps

- Primary ZVS 2018 tone chart should be digitized and linked with page-level provenance.
- Dialectal variation (Tedim, Tonzang, etc.) needs per-dialect IPA notes.
- Minimal-pair audio corpus is needed for TTS tone training.
- `c/ch/j/r` realizations need recorded evidence.

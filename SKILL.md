---
name: obsidian-spaced-repetition-skill
description: |
  Turn Obsidian notes into spaced-repetition flashcard decks ready for inline
  review. Parses user notes to generate single-line, multi-line, bidirectional,
  and cloze-deletion cards following the syntax of the obsidian-spaced-repetition
  plugin (2 400+ stars). Organizes cards into hierarchical decks, suggests
  review schedules, and outputs Obsidian-native markup users can paste back
  into their vault.
---

# Obsidian Spaced Repetition Card Builder

Generate inline spaced-repetition flashcards from Obsidian notes using the
card syntax of the
[obsidian-spaced-repetition](https://github.com/st3v3nmw/obsidian-spaced-repetition)
plugin by Stephen Mwangi.

**Provenance**

- Original plugin: https://github.com/st3v3nmw/obsidian-spaced-repetition
- Discovery source: https://www.reddit.com/r/ObsidianMD/comments/xlddgs/obsidian_spaced_repetition_plugin/
- Plugin docs: https://www.stephenmwangi.com/obsidian-spaced-repetition/

## Inputs

| Input | Required | Description |
|---|---|---|
| Obsidian notes / study material | yes | One or more `.md` files, pasted text, or uploaded documents (PDF, DOCX, TXT) containing the material to convert into flashcards |
| Deck tag | no | Obsidian tag for the target deck, e.g. `#flashcards/biology/cell-division` (default: `#flashcards`) |
| Card types | no | Which card types to generate: `basic`, `reversed`, `cloze`, or `all` (default: `all`) |
| Difficulty level | no | `recall` (definitions, facts), `understanding` (relationships, explanations), or `application` (analysis, edge cases) -- default: `understanding` |
| Number of cards | no | Approximate target count (default: auto, ~3--5 per major concept) |
| Language | no | Output language; defaults to the language of the source material |

## Workflow

### Step 1 -- Extract and Analyze Source Material

Read the uploaded notes or pasted text. Identify:

- Major concepts, definitions, and key relationships
- Hierarchical structure (headings, sections, subsections)
- Existing flashcards (lines containing `::`, `:::`, `?`, `??`, or cloze
  markers) -- do not duplicate these
- Language and domain

If the source is a PDF, DOCX, or plain text, convert to clean markdown first,
preserving heading structure.

### Step 2 -- Generate Flashcards

Produce flashcards using the plugin's native syntax:

**Single-line basic** (separator `::`):
```
What is the powerhouse of the cell?::The mitochondrion
```

**Single-line bidirectional** (separator `:::`):
```
Mitochondria:::Powerhouse of the cell
```

**Multi-line basic** (separator `?`):
```
Explain the process of cellular respiration
in terms of its three main stages.
?
1. Glycolysis (cytoplasm): glucose -> 2 pyruvate
2. Krebs cycle (mitochondrial matrix): pyruvate -> CO2 + electron carriers
3. Oxidative phosphorylation (inner membrane): electron carriers -> ATP
```

**Multi-line bidirectional** (separator `??`):
```
Aerobic respiration net ATP yield
??
~30-32 ATP per glucose molecule
```

**Cloze deletion** (using `==highlight==`):
```
The first law of thermodynamics states that energy cannot be ==created== or ==destroyed==, only ==transformed==.
```

Card type selection by difficulty:

- **recall**: prefer single-line basic cards for definitions and facts
- **understanding**: mix of basic, reversed, and single-cloze cards
  exploring relationships
- **application**: multi-line cards with scenarios, multi-cloze cards
  requiring synthesis

### Step 3 -- Organize into Decks

Group cards under the requested deck tag. If the source has clear sections,
create sub-decks using hierarchical tags:

```
#flashcards/biology/cell-division

What triggers the S phase of the cell cycle?::Cyclin-dependent kinases (CDKs) activated by cyclin binding

What are the four phases of mitosis in order?::Prophase, metaphase, anaphase, telophase (PMAT)

#flashcards/biology/genetics

A section of DNA that codes for a protein is called a::Gene
```

### Step 4 -- Quality Check

Before output, verify every card against these principles (drawn from the
plugin's recommended study practices and Wozniak's 20 Rules):

1. **Atomic**: one concept per card; no compound questions
2. **Self-contained**: each card understandable without the source or other cards
3. **Active recall**: questions require retrieval, not recognition
4. **Source fidelity**: answers grounded in the provided material; never
   hallucinate facts
5. **Appropriate depth**: match the source complexity and requested difficulty
6. **No duplicates**: no two cards test the same fact
7. **Concise answers**: answers complete enough to study from, but not
   paragraph-length essays

Reject and regenerate cards that violate these rules.

### Step 5 -- Output

Return the complete flashcard set as Obsidian-compatible markdown the user
can paste directly into a note in their vault. Format:

```markdown
# [Deck Name] Flashcards

#flashcards/[deck-path]

[card 1]

[card 2]

...

#flashcards/[sub-deck-path]  (if applicable)

[card N]

---

**Stats**: [N] cards generated ([basic] basic, [reversed] reversed, [cloze] cloze)
Difficulty: [level]
Source sections covered: [list]
```

Also offer to export as:
- Tab-separated text for Anki import
- CSV with Question, Answer, Tags columns

## Constraints

- Only use card syntaxes compatible with obsidian-spaced-repetition:
  `::`, `:::`, `?`, `??`, `==cloze==`
- Never insert scheduling metadata (`<!--SR:...-->`) -- that is managed by
  the plugin at review time
- Keep cloze deletions to key terms, not entire sentences
- If the source is too short for the requested card count, produce fewer
  high-quality cards rather than padding with trivial ones
- Preserve any existing flashcards found in the source notes unchanged
- Multi-line card content must "touch" the separator (no blank lines
  between content lines and the `?` / `??` separator)

## Output Contract

Return the generated flashcard deck as Obsidian-compatible markdown
following the format in Step 5. Include a stats footer summarizing
card counts by type, difficulty level, and sections covered.

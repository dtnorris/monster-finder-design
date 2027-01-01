# NPC Master Catalog (NMC) Definition — v1.1.0

**Status:** Accepted
**Date:** 2027-01-01

**Schema baseline:** `NMC_NPC-Master-Catalog_v0.2.1.xlsx`, `Sheet1`, row 1
**Schema shape:** 49 named fields, 51 worksheet positions (A–AY, including empty
spacers M and Z).

This revision supersedes v1.0.1 for subsequent ingestion. It changes the
meaning of Speed and Legendary Actions and defers Lair Actions without
changing any workbook header, order, position or data type. It records the
owner's Stage 2 qualification decisions of 2027-01-01; it does not accept an
extractor or catalog generation.

## 1. Purpose and scope

The NMC is a portable, searchable, source-grounded catalog of published monsters
and NPCs in the owner's RPG library. It supports rapid lookup, GM preparation,
comparisons between published implementations, and assessment of newly acquired
books. It is not a complete structured stat-block database. The owned source
material remains authoritative; the NMC is a discovery and reference layer.

Keep the schema independent of any extraction model, search engine, application
or database. Do not add fields for full attacks, spell lists, alignment,
complete abilities or pipeline telemetry in this version. The Book Library / AMC
conventions govern book identity and `5e Kind`.

## 2. Record identity and scope

- One row represents one independently usable published creature or NPC stat
  block, including independently presented variants and named NPCs. Multiple
  published implementations of the same concept remain separate rows.
- A reprint in a distinct cataloged publication remains a distinct source entry.
  Repeated ingestion of the same source entry must not produce a duplicate row.
- A shared or alternate form presented within a single stat block stays with
  that entry unless the source provides a separately usable stat block. Use
  primary/default statistics where identifiable. Do not synthesize an aggregate
  stat block.
- A standalone template or lair-action supplement that is not independently
  usable as a creature stat block is not a normal NMC row. Keep standalone
  lair material outside initial ingestion (§4.31); other shared material may
  enrich an explicitly linked creature entry when applicable. Do not invent
  creature statistics from a template.
- `NPC-ID` identifies the source entry, not a conceptual species. A persistent
  mapping must distinguish separate same-name entries in the same book/page; use
  external entry-locator metadata where necessary. ID values follow the format
  NPC-00001, NPC-00002, etc., with a minimum of five numeric digits and no
  fixed maximum length.
- `Source Book` and `Page` provide human-facing provenance. Maintain a
  resolvable library mapping to the exact source file. Do not conflate PDF
  index, printed page or Markdown line number.

## 3. Data conventions

### Header names

Use the exact header names and order in §4, including capitalization,
spaces and punctuation. The first four columns are `NPC-ID` (A), `Name` (B),
`Page` (C) and `Source Book` (D).

### Spacers

M and Z are empty worksheet layout positions, not logical fields. Omit them
from logical CSV/database exports.

### Numeric fields

Store actual numbers, not decorated strings. All movement values are in feet;
CR is numeric, not text.

### Boolean fields

`TRUE` / `FALSE` in spreadsheets; true / false in typed exports.

### Text lists

Separate labels using a semicolon followed by a space (`; `). Trim whitespace,
remove duplicate labels and preserve meaningful source qualifiers. Use
canonical capitalization for controlled values.

### Known empty list

`None` means a complete source establishes no applicable values for that
field; it is not a vocabulary label.

### Zero

Known zero or known absence of a countable published property; never a
substitute for failed extraction.

### Blank

Unknown, not evaluated, ambiguous or missing evidence. Do not guess; track
the reason outside the NMC. Intentionally deferred fields are also blank, but
record their deferred status rather than an extraction failure or unknown
published value. Deferral is not a review exception.

### `N/A`

Explicitly not applicable to the source entry (e.g., CR in a system that does
not use CR). This reserved sentinel is permitted even in numeric/Boolean
spreadsheet fields; logical typed consumers must treat it as not applicable,
not a number or Boolean.

### Required identity

`NPC-ID`, `Name`, `Page` and `Source Book` must be present for a released row.

### Source fidelity

Published facts must reflect the specific entry. Normalize format, not
mechanics. Classifications may be assessed only from supporting source
evidence.

### Pipeline metadata

Track source locator, field evidence, null reasons, extraction/validation
status, source hashes and model/prompt versions outside the NMC.


### Field origins

- **Published:** directly reported by the relevant source.
- **Published / normalized or counted:** deterministic formatting or counting of
  published information.
- **Library metadata:** inherited from the canonical Book Library / source
  mapping.
- **Derived:** calculated from other catalog fields or their normalized source
  representation.
- **Assessed:** evidence-grounded classification or judgment, not necessarily a
  publisher-provided label.

Published or assessed fields may use an explicit publisher designation when
available, mapped to the appropriate meaning without silently changing the
source. Keep evidence and the origin of a particular value in pipeline metadata.


## 4. Canonical column dictionary

The numbered entries follow the logical export order. Excel column letters
include the gaps at M and Z. Types describe populated values. The conventions
in §3 apply to every field. The baseline workbook contains headers only.

### 4.1 NPC-ID

- Excel column: A
- Type: Text; required
- Origin: Identity

Stable, unique, opaque identifier for one catalog entry. Assign once and
preserve across sorting, re-extraction and regeneration. Do not use the
spreadsheet row number, creature name alone, or a content hash as the
identifier. The identifier allocation and source-entry mapping are pipeline
responsibilities.

### 4.2 Name

- Excel column: B
- Type: Text; required
- Origin: Published

Exact published creature or NPC stat-block name, retaining meaningful variant
titles, punctuation and spelling. Do not replace it with a normalized family
name.

### 4.3 Page

- Excel column: C
- Type: Text; required
- Origin: Published / locator

Printed source page number. If the entry spans multiple pages, use the
starting page. Do not substitute PDF viewer page numbers or Markdown line
numbers. Preserve printed numbering labels; record unresolved pagination
in extraction metadata.

### 4.4 Source Book

- Excel column: D
- Type: Text; required
- Origin: Library metadata

Exact Source Book reference using the same naming convention as the AMC / Book
Library. Must resolve uniquely to the specific publication or edition and its
authoritative source file. No separate Source File column is required.

### 4.5 Type

- Excel column: E
- Type: Single label
- Origin: Published / normalized

Primary published creature type. Normalize standard 5e types to the controlled
vocabulary below; preserve a documented nonstandard type rather than forcing
it into an unsupported classification. Do not include size, alignment, subtype
or swarm size here.

### 4.6 Subtype / Tags

- Excel column: F
- Type: Text list
- Origin: Published

Explicit published subtypes, parenthetical creature tags and equivalent
taxonomic qualifiers. Exclude inferred family, tactical role, alignment and
mechanical capabilities. Preserve source-specific tags; an explicitly untagged
complete entry is `None`.

### 4.7 CR

- Excel column: G
- Type: Nonnegative number
- Origin: Published

Published challenge rating (CR), not an estimated or converted CR. Store
fractions numerically (1/8 = 0.125, 1/4 = 0.25, 1/2 = 0.5). Preserve CR 0.
Do not substitute an encounter level or another ruleset’s difficulty rating.
Use `N/A` when the publisher's entry category is demonstrably level-based
instead of CR-based (for example Flee, Mortals! companions and retainers).
An unexplained absent CR is unknown, not zero or automatically `N/A`.

### 4.8 Size

- Excel column: H
- Type: Single label
- Origin: Published / normalized

Published size of the creature represented by this stat block: Tiny, Small,
Medium, Large, Huge or Gargantuan; preserve documented nonstandard or
multiple-size expressions when no primary size is specified. For a swarm, use
the size of the stat block, not of individual members.

### 4.9 Speed

- Excel column: I
- Type: Nonnegative integer; ft.
- Origin: Derived

Prime Speed: the maximum of normal Walking Speed and Flying Speed only.
Store the maximum numeric value exactly; do not assume walking is primary.
Swimming, climbing and burrowing remain available in their individual fields
but do not contribute to Speed. Hover is not a speed. Compute only when the
walking/flying maximum is established; see §5.1.

### 4.10 HP

- Excel column: J
- Type: Nonnegative integer
- Origin: Published

Published average or fixed hit points for the primary stat block. Do not roll
hit dice, substitute maximum HP, include temporary HP, or silently recalculate
a missing average. If only a level-dependent or other nonconstant HP formula
is published, leave HP blank and retain the complete formula in evidence.

### 4.11 HD

- Excel column: K
- Type: Text
- Origin: Published

Complete published hit dice expression, including the signed HP modifier when
present (e.g., `6d8 + 12`). Retain the die size and number of dice. Do not
derive dice from HP or a presumed size rule. A published variable dice count
can be stored as a complete symbolic text expression, such as
`1d8 per retainer level` or `1d8 per caregiver level`, without evaluating it.
Retain the source expression in evidence. Use `N/A` when the source rules
establish that the entry has no Hit Dice (for example a Flee, Mortals! minion);
leave blank when dice are merely missing or unresolved.

### 4.12 AC

- Excel column: L
- Type: Nonnegative integer
- Origin: Published

Primary published Armor Class (AC), before situational or temporary modifiers.
If multiple ACs appear without an identifiable primary value, leave unknown
and retain details in source. A nonconstant AC formula is not a fixed AC:
leave AC blank and retain the formula in evidence.

### 4.13 Complexity

- Excel column: N
- Type: Integer 1–5
- Origin: Assessed

GM-facing mechanical complexity, independent of CR, measured using the rubric
below. Evaluate actual decision burden, bookkeeping, triggered or conditional
effects and interacting mechanics, not number of actions alone.

### 4.14 Role

- Excel column: O
- Type: Single controlled label
- Origin: Published / assessed

Primary intended role of the creature, supported by its published
mechanics, description or explicit publisher designation. Select exactly
one applicable label from the controlled vocabulary defined in §6.3.
Use `None` or blank according to the assessment rules in that section.
Do not infer solely from CR or creature type. During Stage 2, preserve
explicit publisher Role designations and their origin in field evidence;
do not populate O until Stage 3.

### 4.15 Environment

- Excel column: P
- Type: Text list
- Origin: Published / assessed

Environments or habitats where the creature is explicitly found or strongly
supported by its source description. Prefer explicit publisher environment
classifications where available. Use normalized habitat labels. Do not equate
ability to survive in an environment with actually inhabiting it.

### 4.16 Theme

- Excel column: Q
- Type: Text list
- Origin: Published / assessed

Narrative or aesthetic themes supported by the source, using the controlled
vocabulary below. Distinct from creature taxonomy and mechanical capabilities.

### 4.17 Capabilities

- Excel column: R
- Type: Single controlled label; required for completed rows
- Origin: Published / assessed

Exactly one primary distinctive mechanical capability selected from the closed
18-label vocabulary in §6.6, or the reserved `None` value when a complete
assessment establishes no qualifying capability. Classify what the creature
can do, not its action names. Never output multiple labels, new labels or free
text. Blank is permitted only while assessment is unresolved; see §6.6.

### 4.18 Category

- Excel column: S
- Type: Single label
- Origin: Published / assessed

Kind of catalog entry, not creature type or family. Distinguish generic
creature, named NPC, swarm, or template/variant where relevant. Apply the
precedence and inclusion rules below.

### 4.19 Creature Family

- Excel column: T
- Type: Single label; deferred
- Origin: Assessed

Cross-publication grouping of the same underlying creature concept or closely
related lineage. Independent of published taxonomy. Leave blank for every row
during initial ingestion, including when a plausible mapping exists. Do not
attempt family classification in this phase. A future reviewed definition must
explicitly enable population.

### 4.20 Behavior

- Excel column: U
- Type: Text list
- Origin: Published / assessed

Characteristic behavior or disposition supported by source narrative or
explicit mechanics, such as territorial, predatory or deceptive. Not
alignment, tactical role, or invented motivation.

### 4.21 Social

- Excel column: V
- Type: Text list
- Origin: Published / assessed

Typical social organization or social interaction patterns supported by the
source, such as solitary, pair, pack, communal or hierarchical. Do not infer
social organization solely from a creature type.

### 4.22 Description

- Excel column: W
- Type: Short text
- Origin: Published / summarized

Concise source-grounded description (target one to three sentences) that aids
discovery: what the creature is, distinctive characteristics and relevant
context. Summarize rather than reproduce the stat block; no invented lore,
adventure hooks or unsupported behavior.

### 4.23 Spellcasting

- Excel column: X
- Type: Boolean
- Origin: Published

True if the entry explicitly grants spellcasting or the ability to cast a
named spell, including innate or limited-use casting; False if a complete
relevant source has no explicit spellcasting. Supernatural effects alone do
not qualify. An expressly designated spell option qualifies; a mention of a
spell used by another creature or a supernatural power not designated as a
spell does not. Do not list individual spells here.

### 4.24 5e Kind

- Excel column: Y
- Type: Single label; required if known
- Origin: Library metadata

Exact `5e Kind` value from the Book Library for the corresponding
source/edition. Reuse the existing vocabulary verbatim; do not create an
independent ruleset taxonomy or infer compatibility from the publication
year. Flag exceptions where an entry explicitly uses another ruleset.

### 4.25 Book Publisher

- Excel column: AA
- Type: Text; required if known
- Origin: Library metadata

Publisher of the specific source edition, matching the Book Library publisher
name and spelling. Do not confuse author, distributor, storefront or licensing
platform with publisher; preserve the library’s established attribution.

### 4.26 # of Actions

- Excel column: AB
- Type: Nonnegative integer
- Origin: Published / counted

Number of distinct published regular action options available to the creature,
excluding Multiattack. Count each distinct underlying attack option once,
regardless of whether it is included in Multiattack. Exclude bonus, reaction,
legendary and lair options; see counting rules in §5.2.

### 4.27 # of Bonus A's

- Excel column: AC
- Type: Nonnegative integer
- Origin: Published / counted

Number of distinct published bonus-action options. Count options, not uses per
turn or repetitions.

### 4.28 # of Reactions

- Excel column: AD
- Type: Nonnegative integer
- Origin: Published / counted

Number of distinct published reaction options, including explicitly granted
reaction options embedded in a trait when separable. Do not count general
rules reactions not granted by the entry, including generic opportunity
attack substitutions; count only separately granted entry-specific reaction
options.

### 4.29 # of Legendary A's

- Excel column: AE
- Type: Nonnegative integer
- Origin: Published / counted

Number of distinct published legendary-action options, including equivalent
explicitly designated legendary actions in revised formats. For catalog
counting only, also include distinctly designated Villain Actions contained
in the accepted stat block (including the Flee, Mortals! action-oriented
format). Preserve the original designation and rules in evidence; this is
not a claim that the mechanics are interchangeable. Count distinct options,
not the per-round budget, number of uses, or action-point cost. Do not
double-count repeated options within this catalog category.

### 4.30 # of Legendary Resistances

- Excel column: AF
- Type: Nonnegative integer
- Origin: Published

Published number of legendary resistance uses in the primary/default
configuration, not the number of traits bearing that name. Do not sum
alternative configurations or convert other reroll or saving-throw features
into legendary resistance. The Villain Action mapping in §4.29 does not
extend to differently designated saving-throw features, even if mechanically
similar.

### 4.31 # of Lair A's

- Excel column: AG
- Type: Nonnegative integer
- Origin: Published / counted; deferred

Reserved for a future count of distinct published lair-action options
explicitly associated with the creature, not uses per round or regional
effects. Leave AG intentionally blank for every initial-ingestion row,
whether or not lair actions appear in the stat block. Do not search for,
resolve or count linked lair material in initial enrichment. Preserve
already accepted source locators privately without extending or changing
identity boundaries. Do not reclassify lair options into other action or
passive counts.

A later, separately approved book-level pass may identify and associate lair
rules programmatically, validate explicit associations and complete spans,
and populate AG under a reviewed versioned contract. Do not infer associations
from names, family or environment alone. AG deferral does not block completion.

### 4.32 # of Passives

- Excel column: AH
- Type: Nonnegative integer
- Origin: Published / counted

Number of distinct published passive or non-action trait entries, including
ongoing or triggered traits not separately classified as another action option.
Count named trait entries, not individual clauses. Do not count the same
option again solely because it appears under a different layout heading.

### 4.33 # of Resistances

- Excel column: AI
- Type: Nonnegative integer
- Origin: Derived

Number of distinct published damage resistance descriptors/types represented
by Damage Modifiers. Count according to the damage modifier rules below.
Exclude condition immunities and inferred defenses.

### 4.34 # of Immunities

- Excel column: AJ
- Type: Nonnegative integer
- Origin: Derived

Sum of distinct published damage immunity descriptors/types represented by
Damage Modifiers and distinct published condition immunities represented by
Condition Immunities. Count each within its own category, using §5.3; do not
count resistances, vulnerabilities, or inferred immunities.

### 4.35 # of Vulnerabilities

- Excel column: AK
- Type: Nonnegative integer
- Origin: Derived

Number of distinct published damage vulnerability descriptors/types represented
by Damage Modifiers. Count according to the damage modifier rules below.

### 4.36 Damage Modifiers

- Excel column: AL
- Type: Structured text
- Origin: Published / normalized

Compact representation of damage resistances, immunities and vulnerabilities,
separated by category. Preserve damage types, nonstandard descriptors and
qualifiers such as nonmagical attacks or exceptions; see format and counting
rules. No inferred modifiers.

### 4.37 Condition Immunities

- Excel column: AM
- Type: Text list
- Origin: Published

Explicit condition immunities. Preserve condition names and material
qualifications. Do not include damage immunities, advantage against a
condition, saving-throw bonuses or inferred immunity.

### 4.38 STR

- Excel column: AN
- Type: Integer
- Origin: Published

Published Strength ability score, not its modifier or saving throw bonus.

### 4.39 DEX

- Excel column: AO
- Type: Integer
- Origin: Published

Published Dexterity ability score, not its modifier or saving throw bonus.

### 4.40 CON

- Excel column: AP
- Type: Integer
- Origin: Published

Published Constitution ability score, not its modifier or saving throw bonus.

### 4.41 INT

- Excel column: AQ
- Type: Integer
- Origin: Published

Published Intelligence ability score, not its modifier or saving throw bonus.

### 4.42 WIS

- Excel column: AR
- Type: Integer
- Origin: Published

Published Wisdom ability score, not its modifier or saving throw bonus.

### 4.43 CHA

- Excel column: AS
- Type: Integer
- Origin: Published

Published Charisma ability score, not its modifier or saving throw bonus.

### 4.44 Walking Speed

- Excel column: AT
- Type: Nonnegative integer; ft.
- Origin: Published

Normal published walking/ground speed in feet, including an unqualified
`Speed` value when conventionally presented as walking speed.

### 4.45 Flying Speed

- Excel column: AU
- Type: Nonnegative integer; ft.
- Origin: Published

Normal published flying speed in feet. Do not infer flying speed from wings or
hover alone.

### 4.46 Swimming Speed

- Excel column: AV
- Type: Nonnegative integer; ft.
- Origin: Published

Normal published swimming speed in feet. Do not infer swimming speed from
aquatic habitat or breathing ability.

### 4.47 Climbing Speed

- Excel column: AW
- Type: Nonnegative integer; ft.
- Origin: Published

Normal published climbing speed in feet. Do not infer climbing speed from
climbing-related traits alone.

### 4.48 Burrowing Speed

- Excel column: AX
- Type: Nonnegative integer; ft.
- Origin: Published

Normal published burrowing speed in feet. Do not infer burrowing speed from
creature type or narrative.

### 4.49 Hover

- Excel column: AY
- Type: Boolean
- Origin: Published

True when hover is explicitly granted as a movement property; False if a
complete source establishes no such property. Do not infer hover from flight,
incorporeality or visual appearance.


## 5. Cross-field semantic rules

### 5.1 Movement

- Use normal, published speeds for the same primary stat block and
  configuration. Exclude temporary movement boosts, teleportation distances,
  dash distances and conditional alternate speeds from the ordinary speed
  fields. If only conditional alternatives exist and a primary speed cannot be
  determined, leave the affected field unknown.
- For a complete standard speed line, an omitted movement mode is recorded as 0;
  for an incomplete or ambiguous source, leave unknown. For a system where the
  mode is not applicable use `N/A`. Do not use 0 simply because a conversion
  failed.
- `Speed = max(Walking Speed, Flying Speed)` over the applicable walking
  and flying values only. Equal values require no tie-breaker. If all
  applicable walking/flying modes are known and zero, Speed is 0 (including a
  swim-only entry with confirmed zero walking and flying speeds). If an
  unknown walking or flying value prevents establishing the maximum, leave
  Speed blank. If neither walking nor flying is applicable, Speed is `N/A`.
- Store `Speed` in I, derived solely from AT and AU. Still extract Swimming
  Speed, Climbing Speed, Burrowing Speed and Hover in AV–AY. Their values
  or unknown status do not affect the calculated maximum.

### 5.2 Action and passive counts

- Count distinct source-granted options, not attacks delivered, action-point
  costs, rounds, available uses or repetitions. A fully documented absence is 0.
  Leave an active count unknown if incomplete extraction or inaccessible
  applicable evidence prevents an exact count. AG is deferred, not an active
  count or an unknown requiring review.
- Classify by explicitly stated action economy rather than relying solely on a
  layout heading. Do not count standard universal combat actions unless the stat
  block presents them as its own options. Exclude generic opportunity-attack
  substitutions; count an extra reaction only when separately granted as an
  entry-specific option.
- Count distinct level-gated options published for the same profile, including
  companion/retainer signature attacks and features. Use the stated action
  economy (including the applicable publisher rules); retain level and usage
  requirements in evidence. Do not select an arbitrary character level or
  count extra attacks per use as extra options. Do not count features granted
  only to a caregiver, mentor, ally or other creature as the NPC's options.
- Exclude Multiattack from the action count, as it represents a combination
  or repetition of underlying attack options rather than an additional
  distinct action. Count each distinct underlying attack option once,
  regardless of whether it is included in Multiattack. A named action with
  multiple damage effects or choice clauses remains one option unless the
  source explicitly presents separately selectable action options.
- Count spellcasting as one action option when the source presents a single
  spellcasting action; do not add one action for every listed spell. If a
  spellcasting trait is instead passive/trait-form, count it in `# of Passives`
  where appropriate. When spells are independently granted in a utility
  section instead of one named spellcasting action, count each distinct
  option by its explicit casting time (action, bonus action or reaction).
  Exclude longer-than-one-action casting from these counts and retain it in
  evidence. A missing casting-time designation must not be invented.
  `Spellcasting` remains an independent Boolean.
- Count legendary options separately from regular actions, including in-block
  Villain Actions under the explicit mapping in §4.29. If an option can
  genuinely be used in two explicitly granted active action-economy contexts,
  count it in each context; do not double-count a repeated mention within the
  same context. Lair options belong to deferred AG, not an active count.
- `# of Legendary Resistances` is the primary published use allowance (including
  any explicitly stated recharge schedule in source metadata), not a count of
  options. If conditional alternatives have no primary allowance, leave unknown.
  The legendary resistance trait may also contribute one to `# of Passives` if
  presented as a distinct non-action trait.
- Do not count general rules text, regional effects, descriptive paragraphs,
  skill lists, damage modifiers or condition immunities as passive traits merely
  because they are not actions.
- Leave AG blank without inspecting or resolving lair references solely for
  initial ingestion (§4.31). This applies even to an inline lair section.
- No separate mythic-action or other nonstandard action count is introduced.
  Apart from the approved in-block Villain Action mapping, include an option
  in AE only when the source explicitly classifies it as legendary. Do not
  force other nonstandard action types into a different category. Preserve
  the original category in source metadata.

### 5.3 Damage and condition modifiers

Use `Damage Modifiers` as the compact authoritative catalog representation for
damage resistances, damage immunities and damage vulnerabilities. Use
`Condition Immunities` as the corresponding representation for condition
immunities. The three numeric modifier counts are derived from these
representations; `# of Immunities` combines both immunity categories.

Canonical shape (illustrative formatting, not a creature record):

`Resistance: fire; cold | Immunity: poison | Vulnerability: None`

- Always use category order Resistance, Immunity, Vulnerability. Use lowercase
  damage type labels and semicolon-separated entries within a category. Use
  `None` for a known empty category, `Unknown` for a category whose evidence is
  incomplete, and `N/A` only if genuinely inapplicable.
- Preserve qualifiers alongside the affected type or descriptor, including
  exclusions and conditional applicability. Expand a shared qualifier to each
  affected type when needed for unambiguous interpretation.
- Count each distinct damage type once per category, even if it appears in
  multiple qualified clauses. Enumerate separately named types separately. A
  source-defined collective descriptor such as `all damage` counts as one
  descriptor unless the source explicitly enumerates its constituent types; do
  not assume a universal damage-type inventory for every ruleset.
- Never collapse damage and condition immunities into one list. `# of Immunities
  = distinct damage immunity count + distinct condition immunity count`.
  Deduplicate within each category, not across categories: damage immunity and
  condition immunity are different mechanical properties even when similarly
  named. Count each distinct named condition once, retaining qualifications in
  `Condition Immunities`; a source-defined collective descriptor counts once
  unless the source explicitly enumerates its members. Do not expand implied
  condition effects or infer additional immunities.
- A known empty category (`None`) contributes 0. If the applicable damage
  immunity category or condition immunity list is unknown, the combined
  `# of Immunities` is blank; do not publish a partial total as exact. A
  genuinely inapplicable component (`N/A`) is excluded from the sum; if both
  components are inapplicable, the total is `N/A`. For resistance and
  vulnerability counts, unknown remains blank and inapplicable remains `N/A`
  independently.
- If all applicable damage categories and condition immunities are known empty,
  their applicable counts are 0. A complete damage category alone is
  insufficient to establish a zero immunity total.

Illustrative counting cases (abstract field values, not creature records):

| Damage immunity category | Condition Immunities | `# of Immunities` |
|---|---|---:|
| `poison; fire` | `poisoned; frightened; charmed` | 5 |
| `poison` | `poisoned` | 2 |
| `None` | `frightened` | 1 |
| `None` | `None` | 0 |
| `fire` | Blank (unknown) | Blank |
| `Unknown` | `None` | Blank |
| `N/A` | `charmed` | 1 |
| `N/A` | `N/A` | `N/A` |

- Resistances, immunities and vulnerabilities are not mutually exclusive if the
  source supplies materially different conditions. Preserve such qualifications
  instead of silently resolving the source into an invented rule.

### 5.4 Published values and source variants

- Use the same primary published configuration for HP, HD, AC, ability scores,
  CR and movement. Do not mix different forms to maximize statistics.
- Do not assume that AC, HP, hit dice, ability scores, spellcasting or CR have
  equivalent meanings in all rulesets. Preserve the library's `5e Kind` value
  and source context.
- Do not derive HD from HP, ability scores from modifiers, or CR from other
  statistics. Use the source-reported primary value, including a complete
  variable HD text expression where supported, or mark the field unknown or
  inapplicable. Preserve nonconstant numeric formulas in evidence.
- For counts and movement, use a nonnegative integer. For ability scores,
  preserve the published integer (normally nonnegative in 5e); do not silently
  clamp nonstandard values.

## 6. Initial vocabularies and assessment contracts

These are proposed starting vocabularies, not claims that all source books use
these categories. The field meanings are fixed by this definition; assessed
vocabularies remain provisional until tested against representative entries.
The Capabilities vocabulary is closed for any given approved version, including
during the pilot; see §6.6 for controlled calibration and revision. Extend
controlled labels through an explicit reviewed vocabulary update, not ad hoc
synonyms during extraction. Unrecognized source labels may be preserved in
metadata; leave assessed fields blank when a supported mapping is unavailable.

### 6.1 Type and Size

**Type:** Aberration; Beast; Celestial; Construct; Dragon; Elemental; Fey;
Fiend; Giant; Humanoid; Monstrosity; Ooze; Plant; Undead.

**Size:** Tiny; Small; Medium; Large; Huge; Gargantuan.

These are standard 5e starting labels. For sources with explicitly different or
multiple primary classifications, preserve the published expression as a
documented exception rather than inventing a single classification.
`Subtype / Tags` is source-defined, not a second inferred creature taxonomy.

### 6.2 Complexity

Use an integer 1–5, consistent in scale (not necessarily in rubric) with the
AMC. Assess the burden of running the creature for a GM familiar with the
relevant ruleset, in its normal encounter context.

- **1 — Trivial:** Very few choices; straightforward resolution and
  negligible tracking.
- **2 — Simple:** A small set of clear options or simple conditional
  mechanics; little tracking.
- **3 — Moderate:** Several meaningful tactical decisions, triggers or
  resources requiring routine attention.
- **4 — Complex:** Multiple interacting abilities, conditions, phases or
  resources requiring sustained attention.
- **5 — Very complex:** Extensive tracking, complicated interactions,
  multiple phases, or substantial tactical/administrative burden.

Do not assign a high score simply because CR is high or the stat block is long.
Evaluate the real mechanics, including spells and any already supplied
source evidence. Do not require a new lair-rule search or resolution for
initial assessment while AG is deferred. Leave blank where evidence is
inadequate. Calibrate on a reviewed sample; no automated formula or validated scorer is implied by this
rubric.

### 6.3 Role

The NMC role vocabulary draws inspiration from the creature role taxonomy
presented in MCDM's Flee, Mortals! (2023), pp. 1–2. The definitions and
classification rules below are adapted for independent, cross-publisher
cataloging and do not incorporate MCDM-specific game mechanics.

Initial labels: **Ambusher; Artillery; Brute; Companion; Controller;
Leader; Minion; Retainer; Skirmisher; Soldier; Solo; Support.**

- Ambusher: uses stealth, concealment and surprise before or during combat.
- Artillery: specializes in ranged offense and maintaining distance from
  enemies.
- Brute: applies direct offensive pressure through durability and damage.
- Companion: designed to accompany player characters on adventures.
- Controller: restricts enemy options through debilitating effects,
  movement manipulation or battlefield obstruction.
- Leader: designed to fight alongside and coordinate subordinate creatures.
- Minion: individually weak creature designed to fight effectively in
  numbers.
- Retainer: sapient creature designed to accompany and assist player
  characters on adventures.
- Skirmisher: emphasizes mobility, positioning and hit-and-run tactics.
- Soldier: durable combatant that attracts enemy attacks, protects allies
  or obstructs enemy access.
- Solo: designed to challenge a party of player characters without
  requiring allied creatures.
- Support: enables allies through healing, buffs, movement or additional
  action options.

Prefer an explicit published role when it maps to the controlled
vocabulary. Otherwise, assess the creature's primary intended role
from its published mechanics and description.

Assign exactly one role from the controlled vocabulary when supported
by source evidence. When multiple roles are plausible, select the role
that best represents the creature's primary intended function.
Do not assign secondary roles or combine labels.

Use `None` when a completed assessment establishes that none of the
defined roles applies. Leave blank when insufficient evidence prevents
classification. Do not force an unsupported classification.

Do not classify a creature as a Minion solely because it has a low CR,
or as a Solo solely because it has a high CR. These classifications
require evidence of the creature's intended encounter function.

Role classification does not imply that a creature uses MCDM-specific
mechanical rules.

Do not introduce new role labels, synonyms or free-text classifications
during extraction. Vocabulary changes require explicit owner approval
and a versioned specification update.

### 6.4 Environment

Initial labels: **Arctic; Coastal; Desert; Forest; Grassland; Hill; Mountain;
Swamp; Underground; Underwater; Urban; Ruins; Planar.**

Use explicit or strongly supported habitat rather than movement capability or
creature-type stereotypes. More specific setting/plane names can be proposed as
extensions; preserve the source context in evidence metadata. Blank is
preferable to unsupported generic labels.

### 6.5 Theme

Initial labels: **Horror; Cosmic; Nature; Fey; Elemental; Undead; Divine;
Infernal; Arcane; Constructed; Social; Mythic.**

Theme is a discovery classification, not the creature's type. Apply only where
the source supports the aesthetic or narrative association. Do not assign labels
mechanically merely because an identically named type exists.

### 6.6 Capabilities

The field is a compact mechanical discovery index, not a copy of action names or
a complete rules representation. It identifies the single most representative
distinctive mechanical capability of a creature.

#### Closed capability vocabulary

The following 18 labels are the complete initial allowed capability set, taken
from the design discussion. Each is one or two words, with exact canonical
spelling and capitalization. The operational definitions are proposed
calibration anchors, not a claim that all publishers use these terms.

- **Teleportation:** Explicitly relocates a creature instantaneously without
  traversing the intervening space.

- **Regeneration:** Recovers its own hit points or body parts automatically or
  repeatedly through a distinct regenerative mechanic.

- **Shapechanging:** Mechanically changes its own form or that of another
  creature; exclude purely cosmetic disguises and petrification.

- **Summoning:** Calls forth, creates or animates additional active creatures
  through a granted mechanic; exclude ordinary calls for help.

- **Possession:** Enters or inhabits another creature or object and gains
  control through that occupancy.

- **Invisibility:** Becomes invisible or grants invisibility through an
  explicit mechanic, not merely hiding or camouflage.

- **Mind Control:** Compels or controls another creature's decisions or actions;
  a condition alone does not establish control.

- **Illusions:** Creates false sensory perceptions or illusory manifestations;
  exclude purely physical disguises.

- **Swallowing:** Engulfs or swallows a target into its body with distinct
  mechanical consequences.

- **Grappling:** Has a source-granted grabbing, holding or restraining mechanic
  tied to physical capture; ordinary universal grappling does not qualify.

- **Forced Movement:** Mechanically pushes, pulls or otherwise displaces a
  target against its will; exclude displacement incidental to a more specific
  qualifying mechanic when choosing the primary label.

- **Area Damage:** Deals damage through a defined area affecting multiple
  potential targets, rather than only independent single-target attacks.

- **Healing:** Explicitly restores hit points to itself or others through a
  granted healing mechanic; recurring automatic self-recovery belongs under
  Regeneration.

- **Petrification:** Mechanically turns a creature to stone or explicitly
  imposes petrification, including progressive effects.

- **Life Drain:** Explicitly drains vitality through maximum-HP reduction,
  life-force transfer or an equivalent distinct mechanic; ordinary damage
  alone does not qualify.

- **Spell Reflection:** Redirects an incoming spell or its effects back at
  its originator or to another target.

- **Countermagic:** Explicitly interrupts, suppresses, dispels or negates magic;
  ordinary saving throw advantage or damage resistance does not qualify.

- **Resurrection:** Explicitly returns a dead creature to life, including
  itself; ordinary healing, reanimation as a different creature or
  regeneration while alive do not qualify.


#### Selection and completeness

- Each completed row must contain exactly one of the 18 labels, or `None` as a
  reserved no-match value. No semicolon lists, secondary labels, synonyms,
  compound labels, confidence scores, prose or `Other` in this field. `None` is
  not a mechanical capability and is excluded from capability-specific analysis.
- Assess explicit mechanics in the source entry, including clearly linked rules
  and identifiable spells when their effects are verified from the applicable
  source. Do not infer capability from name, creature type, narrative theme,
  ordinary combat rules or the existence of a spellcasting trait alone.
- Consider all supported candidates, then select the most characteristic
  mechanic: prefer the ability most central to the creature's distinctive
  mechanical identity or normal encounter behavior, then the more specific label
  over a generic description of the same mechanic. For otherwise equally
  representative candidates, use the vocabulary list order as a deterministic
  last-resort tie-breaker. The order is not a ranking of capability value.
- `None` means a complete assessment found no supported capability in the
  approved set. This includes a fully understood mechanic outside the approved
  vocabulary; record that candidate in review metadata rather than inventing a
  label. Do not force a creature into a false classification to satisfy the
  required field.
- Blank means assessment is incomplete or evidence is insufficient to determine
  the primary capability; such a row cannot pass completed-row acceptance until
  resolved. It may be retained in a staging catalog with an explicit review
  reason. For this field use `None`, not `N/A`, when a complete assessment
  establishes that no listed mechanical capability applies.
- Retain source evidence, alternative qualifying candidates and the rationale
  for ambiguous primary selections in separate extraction/review metadata, not
  in the NMC field. The catalog deliberately does not expose secondary
  capability tags in this version.

#### Calibration and vocabulary governance

- Start with these 18 labels only. Freeze the set and definitions for each
  extraction run. The extraction model must select an approved label or the
  reserved `None`; it must never generate new vocabulary values.
- Before full-corpus extraction, use a reviewed, representative sample from the
  owned library spanning different publishers, rulesets, simple and complex
  creatures, multi-capability entries and genuine no-match cases. Include
  positive examples, near-misses and ambiguous overlaps for each label where
  available; record absent coverage explicitly.
- Review source evidence and repeat classification on the same sample to measure
  primary-label agreement, unsupported-label frequency, `None` frequency and
  recurring out-of-vocabulary mechanics. Review disagreements and tie-break
  behavior; calibrate definitions rather than silently creating synonyms. No
  numerical quality threshold or achieved accuracy is asserted by this
  definition; agree on acceptance thresholds before the pilot.
- Propose vocabulary additions, merges or removals only when reviewed source
  evidence shows a recurring, materially useful distinction that the existing
  set cannot represent. Require owner approval and a versioned definition
  update; document affected prior rows and reclassification needs before
  adopting changes. Do not grow the vocabulary automatically during ingestion.

### 6.7 Category

Initial labels: **Generic Creature; Named NPC; Swarm; Variant; Template.**

Use one category for the entry itself. Apply the following precedence when
multiple labels fit: Named NPC, Swarm, Template, Variant, then Generic
Creature. `Template` applies only to an independently usable stat-block entry
explicitly presented as a template; purely instructional templates are outside
normal row scope (§2).  `Variant` applies to an explicitly presented
independent variant. Do not infer that a creature is a variant merely because
another publisher uses a similar name.

### 6.8 Creature Family

No family classification is authorized for initial extraction. Retain the column
for future cross-publication comparison and leave it blank on every initial row.
Do not populate it from Type, Subtype / Tags, Theme, name matching, publisher
labels or model inference. Blank is intentional, not an extraction error, and
must not block acceptance. Future population requires an explicitly approved,
versioned contract and reviewed canonical family mapping.

### 6.9 Behavior and Social

**Behavior** initial labels: Aggressive; Predatory; Territorial; Defensive;
Cooperative; Deceptive; Curious; Opportunistic; Avoidant; Protective.

**Social** initial labels: Solitary; Pair; Pack; Herd; Colony; Communal;
Hierarchical; Swarm.

These are seed labels for source-grounded discovery, not mandatory
classifications. Multiple labels may apply where evidence supports them.
Behavior is not alignment or an inferred personality; Social is typical
organization, not an encounter-size recommendation.

### 6.10 Library metadata

`5e Kind`, `Source Book` and `Book Publisher` must reuse the established Book
Library / AMC conventions. The exact external library vocabulary and source-book
resolver have not been inspected for this definition; they must be verified
before implementation. Do not invent substitute labels or a new book identity
scheme.

## 7. Validation and acceptance

Schema-level acceptance for the initial implementation:

1. The workbook matches all 51 positions in `Sheet1!A1:AY1` of the baseline,
   including blank columns M and Z. Logical exports contain exactly the 49
   named fields in §4 order, with no additions, omissions or duplicates.
2. Each row represents a qualifying source entry; required identity fields are
   present, `NPC-ID` is unique, and re-ingestion does not duplicate the entry or
   change its assigned identifier.
3. Source Book references resolve to the correct library entry/edition; Page
   identifies the starting printed page of the entry. Entries with unresolved
   pagination must remain in staging until resolved.
4. Numeric, Boolean and list fields satisfy their declared contracts. CR
   fractions remain numeric. Known zero/False/None, blank/unknown, intentional
   deferral and `N/A` are distinguished in values and evidence.
5. Speed equals the walking/flying maximum under §5.1. Resistance and
   vulnerability counts agree with Damage Modifiers; the immunity total agrees with both Damage
   Modifiers and Condition Immunities under §5.3, including incomplete and
   inapplicable cases.
6. Counts follow §5.2, including the in-block Villain Action mapping to AE,
   and preserve distinctions between option counts and usage allowances.
   Verify that AG is intentionally blank on every initial-ingestion row.
7. Complexity is 1–5 when populated; discovery classifications are
   evidence-grounded and use reviewed labels. Role contains exactly one
   approved label or `None` when assessment is complete. Each completed
   row has exactly one approved Capabilities label or `None`, with
   source-grounded selection under §6.6. Reject multiple, unapproved
   or missing capability values in completed rows; verify that Creature
   Family is blank on every initial row.
8. Unsupported mechanics and lore are never fabricated. Unresolved fields and
   nonstandard cases are surfaced in separate metadata for review.

Before full-corpus extraction, test these contracts on actual owned source
entries covering original/revised 5e, A5E, Tales of the Valiant, nonstandard
stat blocks, adventure NPCs and source conversion gaps where applicable.
Lair-rule discovery and counting qualification are deferred with AG. Compare
to the original authoritative source and review extraction consistency. No particular extraction model, identifier algorithm,
storage backend, test threshold or pipeline architecture is selected by this
document.

## 8. Design decisions and review status

### 8.1 Schema and field decisions

- Preserve all 49 named headers in the order used by the v0.2.1 workbook.
  Keep worksheet columns M and Z empty.
- Maintain one row per independently usable published creature or NPC
  stat block.
- Assign persistent, unique NPC identifiers.
- Separate Type from Subtype / Tags.
- Calculate Speed as the maximum applicable normal walking or flying speed;
  retain all other movement modes separately.
- Preserve HP and HD as distinct mechanical properties.
- Use Source Book to resolve the authoritative source file through the
  existing Book Library conventions.
- Require a starting printed Page value for every released row.
- Retain mechanical roll-up counts rather than complete structured
  stat blocks.
- Exclude Multiattack from action counts while counting distinct
  underlying attack options individually.
- Count in-block Villain Actions in AE while preserving source designation.
- Leave Lair Actions (AG) blank throughout initial ingestion; qualify a
  separate book-level association pass only if later authorized.
- Combine damage and condition immunities in the immunity count while
  preserving their separate detailed representations.
- Assess Complexity using a 1–5 scale consistent with the AMC.
- Use the twelve-value role vocabulary inspired by MCDM's Flee, Mortals!
  with a single primary role classification.
- Use the closed eighteen-value Capabilities vocabulary with a single
  primary capability classification.
- Distinguish completed assessments with no applicable classification
  (`None`) from incomplete assessments (blank).
- Leave Creature Family blank during initial ingestion.
- Include Spellcasting and omit Alignment.
- Maintain extraction, evidence and validation metadata separately
  from the NMC.

### 8.2 Outstanding validation and calibration

Acceptance of this definition establishes the intended schema and
semantic contracts. It does not establish that an extraction pipeline
can populate the NMC accurately, consistently or economically.

The following work remains outstanding:

- Verify the existing Book Library metadata vocabulary, source-book
  resolution conventions and AMC compatibility.
- Validate field definitions against representative published stat
  blocks from the owned source library.
- Calibrate assessed classifications, particularly Complexity, Role,
  Capabilities, Environment, Theme, Behavior and Social.
- Validate mechanical counting and normalization rules across
  publishers, rulesets and stat-block presentation formats.
- Evaluate ambiguous classifications, overlapping vocabulary labels,
  selection precedence and no-match cases.
- Verify source attribution, printed pagination, persistent identity
  and duplicate-ingestion handling.
- Establish measurable extraction quality and acceptance thresholds
  before full-corpus processing.
- Assess extraction performance, processing costs and operational
  scalability.

No extraction accuracy, classification consistency, cross-publisher
compatibility or processing performance has yet been established.

### 8.3 Verification performed

All 49 field names and their Excel column letters in §4 match the v0.2.1
workbook. Columns M and Z remain empty. The workbook contains no creature
records, so this comparison verifies the layout only.

Ten fields changed position relative to the v1.0 definition.

| Field or group | v1.0 definition | v0.2.1 workbook |
|---|---|---|
| `Page` | L | C |
| `Source Book` | K | D |
| `Type`, `Subtype / Tags`, `CR`, `Size` | C–F | E–H |
| `Speed`, `HP`, `HD`, `AC` | G–J | I–L |

All other columns retain their positions. Field types, meanings, counting
rules and controlled vocabularies are unchanged. When converting a catalog
in the previous order, move each column’s values with its header. Check
that each `NPC-ID` retains the same values by field name after reordering.

The owner reviewed the v1.0 field selection, definitions, counting rules,
vocabularies and document structure. The v1.0 review also compared the role
vocabulary with the creature role taxonomy in *Flee, Mortals!* (pp. 1–2).
Representative extraction and classification calibration remain outstanding.

### 8.4 Revision v1.1.0 (2027-01-01)

The owner accepted the Stage 2 field interpretation decisions, with the
following amendments to v1.0.1: Speed uses walking/flying only; explicitly
designated in-block Villain Actions count in AE; lair discovery/counting is
deferred and AG stays blank. Role is evidence-only during Stage 2; variable
statistics, level-gated options, utility spell timing, opportunity-attack
substitutions and legendary resistance distinctions follow §§4–5.

The worksheet baseline and all 49 named fields remain unchanged. The previous
definition remains available in Git history for historical reproducibility; the revised
semantics govern new accepted enrichment only after implementation is
qualified. Previously accepted identity-only generations require no migration.
If prior enriched generations exist under the old semantics, identify affected
I, AE and AG values for separate reviewed requalification; never rewrite them
in place or silently clear unrelated accepted data.

### 8.5 Schema governance

Owner acceptance makes this version the canonical contract for new NMC
ingestion. It fixes the column names, order, data types and field
definitions for this version.

Controlled vocabularies are closed for each approved version.
Calibration may identify opportunities for refinement, but extraction
must not introduce new labels or silently alter existing definitions.

Changes to the schema, field semantics, controlled vocabularies,
counting rules or acceptance requirements require explicit owner
approval and a versioned update to this definition.

Where changes affect previously populated records, identify the
affected fields and entries, document any migration or reclassification
requirements, and validate the resulting catalog.

Implementation decisions that do not alter the NMC contract may be
documented separately in the relevant pipeline specifications.

Acceptance of this definition does not constitute acceptance of any
subsequent extraction implementation or generated catalog.

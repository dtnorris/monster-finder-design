# NMC pipeline structure v1.1

**Monster Finder · NPC Master Catalog · 2027-01-01**

**Decision** — Process one book at a time through four logical phases grouped into
three execution stages. The owner has accepted this structure. This document
describes the accepted design for implementation and review, updated for the
Stage 2 decisions in NMCMCD v1.1.0. It supersedes v1.0 for new enrichment.

The [NPC Master Catalog Definition](./NMCMCD_NPC-Master-Catalog-Definition-v1.1.0.md)
(NMCMCD) governs which entries qualify, what each field means, and when a row
is complete. The [NMC v0.2.1 workbook](./NMC_NPC-Master-Catalog_v0.2.1.xlsx)
provides the worksheet layout. This document governs the order of work, the
evidence each phase receives, and the points at which the owner accepts a book.

## 1. Book-by-book workflow

A book means one cataloged publication or edition. It is the unit of ingestion,
coverage review, acceptance, and integration into the NMC. Each book can advance
at its own pace. For example, the owner can accept identity rows for several
books before enriching any of them.

```mermaid
flowchart TD
    A[Select one source book] --> B[Phase 1 — Identity extraction]
    B --> C[Validate and accept]
    C --> D[Phase 2 — Deterministic enrichment]
    D --> E[Validate and accept]
    E --> F[Phase 3 — Mechanical assessment]
    E --> G[Phase 4 — Narrative assessment]
    F --> H[Validate and accept]
    G --> H
    H --> I[Successor NMC]
    I --> J[Select next source book]
```

A **logical phase** defines a distinct job and its output. The three mechanical
phases of the pipeline are called **execution stages** here. Each groups work
for one book under one acceptance decision. The two branches show what each
assessment depends on. The worker can run them successively.

| Execution stage | Logical phases | What the owner accepts for this book |
| --- | --- | --- |
| 1 | 1 — Identity extraction and catalog construction | Which entries exist, their persistent IDs, and where to find them |
| 2 | 2 — Deterministic enrichment | Published facts, library metadata, and reproducible calculations for the accepted entries |
| 3 | 3 — Mechanical assessment and 4 — Narrative assessment | Two independently validated sets of judgments integrated into one successor NMC |

The first two stages produce useful, resumable catalog versions. Acceptance at
either stage applies to that stage's work. Completed rows must still satisfy
NMCMCD §7.

## 2. Phase responsibilities

The table assigns primary responsibility for each of the 49 named fields.
Column letters refer to `Sheet1!A1:AY1`. M and Z remain empty spacers.

| Phase | Columns | Fields | Responsibility |
| --- | --- | ---: | --- |
| 1 | A–D | 4 | NPC-ID, Name, Page, Source Book |
| 2 | E–L, X–Y, AA–AF, AH–AY | 34 | Core statistics, spellcasting, book metadata, active action and defense counts, modifiers, immunities, abilities, and movement |
| 3 | N, O, R, S | 4 | Complexity, Role, Capabilities, Category |
| 4 | P, Q, U, V, W | 5 | Environment, Theme, Behavior, Social, Description |
| Deferred | T, AG | 2 | Creature Family and # of Lair A's stay blank throughout initial ingestion |

### Phase 1 — Identity extraction and catalog construction

Select the exact source edition and reconcile candidate stat blocks in the body
with available indexes. Account for entries found by only one method. Preserve
separate independently usable profiles, including reprints in distinct
publications. Resolve ambiguous inclusions before assigning new IDs.

Populate only A–D for new rows. Assign persistent IDs deterministically to
accepted entries. Use the published name, starting printed page, and canonical
Source Book. Record the physical PDF page, Markdown boundaries, and links to
relevant shared material outside the worksheet. If the printed page or edition
is unresolved, keep the candidate in staging.

Reuse the existing NPC-ID when the same entry returns. The combination of Name,
Page, and Source Book is expected to uniquely identify a published entry. Flag
any collision for explicit review before allocating additional identifiers.

### Phase 2 — Deterministic enrichment

Use the accepted identity mapping and half-open UTF-8 entry ranges directly;
verify the bound source and per-profile hashes before extraction. Do not rerun
identity discovery or editorial boundary reconciliation. Apply NMCMCD counting
and normalization rules. Derive Speed from walking/flying only, retain all
five movement modes and Hover, derive defenses from the modifier evidence, and
include explicitly designated in-block Villain Actions in AE.

Account for 35 Stage 2 positions (E–L, X–Y and AA–AY): 34 active fields and
deferred AG. Leave AG blank without searching for or resolving lair references,
including when lair options occur inside a stat block. Preserve existing accepted
links unchanged; a separate optional book-level pass may later qualify lair
associations and counts. Do not force lair options into other counts.

When a publisher supplies an explicit Role, preserve it and its origin in
evidence only; leave O and other later-stage fields unchanged. Phase 3 respects
that evidence and flags any conflict for review. Preserve distinctions among
unknown, confirmed absence, inapplicability and intentional deferral. Missing
evidence never justifies a zero. Record versioned field evidence, source ranges
or rule references and reasons for legitimate nulls; bind it to the immutable
generation and receipt, and preserve it on subsequent catalog advances. Neither
Stage 1 nor Stage 2 makes model calls.

### Phases 3 and 4 — Independent assessments

Prepare one versioned evidence package per entry. Include the accepted identity,
validated facts, published stat block, relevant descriptive prose, and explicitly
linked rules or shared material that are already available and relevant.
Do not require a new lair-rule search or resolution for initial assessment.
Preserve source locations so a reviewer can check each claim.

- **Phase 3** assesses the burden of running the creature, its primary role,
  its distinctive mechanical capability, and the kind of entry.
- **Phase 4** assesses habitat, themes, behavior, and social organization and
  writes a short description grounded in the supplied source.

For a full assessment, issue two separate requests per NPC, ordinarily Phase 3
followed by Phase 4 on the same worker. Start both with the same general
instructions and evidence. Append the respective rubric and task. Each request
starts with fresh conversation history. Neither receives the other's answer,
reasoning, or assessment labels.

Pairing the calls allows prefix cache reuse when the runtime supports it.
A cache miss changes no acceptance rule. Either assessment can run by itself.
Keep its result, evidence, and validation outcome separately so a failed or
revised assessment can be rerun independently.

## 3. Acceptance, recovery, and integration

At each acceptance point, compare the candidate with the current accepted
catalog. Show the owner which entries and fields changed, what remains
unresolved, and how the book's expected entries were accounted for. Keep
source revisions, evidence, exceptions, and processing history outside the NMC.
For enrichment, reconcile every accepted identity and every active or deferred
position automatically. Compare a representative owner-reviewed sample to
source and require matching expected outcomes; group recurring exceptions by
rule/reason, surface new or consequential discrepancies for focused review,
and report the full counts and affected IDs. Intentional deferrals and known,
approved formula/null cases do not require individual manual decisions.
Never treat an unreviewed parser failure as an approved null.

Before adopting a successor, verify the saved workbook against the accepted
inputs. Preserve existing IDs, unrelated books, and previously accepted values
outside the change. If the base catalog has advanced, reconcile against the
current version before adoption. A failed run leaves the last accepted catalog
usable.

For a targeted correction, recheck the affected evidence and rerun only the
dependent work. The book remains the unit of acceptance. A failed narrative
request need not discard a valid mechanical assessment. A changed source
boundary or changed source evidence can invalidate enrichment and both
assessments; do not silently carry accepted enrichment forward on changed
evidence. Preserve the previous accepted generation and require renewed review
of affected dependent work.

## 4. First end-to-end checks

| Test | Expected result |
| --- | --- |
| Ingest one book, accept Stage 1, then ingest it again | The same entries retain their IDs. No duplicates appear and unassessed fields stay blank. |
| Add another edition containing a same-name profile | Both entries remain independently discoverable with their own source references. |
| Remove a required printed-page reference without providing other evidence | The unresolved entry stays in staging. The run reports the coverage gap. |
| Identify, accept, enrich, review, explicitly accept, reopen, then repeat unchanged enrichment | The second enrichment reports NO CHANGES; identities and unrelated fields/books are unchanged. |
| Remove part of a walking/flying declaration | If the walking/flying maximum is uncertain, Speed is blank with a reason; an unknown swim/climb/burrow value alone does not affect it. |
| Include a higher swimming speed than both walking and flying | Speed is the walking/flying maximum; the swimming value is preserved. |
| Include three distinct in-block Villain Actions and separate lair material | AE includes the three options; AG remains blank even if the lair reference is unavailable. Other counts are not inflated. |
| Alter the source, accepted boundaries, base, workbook or field evidence after review | Refuse unsafe adoption; the previous accepted generation remains usable. |
| Interrupt Phase 4 after Phase 3 succeeds | Resume Phase 4 from the same accepted evidence. Its request contains no Phase 3 output. |
| Integrate the two assessments with a required Capabilities value missing | The affected row cannot be accepted as complete. The previous catalog remains available. |

These are implementation checks to run. Model selection, prompt wording,
storage format, worker concurrency, performance targets, and measured cache
benefits remain open. None is needed to settle the pipeline structure.

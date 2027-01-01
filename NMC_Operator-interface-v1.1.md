# NMC operator interface v1.1

**Monster Finder · NPC Master Catalog · 2027-01-01**

**Status** — The owner has accepted the overall workflow and repository
plan. This document describes intended behavior. The command examples are
illustrative. This revision incorporates the Stage 2 decisions of 2027-01-01
under NMCMCD v1.1.0; implementation and generated catalogs require separate
qualification and acceptance.

## 1. Operating model

Choose one publication or edition by its exact Book Library name. Run a
stage, review the changes and accept one specific successor catalog. Only
`accept` advances the accepted NPC Master Catalog (NMC). No command
commits, pushes or changes a GitHub repository.

| Stage | Command    | What the owner accepts                   |
| ----- | ---------- | ---------------------------------------- |
| 1     | `identify` | Entries, persistent IDs and source pages |
| 2     | `enrich`   | Published facts and derived values       |
| 3     | `assess`   | Mechanical and narrative judgments       |

Each book advances independently. The owner can accept identity rows for
several books before enriching any of them. The first two stages produce
usable catalogs. Only the final stage can mark the book's rows complete.

The following companion files govern the design.

- [Pipeline structure][pipeline] defines the four phases and three stages.
- [Catalog definition][definition] (NMCMCD) governs row eligibility, field
  meanings, controlled values and completed-row acceptance.
- [Workbook template][template] defines all 51 positions in `Sheet1!A1:AY1`.
  Preserve the 49 named fields and empty spacers M and Z. Leave Creature
  Family (T) and # of Lair A's (AG) blank throughout initial ingestion.

## 2. The normal workflow

`bin/nmc status` shows the accepted workbook, entry count, each book's
stage progress, pending reviews and the next command for interrupted work.
It reads existing state without starting work or changing a decision.

```sh
bin/nmc status
```

```text
Source Book                 Identity    Enrichment    Assessment
Flee Mortals                Accepted    Review        Waiting

Pending review    R-0002
Next command      bin/nmc review R-0002
```

The example above shows the book midway through this sequence.
Run each acceptance command only after reviewing the indicated candidate.
Use the IDs printed by the tool.

```sh
bin/nmc identify "Flee Mortals"
bin/nmc review R-0001
bin/nmc accept C-0001

bin/nmc enrich "Flee Mortals"
bin/nmc review R-0002
bin/nmc accept C-0002

bin/nmc assess "Flee Mortals"
bin/nmc review R-0003
bin/nmc accept C-0003
```

Stage commands run without interactive prompts. Each reports the book,
stage, accepted baseline, result, relevant IDs and next action. Stages 1
and 2 run without model calls. A stage can finish successfully and still
require an editorial decision.

### Three distinct identifiers

- `R-0001` identifies a **run** of one stage for one edition. It groups
  inputs, execution history, checkpoints, decisions and results.
- `C-0001` identifies a **candidate**. It fixes one proposed workbook,
  identity mapping, evidence and decision set against one accepted base.
- `NPC-00001` identifies a **published entry** across runs, workbook
  versions and row order changes. The same profile in a different
  publication has a separate ID.

Run and candidate numbers are independent. One run can produce no
candidate, one candidate or several revisions. An unchanged repeat reports
`NO CHANGES` and needs no new acceptance. Never infer a candidate number
from a run number.

## 3. Review and correction

`bin/nmc review R-0004` shows the current proposal for that run and names
any earlier candidates. A review without flags leaves the run unchanged.
For example, a run with an unresolved boundary might show the following.

```text
Run              R-0004    Identity extraction
Candidate        C-0004    Blocked
Exception        E-004     Two possible entries share a source boundary
Review report    runs/R-0004/C-0004/review.md
Workbook         runs/R-0004/C-0004/candidate.xlsx
Decisions        runs/R-0004/decisions.yml
Next action      Check the source and record a decision for E-004
```

Paths are relative to the private working directory. The report compares
the proposal with the accepted catalog. It lists additions, removals,
changed values, coverage gaps, warnings and blocking exceptions. For each
exception, show the source location, evidence, proposed resolution and
allowed decisions. Keep unresolved entries in staging.

Inspect the workbook in Excel. Edit only `decisions.yml` in a text editor.
The tool supplies the run and proposal references. The following example
records an operator decision after checking the original source.

```yaml
run: R-0004
candidate: C-0004
decisions:
  - exception: E-004
    decision: retain_both
    reason: "The original page shows two independently usable profiles."
```

```sh
bin/nmc review R-0004 --apply-decisions
bin/nmc review R-0004
```

The tool checks the entire file before applying any changes. It rejects
stale, conflicting or invalid decisions. It revalidates affected work and
preserves the prior proposal. If the result is now `C-0005`, the review
must show exactly what changed. Only the new candidate can be accepted.

```sh
bin/nmc accept C-0005
```

A run may stop before it can produce a workbook. In that case, report the
missing prerequisite and how to resume or restart. Never offer acceptance
for a run ID, a blocked proposal or an implicit latest candidate.

## 4. What each stage does

### Stage 1 — Identify (Phase 1)

Resolve the edition, record the source revision and check the workbook
layout. Search the body for independently usable stat blocks. Reconcile
them against each available index, keeping track of what each list covers.
For example, a challenge rating index may exclude companions and retainers.
Report matches, body-only and index-only entries, exclusions and gaps.
A matching total alone cannot establish coverage.

Populate only A–D for new rows. Store NPC-ID, published Name, starting
printed Page and canonical Source Book. Retain the physical PDF page, Markdown
boundaries and links to shared material outside the worksheet. A PDF
position cannot establish a printed page on its own.

Reuse existing IDs. Flag collisions on Name, Page and Source Book for
explicit review. Resolve ambiguous inclusions before proposing new IDs in
a deterministic order. Those assignments become persistent on acceptance.
A missing edition or printed page blocks acceptance of the affected book
until resolved. Never silently drop an entry to pass validation.

### Stage 2 — Enrich (Phase 2)

Require accepted Stage 1 identities and half-open UTF-8 byte ranges. Verify
the bound source and profile hashes; do not rerun discovery or boundary
reconciliation. Account for 35 Stage 2 positions in E–L, X–Y and AA–AY:
populate the 34 active fields (E–L, X–Y, AA–AF and AH–AY); leave AG
intentionally blank. Preserve the library's publisher and `5e Kind` values.
Apply NMCMCD counting and normalization rules. Derive Speed from walking and
flying alone; keep the remaining movement values separately. Count explicitly
designated in-block Villain Actions in AE, and derive defense counts from
their underlying modifiers and immunities.

Do not search for or resolve lair references during initial enrichment;
existing accepted links remain unchanged in private evidence. No missing
lair reference is a Stage 2 exception. A future optional book-level pass
may qualify associations and counts under an approved contract.

Record explicit publisher Role designations and their origin in evidence
only; leave O and all other out-of-scope cells unchanged. Flag genuine
conflicts for later review. Preserve distinctions among unknown, zero, false,
`None`, `N/A` and intentional deferral. If the source gives a formula that
cannot be represented in a numeric field, leave the cell blank and retain
the complete formula and null reason. Never invent a fixed value. Record
versioned field evidence and null reasons for each outcome.

Review the automatically reconciled field outcomes and compare a bounded
representative sample to owner-approved expected values. Group recurring
exceptions and report counts and affected IDs, not a separate decision for
every known/approved null or deferred cell. Surface new or unresolved material
discrepancies for focused review.

### Stage 3 — Assess (Phases 3 and 4)

Require accepted Stage 2 results. Build one versioned evidence package per
entry from the accepted identity, validated facts, stat block, relevant
prose and available linked material. New lair-rule discovery or resolution
is not required during initial assessment. A full assessment makes two
independent model requests per entry.

- Mechanical assessment covers Complexity, Role, Capabilities and Category.
- Narrative assessment covers Environment, Theme, Behavior, Social and
  Description.

Use the same evidence and general instructions with a separate rubric and
fresh conversation for each request. Neither receives the other result.
Save and validate each response separately. A failed narrative request
leaves a valid mechanical result available for reuse.

Combine both assessments for one book-level review. Check completed rows
against NMCMCD section 7. In particular, a blank Capabilities value blocks
completion. `None` requires a completed assessment with no approved match.

## 5. Acceptance and recovery

Before adoption, `accept` verifies that the selected candidate still matches
the reviewed bytes, evidence, decisions and current accepted base. Reopen
the saved workbook. Check its schema, IDs, authorized changes and coverage.
Preserve unrelated books and all accepted values outside the change.

Adopt the verified workbook, identity mapping and acceptance record
together. Record the run, candidate, book, stage, previous version and
artifact hashes. For Stage 2, include the versioned field evidence in the
immutable accepted generation, hash-bind it to the receipt, and verify and
preserve it across later advances. A failure must leave the previous accepted
set usable. Legacy Stage 1 generations remain readable without migration.
Report both the prior and newly accepted versions after success.

If another book has advanced the catalog, refuse the stale candidate and
preserve it for comparison. Rerun the stage against the current base and
review the reconciled proposal under a new candidate ID.

### Interrupted runs and targeted work

```sh
bin/nmc assess "Flee Mortals" --resume
bin/nmc assess "Flee Mortals" --only narrative --npc NPC-00142
bin/nmc assess "Flee Mortals" --only mechanical
```

- `--resume` continues a compatible interrupted run. Verify the bound
  inputs and identify the run before scheduling missing work. If the
  selection is ambiguous, list the runs and stop.
- `--npc` limits a correction to an existing entry in the selected book.
  `--only` selects one assessment. Reuse valid independent results and
  recheck all affected dependencies. Acceptance still covers the book.
- A changed entry boundary or source evidence can invalidate enrichment and
  both assessments. Show the affected entries and earliest stage requiring
  renewed review. Never attach accepted enrichment silently to changed evidence.
- `--dry-run` checks inputs and reports planned work without allocating IDs,
  changing state or submitting model requests. `--verbose` adds diagnostics.
  `--json` emits machine-readable results for automation.

Distinguish success, review required, incomplete execution, blocked
validation and execution failure in both output and exit status. Report
the accepted catalog separately from the status of any pending work.

## 6. Repository boundaries

The names below describe ownership. A pipeline run never creates or
publishes a repository.

- **`monster-finder-design`** holds the specifications, diagrams and
  empty template. Keep this material suitable for public distribution.
- **`mf-pipeline`** is public from the first commit. It owns `bin/nmc`,
  extraction, reconciliation, validation, review and catalog adoption.
  Public tests must run without access to a private library.
- **`af-source-md`** is the public Ruby library for source resolution and
  page access. Keep any extensions reusable across catalogs.
- **`af-source-md-data`** remains the private, authoritative Markdown
  corpus. It owns the source registry and book-specific file mappings.
- **`mf-catalog-data`** is the private home for accepted NMC workbooks,
  persistent identity mappings and durable acceptance records. Retain the
  accepted source boundaries and decisions needed to resume work after
  clearing temporary files.
- **`mf-pipeline-data`** is optional and private. Start with a private
  working directory for runs, evidence, reports, decisions, model outputs
  and candidates. Introduce this repository if those artifacts need
  versioned retention. The accepted catalog remains in `mf-catalog-data`.

Keep local paths, credentials, source excerpts, populated workbooks and
private review material out of public commits, examples and CI logs.

### Source access

Configure the Book Library, Markdown root and registry, original PDF root,
design inputs, accepted catalog and private working directory once. Add
model and worker settings when implementing Stage 3. The operator supplies
the book name for each run. Record the exact inputs and revisions used.

Use `AFSourceMD::SourceResolver` for book resolution and
`AFSourceMD::SourceDocument` for page access. A unique filename match is
useful for discovery. Confirm the exact edition before accepting rows.
Handle source registration and corrections separately from ingestion.

The reader prefers printed markers and falls back to PDF markers. Stage 1
needs both coordinates. A proposed extension to `af-source-md` would expose
both sets of markers with their kind, original label and byte offset.
Preserve existing page lookup behavior for Adventure Finder.
Keep monster-specific recognition and inclusion rules in `mf-pipeline`.
Store any required per-book index locations in private data. Introduce a
shared registry change only after checking existing consumers.

## 7. First implementation and acceptance tests

Target `status`, `identify`, `review` and `accept` first. Start with a
verified sample from *Flee, Mortals!* and then reconcile the entire edition
against the owned source. A sample run cannot establish book coverage.
The owner reviews the evidence and accepts the full Stage 1 candidate.

1. Compare the proposed identities with the source, including companion
   and retainer lists. Check a page with two separate profiles. Verify
   that new rows populate only A–D and all other books remain unchanged.
2. Correct a boundary through the decision file. Verify that the previous
   candidate is refused and the replacement can be reviewed and accepted.
3. Repeat the same book. Expect `NO CHANGES`, stable IDs and no duplicates.
   Repeat with a reordered test baseline. A distinct edition containing a
   same-name profile must receive its own entry.
4. Remove printed-page evidence from a test input. With no other supporting
   evidence, expect the entry to stay in staging and acceptance to fail.
5. Test a modified candidate, a stale base and an interrupted adoption
   separately. Reject the first two. After interruption, verify that the
   workbook, mapping and acceptance record still agree.

For Stage 2, exercise the continuous identify/accept/enrich/review/accept
journey in a disposable synthetic catalog, reopen it and verify an unchanged
enrichment reports `NO CHANGES`. Include stale base/source/candidate, incomplete
walking/flying evidence, unresolved active evidence, invalid typed values,
unauthorized changes, interrupted adoption, other-book preservation and
legacy Stage 1 regression. Unavailable deferred lair material must not block
an otherwise valid run. Then qualify all accepted identities in a disposable
copy of the accepted book catalog without advancing production.

Before broader extraction, exercise the additional checks in the pipeline
structure and NMCMCD. Agree on calibration thresholds before the assessment
pilot. Storage format, worker concurrency, model choice, prompt versions,
exit code numbers and the exact decision file schema remain open.

[pipeline]: ./NMC_Pipeline-structure-v1.1.md
[definition]: ./NMCMCD_NPC-Master-Catalog-Definition-v1.1.0.md
[template]: ./NMC_NPC-Master-Catalog_v0.2.1.xlsx

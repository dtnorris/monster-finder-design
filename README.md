# Monster Finder

Monster Finder is a project to help game masters find and compare monsters
and non-player characters (NPCs) across the tabletop RPG books they own.

The NPC Master Catalog (NMC) is a searchable spreadsheet. Each row points
to one independently usable stat block by book, edition and printed page.
If two books present different versions of the same creature, you can
compare them side by side and turn to either book for the full rules.

## Explore the design

- [Catalog definition][definition] explains which entries qualify and what
  each field means.
- [Pipeline design][pipeline] describes how to identify entries, extract
  published facts and assess each creature, one book at a time.
- [Operator interface][operator] shows the planned commands for running
  each stage, reviewing changes and accepting a new catalog.
- [Blank workbook][workbook] shows the catalog layout.

## Public tools, private libraries

This repository contains the design and blank template. The planned
`mf-pipeline` command-line tool will use [af-source-md][reader] to read
page-marked Markdown from your own books.

You supply the source material. Keep PDFs, converted text, review files
and populated catalogs in private storage. When reporting a problem,
use a small example you can share publicly.

The [MIT license](./LICENSE) covers this repository's original material.
Third-party books remain subject to their own terms.

[definition]: ./NMCMCD_NPC-Master-Catalog-Definition-v1.0.1.md
[pipeline]: ./NMC_Pipeline-structure-v1.0.md
[operator]: ./NMC_Operator-interface-v1.0.md
[workbook]: ./NMC_NPC-Master-Catalog_v0.2.1.xlsx
[reader]: https://github.com/dtnorris/af-source-md

# Roadmap

Open work only; an item is `## RM<n> — title` with its state and owner under it. Written 2026-11-24 from the
8 open issues, PR #27 and `docs/opengenes-*.md`. Toolchain on this machine: `uv sync` done, `uv run pytest`
650 passed / 10 skipped (14 min); `dolt` 2.7.7 in `~/.local/bin` (release binary; conda-forge has none); no pre-commit config
exists, so `CLAUDE.md` and `AGENTS.md` are kept identical by hand.

## RM5 — #16 validate the printable protein models

**State:** unattended
**Owner:** lead
**ETA:** 2027-01-31

`scripts/validate_stl.py` (2026-11-25) cross-checks the 75 report rows and 75 STL files against the database's PDB/UniProt ids. First run: 11 report rows have no gene and no gene uses their PDB id (5W21, 3HH2, 7S5H, 3F1P, 5F3B, 5UDZ, 8Y02, 9C5S, 5MEO, 5VAQ, 9QNG: orphan files, to delete or map; the maintainer's call, they are LFS-tracked); every STL file has a report row (the extra directory entries are not STLs); every model is reported not watertight (cartoon renders with many shells, expected, but a print check on one model with a slicer is still missing). Next: decide the orphans with the maintainer, then compare a few models with their PDB structure by eye (someone with a viewer).

ETA basis: Remainder waits on the maintainer: the 11 orphan STL files (keep or delete) and someone with a viewer for the by-eye and slicer checks. The lead asks again at each month's start.

## RM7 — OpenGenes wave 4: 130 never-reviewed genes

**State:** parked
**Owner:** lead
**ETA:** 2027-03-31

The brief's 8 input artifacts live in the maintainer's science session (not on this server), (`dolt` 2.7.7 is installed in `~/.local/bin` from the release binary, 2026-11-26). Desk question #93 closed by its default on 2026-12-26 (D5): the wave is parked.

ETA basis: Parked until the maintainer puts the 8 input files into the repo (or names another way); the lead asks again when the roadmap's UI items have been viewed, at the first wake of each month.

## RM8 — #13 gene interaction scores

**State:** parked
**Owner:** lead
**ETA:** 2027-03-31

Desk #86 closed by its default on 2026-12-24 (D2): parked until the UI work is done, then designed with the maintainer. No attribute numbers are invented meanwhile.

ETA basis: Parked until the maintainer has viewed the mobile and UI fixes (RM2-RM4, RM9, RM10, RM13, RM14); the lead checks the roadmap on the first wake of each month.

## RM9 — #17 custom builds: put the preset tables into Dolt

**State:** parked
**Owner:** lead
**ETA:** 2027-03-31

Code landed 2026-11-27 (loader, "Start from a build" row, apply event; built, not viewed). The row appears only when `build_presets` / `build_preset_genes` exist in the database; `data/dolt_migrations/001_build_presets.sql` creates them with three draft presets. When they have synced: add both tables to `scripts/export_db_csv.py` and `scripts/seed_db.py` (they list tables by hand), and drop this item.

Desk question #95 closed by its default on 2026-12-27 (D6): nothing changes, the site shows no preset row. ETA basis: parked until the maintainer applies the SQL file in Dolt or gives the lead write access; the lead asks again at the first wake of each month.

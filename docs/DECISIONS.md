# Decisions

Settled with the maintainer, numbered in sequence. Newest last.

## D1 — The site's address is `https://enhancement.bio` (2026-11-24)

The maintainer first wrote `enhanced.bio` at adoption, then corrected it: "sorry, url https://enhancement.bio/".
`CLAUDE.md` and the code already say `enhancement.bio`; nothing is renamed.

## D2 — Gene interaction scores are parked until the UI work is viewed (2026-12-24)

Desk question "Should gene interaction scores (issue 13) be built now?" ran out its term with no answer, so its stated
default took effect: option 2, park until the mobile layout, category fold and tutorial fixes are done, then design it
with the maintainer. Rejected: building it now, which needs attribute numbers for 106 genes with no scientific source.
Desk question #86.

## D3 — Visual changes are checked by the maintainer looking at the running site (2026-12-24)

Desk question "How should visual website changes be checked?" ran out its term with no answer, so its default took
effect: option 1, the maintainer looks at the running site after each batch; every visual item stays "built, not
viewed" until then. Rejected: a headless browser on the server, which needs a browser on the shared login node.
Desk question #87.

## D4 — This repository has no pm, so the lead holds roadmap-check and ownership-calls (2026-12-25)

The kit named both duties on the lead, acting, because no seat here holds them by its role (kit decisions D406, D407).
The lead gave each open roadmap item an ETA and named what it waits on and who rechecks. Every item here is owned by
the lead; no ownership question is open. Rejected: asking the maintainer to seat a pm, which no open work needs.

## D5 — The wave-4 gene data is parked (2026-12-26)

Desk question #93 (where the brief's input files are, and how to get dolt) ran out its term with no answer, so its
stated default took effect: option 3, park the wave until the roadmap's UI items are done. Rejected: the maintainer
supplying the files now, and the lead rebuilding the triage from the OpenGenes tables, which costs weeks and may not
match the split the brief already reviewed.

## D6 — The class-preset tables stay out of Dolt for now (2026-12-27)

Desk question #95 (apply the preset SQL in Dolt, or give the lead write access) ran out its term with no answer, so its
stated default took effect: nothing changes and the site shows no preset row. The code stays in place and shows the row
once the tables exist. Rejected: a Dolt write credential on the shared cluster machine, and the maintainer applying the
SQL now.

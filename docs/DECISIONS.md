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

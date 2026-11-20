# Contributing to PICnUSB Hardware

## Licence

The original design source is licensed under the
[CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENCE)
(CERN-OHL-S v2). By submitting a pull request, patch, or other contribution,
you confirm that you have the right to submit it under that licence.

Bundled third-party assets are identified separately in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Do not add, copy, or modify a
third-party library asset without recording its applicable licence, copyright,
and attribution.

## Developer Certificate of Origin (DCO)

This project uses the [Developer Certificate of Origin](https://developercertificate.org/)
(DCO), not a separate Contributor License Agreement. Every commit in a pull
request must include a `Signed-off-by` trailer, certifying that you wrote the
change or otherwise have the right to submit it.

Create signed-off commits with:

```text
git commit -s -m "Your commit message"
```

This adds a trailer such as:

```text
Signed-off-by: Your Name <your.email@example.com>
```

Use your real name and a reachable email address. To correct a missed sign-off,
use `git commit --amend -s` before opening or updating a pull request.

## Design files and generated outputs

Keep schematic PDFs in `electronics/exports/`. Export the Gerber ZIP, BOM, and CPL to `electronics/jlcpcb/production_files/` and the individual Gerber and drill outputs to `electronics/jlcpcb/gerber/`. Update the affected exports when changing the design.

Record file-level licence information in [LICENSES/dep5](LICENSES/dep5). Run `python LICENSES/dep5.py validate` from the repository root to check it.

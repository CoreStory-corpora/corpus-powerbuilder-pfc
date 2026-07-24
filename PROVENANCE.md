# Provenance

This repository is a **hard copy**, not a GitHub fork, of:

https://github.com/OpenSourcePFCLibraries/2019

taken at upstream commit `c47b618f23c022cf57e3f19d3ed5cfdb1a59b5d2` (2026-06-20)
and committed here as a single clean snapshot with no inherited commit history.

## What this is

**PFC (PowerBuilder Foundation Classes)** — Sybase's (now Appeon's) official
PowerBuilder application framework, bundled with every PowerBuilder install
since PB5 (1995), open-sourced at PB10 (2005), and still actively
maintained today. This specific repo is the PB **2019** version. Real,
substantial plain-text PowerScript source: `.sru` (user objects), `.srd`
(datawindows), `.srw` (windows), `.srm` (menus), `.srs`, `.sra`, `.pbr`,
`.srj`, `.srf` — confirmed genuine `$PBExportHeader$`-prefixed text export
format, not compiled. Also bundles a demo application ("PEAT") and an
examples workspace, not just a bare library.

Unlike the CMS/CardDemo/VFPX corpora already gathered, PFC is **actively
maintained** — newer version repos exist (up to 2025) in the same
`OpenSourcePFCLibraries` GitHub org. The 2019 version was chosen for broad,
well-tested `.sru`/`.srd`/`.srw`/`.srm` coverage, not because it's the
newest available.

## Why a hard copy instead of a fork

This repo exists as a **test/eval corpus** — real-world PowerBuilder code
used to benchmark code-intelligence tooling. Not tied to any one consumer;
any tool needing a labeled PowerBuilder corpus can use it. A GitHub fork
would carry the full upstream commit history forward and stay linked in
GitHub's fork network, neither of which is wanted for a corpus repo that
should stay small and self-contained.

## License / redistribution

MIT License, copyright (c) 2017 Open Source PowerBuilder Foundation Class
Libraries. Carried forward verbatim in `LICENSE.txt`.

## Updating

Since upstream is actively maintained, a genuine refresh is possible later
(e.g. to pick up the 2022 or 2025 version instead) — but that would be a new
snapshot replacing this repo's contents wholesale, not a merge; there is no
tracking relationship to upstream to preserve.

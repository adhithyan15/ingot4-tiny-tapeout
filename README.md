![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/checks/badge.svg)

# Ingot-4 for Tiny Tapeout

Ingot-4 is a small 4-bit CPU built from gate-level netlists. This repository
packages it as a [Tiny Tapeout](https://tinytapeout.com) project.

- **What the chip does and how to drive it:** [docs/info.md](docs/info.md).
- **Pin assignments:** [info.yaml](info.yaml).

**Status: not submitted.** The tile count and the ROM clock condition are
still marked `OWNER-TODO` (see [Before submission](#before-submission)). The
tile count is provisional until the hardening run reports the real area.

Timing is targeted at 25 MHz (`CLOCK_PERIOD` 40 ns in
[src/config.json](src/config.json)); the design is documented at 1 kHz
([info.yaml](info.yaml)). The `gds` workflow has yet to be confirmed green
on CI with this target.

## This is a mirror

The source of truth is the
[coding-adventures](https://github.com/adhithyan15/coding-adventures)
repository. The files listed in [PROVENANCE.sha256](PROVENANCE.sha256) are
generated there by `code/programs/rust/ingot4-tt-package`, and
[PROVENANCE](PROVENANCE) names the exact commit they came from. These files
include `info.yaml`, `docs/`, `src/*.v`, `test/` and the `test` workflow.

**Do not edit the generated files here.** Change the generator in
coding-adventures, then sync. Each sync commit says
`Generated from coding-adventures@<commit>`.

### Where the other files come from

- **From the Tiny Tapeout template.** The `gds`, `docs` and `fpga` workflows,
  `.devcontainer/` and `.vscode/` are unchanged. `src/config.json` is modified:
  `CLOCK_PERIOD` is 40 instead of 20. All of these are under the Apache
  License 2.0, with the template commit named in [NOTICE](NOTICE).
- **Written for this repository.** These are this README, `NOTICE`,
  `PROVENANCE`, `checks/` and the `checks` workflow.

## What runs on every push

| Workflow | Source | What it does |
|---|---|---|
| `gds` | template | Hardens the design with LibreLane (sky130), runs the precheck, then runs the gate-level test (`GATES=yes make` in `test/`) and builds the viewer. |
| `test` | generated | RTL simulation of `test/tb.v` with Icarus Verilog. It runs 12 programs and compares the final state of each with its `.exp` file. |
| `docs` | template | Checks and renders `docs/info.md`. |
| `checks` | this repo | The extra checks below. |

The `checks` workflow runs three scripts. You can also run them locally from
the repository root.

- **`checks/lint.sh`**
  - Runs Verilator `--lint-only -Wall` on the design.
  - The warnings must be exactly those listed in
    `checks/verilator-allowed.txt`: two unused internal nets of the generated
    core.
  - A new warning fails the check, and so does a listed warning that
    disappears.
- **`checks/synth.sh`**
  - Runs Yosys generic synthesis with `hierarchy -check` and `check -assert`.
  - Requires every flip-flop to have an asynchronous reset.
  - The flop count is pinned at 115.
  - The generic cell count must stay within a budget of 700. This is a
    regression budget, not the sky130 area.
- **Provenance and `checks/regen.sh`**
  - Checks the generated files against `PROVENANCE.sha256`.
  - Clones coding-adventures at the recorded commit and runs the generator's
    `check`. That confirms the files here are byte for byte what the
    generator writes, with no file missing or extra.
  - If the recorded commit is not yet published, this step warns instead of
    failing.

The checks were tried by breaking things on purpose, and each one failed:
- an edited testbench byte;
- an unused signal added to the wrapper;
- a flip-flop without reset added to the wrapper.

## What the evidence covers, and what it does not

The coding-adventures repository holds the evidence for the CPU core. This
repository adds the Tiny Tapeout wrapper and the checks above. See
`code/specs/PF46-ingot-4-cpu.md` §14 there for the full list.

Two things are not covered by any check yet:
- **The ROM operating condition.** The board's microcontroller drives the
  clock and presents each instruction byte before the next rising edge.
- **The hardened design's timing.**

## Before submission

These steps are for the owner:

1. **Confirm the `gds` workflow is green** with the 25 MHz timing target.
2. **Confirm the tile count** once the `gds` workflow has reported the area.
3. **Confirm the ROM clock condition** (`clock_hz` in `info.yaml`).
4. **Enable GitHub Pages** for the results page (see the
   [Tiny Tapeout FAQ](https://tinytapeout.com/faq/)).
5. **Submit** through the Tiny Tapeout site.

Change `OWNER-TODO` fields in the generator in coding-adventures, then sync.

## Licence

- This project's own files are under the MIT License ([LICENSE](LICENSE)).
- The files taken from the Tiny Tapeout template are under the Apache License
  2.0 ([LICENSE-tinytapeout-template](LICENSE-tinytapeout-template),
  [NOTICE](NOTICE)).

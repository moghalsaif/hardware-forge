# Hardware Forge: Physical Engineering for Claude

Design parts and assemblies in Claude. Check how they fit and move, then see which tests to repeat when a design changes.

Hardware Forge is a Claude adaptation of Tony Loehr's open-source Physical Engineering plugin (Apache-2.0, preview). It is not affiliated with or endorsed by the original author or OpenAI.

**[Install](#install)** · **[Try Lantern 65 Studio](references/lantern-65-studio/README.md)** · **[Watch the flight](references/simulation.md#flight-test-in-isaac-sim-on-brev)** · **[Run a revision](#revise-the-guard)** · **[Bring your own files](references/tool-exchange.md)**

## Lantern 65 Studio

[![Lantern 65 Studio with the four guards, populated controller and orange camera canopy](assets/lantern-65-studio.jpg)](references/lantern-65-studio/README.md)

**All four mounting holes line up. Will the board fit?** The square board hits the frame in eight places. Follow the trimmed board from KiCad to a four-ring course in Isaac Sim on Brev.

[Reproduce the eight collisions](https://github.com/openai/community-plugins/tree/main/docs/media/physical-engineering/lantern-65-studio/fit) with the frame, three board outlines and comparison script. Download these files separately and prepare the [CAD runtime](references/assembly-designs.md#prepare-the-runtime-once).

| [1. CAD](references/lantern-65-studio/README.md#1-choose-an-outline) | [2. PCB Design](references/lantern-65-studio/README.md#2-trace-a-signal-to-a-physical-location) | [3. Simulation](references/simulation.md) |
| --- | --- | --- |
| [![Board material intersecting a frame rib](assets/lantern-clash.jpg)](references/lantern-65-studio/README.md#1-choose-an-outline) | [![M4 trace on the Rev A board in KiCad](assets/lantern-route.jpg)](references/lantern-65-studio/README.md#2-trace-a-signal-to-a-physical-location) | [![Lantern 65 lifting off in Isaac Sim](assets/lantern-takeoff.jpg)](references/simulation.md) |
| Which outline fits the frame? | Which motor does M4 control? | Can Lantern 65 clear four rings? |

At the front-left motor, a wider guard cleared the blades but caught a power lead. [See how Codex found and fixed it](references/lantern-65-studio/revision/README.md), or [try it yourself](#revise-the-guard).

## What you can do today

**Working on your own design?** [Check two STEP files](references/fit.md), [build a mechanical gauge from scratch](references/new-assembly.md) or [trace a change through a project](references/tool-exchange.md#trace-a-change-through-the-project).

| Task | What you get |
| --- | --- |
| [Design a part](references/custom-part.md) or [build an assembly](references/new-assembly.md) | Editable Python CAD, STEP solids, printable meshes and measurements against your requirements. |
| [Design or revise a KiCad board](references/circuit-authoring.md) | Schematic wiring, specified copper routes, native checks and [fabrication exports](references/board-design.md) with a populated model. |
| [Check the fit](references/fit.md) | Align solids from different tools. Measure gaps, inspect the exact overlap and allow for moving parts. |
| [Run or review a simulation](references/simulation.md#use-simulation-to-answer-a-design-question) | Editable project code, native measurements and a decision tied to the tested revision. |
| [Trace a change](references/tool-exchange.md#trace-a-change-through-the-project) | Find downstream checks that need review, even before an export changes. |
| [Prepare a handoff](references/assembly-designs.md) | Rebuild a design with its sources, exploded viewer, bill of materials (BOM) and checks. |

You can build editable Python CAD, measure fit and review simulation results without KiCad. Native PCB edits and electrical checks use a separate [KiCad installation](references/board-design.md). For FreeCAD, Onshape, Altium Designer and other editors, bring [STEP solids](references/step-examples.md), parts tables and reports. Keep native edits in the original project. The [tool guide](references/tool-exchange.md) lists what to export. Keep PLM and supplier work in the owning systems.

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add moghalsaif/hardware-forge
/plugin install hardware-forge@hardware-forge
```

Or add the `.plugin` bundle in Claude. Then start a new chat in a writable project folder. Skills appear as `hardware-forge:engineer-subsystem`, `hardware-forge:verify-engineering-design` and `hardware-forge:prepare-engineering-handoff`.

[Requirements by task](references/compatibility.md)

## What this plugin runs, downloads and sends

Read this before installing. The plugin is skills, reference documents and Python scripts. It has no hooks, no bundled executables and no MCP servers.

- **Local code.** The skills tell Claude to run the bundled Python scripts in `scripts/` and `tools/` on files in your project folder, and to run project code you or Claude wrote (for example CAD generators). Review any code you receive from others before running it.
- **One network download.** `engineering.py setup` creates a Python environment and installs pinned packages (build123d, Open Cascade bindings and related libraries, listed in `scripts/requirements.txt`) from pypi.org using `uv`. Nothing else in the scripts opens a network connection. The CAD backend's telemetry is disabled.
- **Optional firmware example.** The Pip example's firmware build (`references/pip/controller/firmware`) fetches Betaflight source from GitHub only if you run it without a local source archive. It is off by default.
- **Optional separate software.** KiCad, MuJoCo and NVIDIA Isaac Sim are not included. The scripts call them only if you install them, and only on files you point to.
- **No credentials, no outbound data.** The plugin asks for no API keys, sends no project data anywhere, and does not read environment secrets. Quote and purchase requests are prepared locally as files for you to send.
- **Files it writes.** Studies, deliveries and viewers are written to a folder you choose. The CAD runtime goes in `~/.cache/physical-engineering/runtime` unless `PE_RUNTIME` says otherwise.

## Origin

This is a Claude port of the open-source Physical Engineering plugin by Tony Loehr in [openai/community-plugins](https://github.com/openai/community-plugins/tree/main/plugins/physical-engineering), version 0.5.0-preview.3, Apache-2.0. See [NOTICE.md](NOTICE.md) for what changed. The recorded Lantern 65 and Pip examples were produced with OpenAI's Codex and GPT models, so those runs name Codex. Everything you run here uses Claude.

### Try it with just the plugin

How quickly does Lantern 65 settle after a disturbance? The plugin includes [recorded hover data](references/lantern-65-studio/README.md#3-compare-two-simulations) from MuJoCo and Isaac Sim. You can check both runs without installing CAD software, KiCad or a simulator. No GPU is required.

```text
Use the verify-engineering-design skill. Read the bundled Lantern 65 Studio
motion.csv. When does each run first stay within all three recovery
limits after the disturbance ends? Does either meet a 0.90 s deadline?
Show the samples that decide it.
```

To [run a new simulation](references/simulation.md#use-simulation-to-answer-a-design-question), bring your own project and solver. The full Studio aircraft and flight scripts are separate from this preview.

### Revise the guard

This exercise needs the [CAD runtime](references/assembly-designs.md#prepare-the-runtime-once), tested on Apple silicon Macs with Python 3.14 and uv. Start in a new workspace. The [guard challenge](references/lantern-65-studio/revision/brief.md) includes editable dimensions and a STEP checker for the front-left corner.

```text
Use the engineer-subsystem skill for the Lantern 65 guard challenge.
Measure the starting design. Leave at least 0.80 mm at the blade tip
after allowances and keep the power lead clear. Revise and recheck
until both pass. Show me the failed exports and the final fit.
```

Prefer to follow the board from the video? [Trace the gyro into a five-board parts list](references/lantern-65-studio/README.md#2-trace-a-signal-to-a-physical-location) using the included placements.

## Other exercises

### First measurement

For a CAD-only introduction, try the [sensor enclosure](references/assembly-designs.md). The plugin includes the board model. Or [measure two STEP files](references/fit.md) you already have.

```text
Use the engineer-subsystem skill. Prepare the CAD runtime if needed. Copy the
sensor-enclosure example here and build it. Show me the exploded assembly.
Can we raise the board 0.50 mm and still leave at least 6.10 mm under
the lid? Measure both positions, keep the original and show me the gap.
```

Expect **6.20 mm** originally and **5.70 mm** after the move. Only the original meets the requirement.

### Can a technician still insert the plug?

Start with the [indicator board and cover](references/indicator-enclosure.md). Give Claude the saved board, populated export, placements, cover and plug envelope. Then try this [handoff](references/handoffs.md).

> J1 moved. Which results need review? Keep the old cover and show me where insertion stops. Revise the opening, check the motion again and return the measured clearance and evidence to electrical. We need at least 0.50 mm. Leave enough for another engineer to repeat the check.

Use CAD to measure clearance and a motion study to test the insertion path. If only the acceptance limit changes, rescore the saved measurement. If the placement changes, refresh the export and revisit the affected geometry and motion.

The [MuJoCo diagnostic](references/simulation/mujoco.md) was exercised with 3.8.0. The [Isaac Sim 6.2 diagnostic](references/simulation/isaac-sim.md) passed the native PhysX and RTX camera checks on a Brev RTX A6000. Validate your model and runtime separately. Both runtimes are optional. You can use an existing solver project, review a supplied report or prepare a run for another machine.

## Try it on your project

Open the project folder in Claude. Pick the skill that matches the work. Name the revision and the decision you need to make.

**Check two mechanical parts** using [STEP exports](references/fit.md).

```text
Use the verify-engineering-design skill. Compare both sleeve revisions with
the same pin in their installed positions. We need at least 0.20 mm
between the parts. Show the closest points and how much margin
each revision has. Flag any assumptions about alignment or tolerances.
```

**Design a handheld** from a [brief](references/brief-template.md).

```text
Use the engineer-subsystem skill. Design a handheld around the display drawing,
button travel and board outline in this folder. Compare two mounting
options. Keep the connector accessible and show how the case goes
together. Give me editable geometry and flag dimensions you had to assume.
```

**Check a board change** against an enclosure.

```text
Use the verify-engineering-design skill. Compare both KiCad board revisions with
the Onshape lid export at the mounting datums. We need 0.5 mm minimum
distance from the components to the lid. Show the closest pair. Use the
fitted BOM, placements and export logs to flag missing or uncertain models.
```

**Prepare a prototype build** for review.

```text
Use the prepare-engineering-handoff skill. Rebuild this assembly and check
its parts list against the fitted board. Flag missing models and assumed
dimensions. Give me the editable sources, printable parts and a short list
of measurements to take on the first unit.
```

See [how to take a design through review](references/product-workflow.md) and [how to prepare a parts workbook](references/procurement.md).

## Worked examples

| Start here | What you can repeat |
| --- | --- |
| [Handheld display and window](references/imported-assembly.md) | Bring a supplied solid into a new assembly, check the gap and rebuild with the original inputs. |
| [Two-piece gauge](references/new-assembly.md) | Write a complete assembly from an empty directory and measure a slot between two printable parts. |
| [Indicator PCB](references/new-board/README.md) | Learn schematic wiring and routing on a single LED. |
| [Sensor enclosure](references/assembly-designs.md) | Copy a working recipe with `assembly-init`, inspect the housing and board, and substitute your interfaces. |
| [Whoop 65 assembly](references/whoop-65.md) | Fit purchased board envelopes into an airframe. The [tray exercise](references/session-guide.md) has its own inspection rules. |

For new single-part studies, `init` now defaults to `mechanical-part`. Select `--profile drone-module` explicitly for the tray exercise. For a new multi-part product, use the [general assembly recipe](references/assembly-designs.md). Existing studies retain their saved profile.

<a id="data-flow-and-scope"></a>

## Permissions

The plugin reads and writes local project, runtime and delivery files. CAD setup downloads pinned dependencies. Builds execute Python, native tools and reviewed project code. Inspect received source, shell scripts, libraries and executables before running them. The CAD backend uses local state and disables upstream telemetry. Claude still uses the model provider and policies configured by its host.

The impact tool reads local records and their named files. The diagnostics run in separately installed environments and write to a new directory you select. Review runtime licenses, caches, network access and any external assets before launch. These helpers do not provision hosts or transfer projects. Obtain permission before using remote compute or sharing files.

If an assembly recipe contains `inputs/`, review that directory and set `"include_inputs": true` in `assembly.json` to package it. Review the delivery before sharing it. Editable sources, analysis inputs, native board files, supplier terms, logs and viewer links can contain sensitive information. Treat viewer URL tokens as credentials. A quote request is prepared locally. Get approval before disclosure and separate approval before purchase or release.

A passing check covers the specified files, models and limits. Physical fit, electrical performance, environmental tests and any regulated product approvals need their own evidence.

## Development

[Try a commit under review in a temporary profile](references/compatibility.md#try-a-commit-without-replacing-your-catalog).

From the repository root, set `PE_RUNTIME` to the prepared runtime, export `PE_PYTHON="$PE_RUNTIME/bin/python"`, and run `npm run test:physical-engineering`. See the [test guide](https://github.com/openai/community-plugins/tree/main/tests/physical-engineering) for native prerequisites and skips.

[Apache 2.0](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## License

Apache-2.0 for the plugin, as in the original. The Pip example's firmware target header is GPL-3.0-or-later and sits in its own folder with its own `COPYING`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [NOTICE.md](NOTICE.md).

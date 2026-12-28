---
name: spice-netlist-parasitic-checker
description: "SPICE / LTspice Netlist Topology & Gate-Drive Loop Auditor. Use when the user asks to automate spice / ltspice netlist topology & gate-drive loop auditor, run cross ide agents workflows (re, graph-connectivity), or generate validated engineering outputs (spice_audit.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# SPICE / LTspice Netlist Topology & Gate-Drive Loop Auditor

## Purpose
Power-electronics SPICE decks fail with 'timestep too small' or floating-node singularities when snubbers and ground paths are miswired.

## Engineering Context
Parses SPICE netlists, checks DC paths to node 0, validates gate-driver damping ratios, and flags missing parasitic ESR/ESL.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `audit_spice_netlist.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/audit_spice_netlist.py`

| Flag | Description |
| --- | --- |
| `--netlist` | CLI parameter for `audit_spice_netlist.py` |
| `--dry-run` | CLI parameter for `audit_spice_netlist.py` |
| `--output` | CLI parameter for `audit_spice_netlist.py` |

Example invocation:
```bash
python .agents/skills/spice-netlist-parasitic-checker/scripts/audit_spice_netlist.py --input .agents/skills/spice-netlist-parasitic-checker/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `spice_audit.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.

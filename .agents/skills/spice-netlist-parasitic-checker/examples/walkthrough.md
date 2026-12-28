# Prompt Walkthrough: SPICE / LTspice Netlist Topology & Gate-Drive Loop Auditor

## Example User Prompt
> "Use `spice-netlist-parasitic-checker` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `spice-netlist-parasitic-checker` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/spice-netlist-parasitic-checker/scripts/audit_spice_netlist.py --input .agents/skills/spice-netlist-parasitic-checker/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.

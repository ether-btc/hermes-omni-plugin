# hermes-omni-plugin

**Plugin Type:** Hermes Agent Plugin  
**Purpose:** OMNI signal distillation for Hermes Agent terminal output  
**Repository:** https://github.com/ether-btc/hermes-omni-plugin

## What It Does

hermes-omni-plugin bridges the [OMNI Semantic Signal Engine](https://github.com/fajarhide/omni) into Hermes Agent, providing local-first terminal output distillation, rewind retrieval, stats, and diagnostics.

OMNI reduces noisy development output (build logs, test results, etc.) before it reaches the AI agent, saving tokens and improving signal clarity.

## Capabilities

### Tools

- `omni_compress` — distill arbitrary text through OMNI without executing commands
- `omni_rewind` — retrieve full raw output from OMNI RewindStore when distilled summary was too aggressive
- `omni_stats` — view OMNI token/cost savings
- `omni_doctor` — run OMNI diagnostics
- `omni_status` — inspect plugin config and resolved OMNI binary
- `omni_cmd` — execute shell command and distill output (disabled by default, opt-in)

### Hooks

- `transform_terminal_output` — transparently distill Hermes terminal output before it enters model context (enabled by default)

### Slash Commands

- `/omni status` — show plugin status
- `/omni stats [period]` — show stats (today, week, month, session)
- `/omni doctor [--fix]` — run diagnostics
- `/omni config-path` — show config file path
- `/omni reset-config` — reset config to defaults

## Installation

```bash
# Install into Hermes Python environment
HERMES_PY="${HERMES_PY:-$HOME/.hermes/hermes-agent/venv/bin/python}"
"$HERMES_PY" -m pip install git+https://github.com/ether-btc/hermes-omni-plugin.git

# Enable in ~/.hermes/config.yaml
# plugins:
#   enabled:
#     - hermes-omni-plugin

# Restart Hermes
hermes gateway restart
```

## Configuration

Config file: `~/.hermes/plugin-data/hermes-omni-plugin/config.json`

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Master switch |
| `omni_path` | `"omni"` | Path to OMNI binary |
| `timeout_seconds` | `120` | Max wait for OMNI operations |
| `enable_transform_terminal_output` | `true` | Auto-distill terminal output |
| `enable_omni_cmd` | `false` | Enable command execution tool |
| `max_input_chars` | `1000000` | Max input to OMNI |
| `max_output_chars` | `80000` | Max output from distillation |
| `preserve_raw_on_omni_failure` | `true` | Fall back to raw output on failure |

## Prerequisites

OMNI must be installed separately:

```bash
brew install fajarhide/tap/omni
# or
curl -fsSL omni.weekndlabs.com/install | bash
```

Verify with `omni version` and `omni doctor`.

## Safety

- Terminal output distillation is transparent and on by default
- Distilled output is marked with `[OMNI distilled terminal output]`
- `omni_cmd` is disabled by default (opt-in only)
- Dangerous environment variables are sanitized before invoking OMNI
- Local-first: output stays local, no cloud by default

## Dependencies

- Python >= 3.10
- OMNI CLI binary

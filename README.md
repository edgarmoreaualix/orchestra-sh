# Orchestra v3 (bash)

Same orchestrator, no Python. Pure bash + jq.

## Setup

```bash
# Symlink to PATH (one-time)
ln -s ~/100/orchestra-sh/orch /usr/local/bin/orch

# Or alias
echo 'alias orch="~/100/orchestra-sh/orch"' >> ~/.zshrc
```

## Requires

`bash`, `tmux`, `jq`, `git`, `uuidgen` — all standard on macOS.

## Usage

Identical to the Python version:

```bash
cd your-project
orch init
# edit .orchestra/tmp/builder.task
# edit .orchestra/tmp/crafter.task
# edit .orchestra/tmp/critic.task
orch dispatch
orch poll
orch check
orch merge
orch rebase
```

## Config via environment

```bash
ORCH_WORKERS="builder crafter critic"   # Worker names
ORCH_STAGGER=10                          # Seconds between dispatches
ORCH_POLL_INTERVAL=5                     # Poll frequency
ORCH_TASK_TIMEOUT=300                    # Max wait before stalled
ORCH_WORKER_CMD=claude                   # CLI command for workers
ORCH_MERGE_ORDER="builder critic crafter"
```

## Differences from Python version

| | Python (`orch.py`) | Bash (`orch`) |
|---|---|---|
| Lines | ~880 | ~400 |
| Dependencies | Python 3 | bash, jq, tmux, git |
| Config | `.orchestra/config.json` | Environment variables |
| Startup | ~30ms | 0ms |
| State management | Python json module | jq |
| Dispatch helper | Python subprocess | Python one-liner via tmux |

The dispatch still uses a `python3 -c` one-liner inside tmux to safely pass
the prompt to claude without shell quoting issues. Everything else is pure bash.

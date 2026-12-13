# t81-airlock-consumer

Minimal external consumer of the T81 Foundation substrate (`t81>=4.0.0,<5.0.0`).

This repository does **not** vendor or fork `t81-foundation`. It depends on the
locked contracts: fail-closed airlock policy, `t81 hook eval`, doctor smoke,
and receipt envelope quarantine.

## Quick start

```bash
pip install "t81>=4.0.0,<5.0.0"
python3 verify_substrate.py
```

## Canonical surface

| Goal | Command |
|---|---|
| Bootstrap | `t81 mcp init --root .` (or use checked-in `axion_root.apl`) |
| PreToolUse | `echo '{"tool_input":{"command":"git push"}}' \| t81 hook eval --policy axion_root.apl --root . --json` |
| Smoke | `python3 verify_substrate.py` |

CI is intentionally one job: install `t81` from PyPI and run `verify_substrate.py`.

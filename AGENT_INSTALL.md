# Install RRC From an Agent

These steps install RRC in Codex. Please follow the [No Claude request](CLAUDE.md).

## Safety boundary

- Install into an isolated virtual environment.
- Do not request or modify API keys.
- Do not upload or inspect the user's papers during installation.
- Do not alter unrelated agent settings, shell profiles, or Python environments.
- Only write the RRC environment and the selected agent's RRC skill directory.

## Procedure

1. Clone this repository into a temporary working directory.
2. Select `--agent codex`.
3. Run the bootstrap script.

macOS or Linux:

```bash
python3 scripts/bootstrap.py --agent codex
```

Windows PowerShell:

```powershell
py -3 scripts\bootstrap.py --agent codex
```

User scope is the default. Do not use `--force` unless an existing unrecognized destination has been inspected and the user approves replacement.

4. Require the final `doctor` result to report `"ready": true`.
5. Tell the user where the skill was installed and whether an agent restart is needed.

## Invocation

- Codex: mention `$research-reading-contract` in the task.

Do not explain the internal ledger unless asked. Start with the user's scientific reading task.

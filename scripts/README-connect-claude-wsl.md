# Claude Code WSL connection

Last verified: 2026-12-02

`connect-claude-wsl.py` forwards sanitized Claude Code quota snapshots from a WSL session into Whispera's local Windows usage panel. It does not copy authentication files, contact a network service, or read conversation transcripts.

## Use it

1. Open **Whispera → Uso de IA → Conectar Claude Code** in Windows once. This prepares the local collector and Windows-side connection record.
2. In the WSL distribution where Claude Code runs, execute `python3 scripts/connect-claude-wsl.py` from this repository.
3. Start a Claude Code CLI session in that distribution and send a message. The status line forwards only quota windows, percentages, reset times, optional gateway spend values, and local receive time.
4. To undo the connection, use **Desconectar Claude Code** in Whispera. The connector preserves unrelated settings and restores each previous `statusLine` value.

Use `--app-data /path/to/ai-usage` only when Whispera stores its data outside the default Windows profile path. `CLAUDE_CONFIG_DIR` can point to a custom WSL Claude settings directory; it must be an absolute path.

## Safety and backups

The script checks that it runs inside WSL and validates the installed collector with a synthetic fixture before editing user settings. It creates permission-restricted backups of settings it changes, writes files atomically, checks for concurrent edits, and rolls back partial writes. It refuses to overwrite a status line that changed outside Whispera.

Run the focused fixture tests with `python3 -m unittest scripts/test_connect_claude_wsl.py` from the repository root. The tests use temporary files and mocked path conversion; they do not touch the user's Claude configuration.

# Working on Codex SSH Task Bridge

A temporary workaround. Read the [README](README.md) first and check whether
native task tools already work before extending it.

- This repository is public. Never commit hostnames, paths, transcripts, config
  or credentials.
- `codex_ssh_task_bridge.py` is the MCP server.
  `install_codex_ssh_task_bridge.py` installs it.
- Keep the installer's safeguards: plan by default, write only with `--apply`,
  save the prior config, and refuse an entry someone edited by hand.
- Never start or stop an app-server, open a network port, or answer an approval
  request on the user's behalf.
- After a write with an unknown outcome, list and read. Do not repeat it.

Run `python3 -m unittest discover -p test_codex_ssh_task_bridge.py -v`. The tests
use local fakes. A passing run does not prove the Desktop SSH path works.

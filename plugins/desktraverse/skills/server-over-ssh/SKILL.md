---
name: server-over-ssh
description: Manage a remote Linux server or VPS from the user's own computer through DeskTraverse, using the SSH keys already set up there — check status, read logs, look at Docker containers, run updates or deploy scripts, and copy files with scp — carefully and with confirmation for anything that changes the server. Use this whenever the user mentions their server, VPS, droplet, Raspberry Pi, NAS over SSH, "check the logs on the server", "is the site up", "restart the container" or "deploy", and DeskTraverse is connected to the computer that holds their SSH access.
---

# Servers over SSH from the user's computer

DeskTraverse runs commands on the user's computer; that computer reaches the server with its own `ssh`. You never see or handle keys or passwords.

## Connect

1. Ask for, or find, the host: the user's words, `~/.ssh/config` host names (`ssh -G <name>` shows what an alias resolves to without connecting), or recent shell history if the user points to it.
2. Test non-interactively: `ssh -o BatchMode=yes -o ConnectTimeout=10 user@host "hostname; uptime"` with `start_process`.
   - `Permission denied (publickey,password)`: no key is set up for that account. Do not try passwords. Tell the user the one command that adds their public key (for example `type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` on Windows) and that they type the password themselves when asked.
   - Unknown host key: show the fingerprint and ask the user to confirm it before accepting; on first use `-o StrictHostKeyChecking=accept-new` accepts only new hosts, never changed keys.

## Run commands reliably

- One-liners: `ssh -o BatchMode=yes user@host "command"`.
- Anything with quotes, variables or several lines: send the script through standard input so the local shell does not rewrite it. On Windows PowerShell:

  ```powershell
  @'
  set -e
  df -h /
  docker ps --format "{{.Names}} {{.Status}}"
  '@ | ssh -o BatchMode=yes user@host "tr -d '\r' | bash"
  ```

  The `tr -d '\r'` removes Windows line endings. On macOS/Linux use a quoted heredoc: `ssh user@host 'bash -s' <<'EOF' … EOF`.
- Long tasks (updates, builds, deploys): `start_process` returns after `timeout_ms`; follow with `read_process_output`. For something that must survive a dropped connection, start it on the server with `nohup … > /tmp/job.log 2>&1 &` and read the log.
- Interactive programs (`top`, editors, prompts) do not work well; use batch variants (`top -bn1`, `sed`, `tee`).

## Common checks

- Health: `uptime; free -h; df -h; systemctl --failed`
- Logs: `journalctl -u <service> --since "1 hour ago" --no-pager | tail -100`, `docker logs --since 1h <container> 2>&1 | tail -100`
- Web: `curl -sI https://example.com | head -5`, certificate expiry with `echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -enddate`
- Docker: `docker ps`, `docker compose ps`, `docker stats --no-stream`

## Changing a server

Restarts, updates, deploys, config edits, `rm`, firewall and user changes affect a live system. Before running them:

1. say what will change and what the users of that server will notice (for example a minute of downtime);
2. make a backup of any file you edit (`cp file file.bak-$(date +%Y%m%d%H%M)`);
3. wait for a clear yes;
4. run it, then verify (service status, the site answers, logs show no new errors) and report.

Never print secrets from the server (`.env` files, keys, tokens) into the chat; check them with `grep -c` or show only names.

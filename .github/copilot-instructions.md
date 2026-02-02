# Copilot / AI Agent Instructions

Be concise and follow project conventions. This repository is an Ansible-based installer for Openclaw; security and task ordering are the highest priority.

- **Big picture**: this repo orchestrates host configuration (Tailscale, Docker, UFW, Node.js) and then installs Openclaw. Key roles live under `roles/clawdbot/` and tasks are intentionally ordered in `roles/clawdbot/tasks/main.yml`.

- **Critical flows & why**:
  - `docker.yml` runs before `firewall.yml` because `firewall.yml` writes `/etc/docker/daemon.json` and restarts Docker. Changing order breaks installs.
  - Firewall-first posture: UFW + DOCKER-USER + localhost binding (127.0.0.1) are defense-in-depth. See `AGENTS.md` for rationale.

- **Files you should read first**: `AGENTS.md`, `README.md`, `roles/clawdbot/tasks/main.yml`, `roles/clawdbot/templates/daemon.json.j2`, and `roles/clawdbot/tasks/firewall.yml`.

- **Project-specific rules (enforce these exactly)**:
  - Never change the task ordering in `roles/clawdbot/tasks/main.yml` without ensuring `daemon.json` writes and Docker restarts still occur after Docker exists.
  - Port bindings in compose files must bind to `127.0.0.1:HOST:CONTAINER`. Do not use `0.0.0.0`.
  - Do not set `iptables: false` in Docker daemon config (it breaks container networking).
  - Use `community.docker.docker_compose_v2` in Ansible tasks (V2 compose), and prefer `docker compose` on host.
  - No `become_user` in tasks (playbook runs as root).

- **Conventions & patterns**:
  - Use loops instead of repeating tasks; variables live in `roles/clawdbot/defaults/main.yml`.
  - Templates are simple Jinja2; prefer variables over hardcoded paths/ports.
  - Handlers restart services when templates change (e.g., Docker restart on `daemon.json.j2`).

- **How to run checks and tests (commands)**:
  - Syntax check: `ansible-playbook playbook.yml --syntax-check`
  - Dry run: `ansible-playbook playbook.yml --check`
  - Full test (VM): `curl -fsSL https://raw.githubusercontent.com/.../install.sh | bash`
  - Verify firewall & DOCKER-USER: `sudo ufw status verbose` and `sudo iptables -L DOCKER-USER -n`

- **Examples to reference in code reviews**:
  - Task ordering & comments: `roles/clawdbot/tasks/main.yml`
  - Docker daemon template: `roles/clawdbot/templates/daemon.json.j2`
  - Firewall implementation: `roles/clawdbot/tasks/firewall.yml`

- **What to avoid**:
  - Don't hardcode interface names (use dynamic detection used in `after.rules`).
  - Don't expose container ports publicly; if you see `HOST:CONTAINER` without `127.0.0.1`, flag it.

- **If you modify install steps**:
  - Update `README.md` and `docs/security.md` with the reason and testing checklist.
  - Run the testing checklist from `AGENTS.md` before committing.

If anything here is unclear or you want more examples from the repo, tell me which area to expand (tasks, templates, testing, or security). 

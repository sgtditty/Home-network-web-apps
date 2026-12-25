---
name: home-web-app-deploy
description: Build, run, and expose a small web app on a home network from a Proxmox, Debian, and Docker homelab, so it survives restarts and can be opened from phones and PCs on the LAN. Use whenever the task involves creating a web app or dashboard the owner will open in a browser at home, choosing a port, binding to the network, persisting data, running it after a container restart, or fixing "I can't reach the app", "127.0.0.1", "connection refused", or "my data disappeared". Trigger on "web app", "GUI", "dashboard", "LAN", "home network", "port", or "docker compose" for a small personal tool.
---

# Home-network web apps

Make small personal web apps that the owner can open from any device at home, that keep their data, and that come back after a restart. This setup has several traps. The ones below have already caused problems here.

## Known facts about this homelab

- Proxmox host runs a Debian container (LXC) at **10.0.0.105**. Docker runs inside it.
- Paperclip runs in the Docker container `docker-paperclip-1`. Its folder `/paperclip` is a bind mount of **`/root/paperclip/data/docker-paperclip`** on the Debian host, so files under `/paperclip` survive restarts and recreates. Files elsewhere in the container do not survive a recreate.
- The Paperclip container publishes **only port 3100**. A new port is not reachable from the network until it is published, and that is a change the **owner** makes. Agents can't do it.
- Port **5000** is used by the filament tracker. Port **3100** is Paperclip. Use **5100** for the debt app unless told otherwise, and keep a list of used ports in the project README.
- Agents run Hermes as uid **1000**. Files they create are owned by uid 1000.

## Rules

1. **Bind to `0.0.0.0`**, never `127.0.0.1`. `127.0.0.1` means "this machine only" and is the most common reason the owner can't reach an app.
2. **Keep it on the home network only.** Never expose it to the internet, never ask the owner to forward a router port. Say so in the README.
3. **Store all data under `/paperclip/apps/<app-name>/data/`** (SQLite or JSON), never in a temp folder or the container's own filesystem.
4. **Prefer few dependencies.** Python standard library or Flask with a pinned `requirements.txt`. Anything installed with apt or pip inside the Paperclip container disappears if it's recreated.
5. **Don't write secrets or real data into the repo, tasks, or logs.** Use made-up data for demos and tests.
6. **Provide a one-command start** (`./start.sh`) and a health check (`GET /health` returns `ok`).
7. **Add a backup.** A button or script that copies the data file to `/paperclip/backups/<app-name>/` with a date in the name.
8. **Add a basic access control if the data is sensitive** (financial data counts): an optional PIN or password stored hashed, and a note that it protects against casual access only.

## Folder layout

```
/paperclip/apps/<app-name>/
  app.py            # server, listens on 0.0.0.0:<port>
  requirements.txt  # pinned versions, or empty if stdlib only
  start.sh
  README.md         # how to start, port, URL, backup, known limits
  data/             # persistent data (SQLite or JSON)
  tests/
```

## Running it so it survives restarts

A background process started by hand inside Paperclip's container dies when the container restarts. The reliable option is a **separate small container**, managed by the owner with docker compose, that mounts the app folder and restarts automatically. Give the owner this snippet to add to the compose file (under `/root/paperclip`, where Paperclip's compose file lives):

```yaml
  debt-app:
    image: python:3.12-slim
    user: "1000:1000"
    working_dir: /app
    environment:
      - HOME=/tmp
      - PYTHONUSERBASE=/tmp/pyuser
    volumes:
      - /root/paperclip/data/docker-paperclip/apps/debt-snowball:/app
    ports:
      - "5100:5100"
    command: sh -c "pip install --user --no-cache-dir -r requirements.txt && python app.py"
    restart: unless-stopped
```

Then the owner runs `docker compose up -d` from that folder. Change the folder name, port, and command to match the app. This snippet has not been tested on this machine, so the coder and QA should test it and fix it before the owner relies on it. The app folder is the same one the agents write to, so code changes need only `docker restart <container>`.

## How to check it works

From the Debian host:
```
curl -s http://localhost:5100/health
ss -tlnp | grep 5100
```
`ss` should show `0.0.0.0:5100` or `*:5100`, not `127.0.0.1`. Then from another device on the network, open `http://10.0.0.105:5100`. Finally, restart the container and confirm the data is still there.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Works on the server, not from a phone or PC | Bound to 127.0.0.1, or port not published | Bind to 0.0.0.0; owner publishes the port |
| "Connection refused" | App not running (container restarted) | Start it; use the compose service so it restarts itself |
| Data gone after restart | Data stored outside `/paperclip` | Move the data folder under `/paperclip/apps/<app>/data` |
| Port already in use | Another app has it | Pick another port and record it |
| Permission denied writing data | Folder owned by a different user | Make the folder writable by uid 1000 |
| Module not found after recreate | Package installed by hand in the container | Put it in `requirements.txt` and install it on start |

## Output

When finishing a deployment task, report: the URL, the port, where the data lives, how to start and restart, how to back up, and exactly what the owner must do (for example, add a compose service). Include the output of the health check and the restart test.

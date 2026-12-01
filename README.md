# ARTEX Portable

**Self-hosted, LLM-driven autonomous penetration testing in a single folder — zero install, no admin rights, any Windows 10/11 x64 PC.**

This bundle packages the official [ARTEX](https://github.com/BaaRai/ARTEX) v0.6.0 Windows release (AI autonomous pentesting platform: planner + worker agents, dual knowledge graphs, findings with captured-traffic evidence, human-in-the-loop approvals) together with:

- a **portable PostgreSQL 16.16** (nothing is installed on the host),
- **one-click start/stop scripts** with a supervised, auto-restarting server,
- a **one-shot installer for a full portable pentest toolchain** (nmap, nuclei, httpx, katana, subfinder, ffuf, dalfox, ripgrep, Python, sqlmap, Node.js LTS).

Unzip it, double-click one file, and ARTEX's web UI is on `http://127.0.0.1:8787`.

| Tasks | Findings |
| :---: | :---: |
| ![Tasks](https://raw.githubusercontent.com/BaaRai/ARTEX/main/screenshots/tasks.png) | ![Findings](https://raw.githubusercontent.com/BaaRai/ARTEX/main/screenshots/findings.png) |

*(UI screenshots from the upstream [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) project.)*

---

## Quick start

1. **Unzip** to any folder you can write to (e.g. `C:\Users\you\ARTEX-Portable`). Don't run it from inside the zip.
2. **Double-click `START-ARTEX.bat`.**
   - First run initializes the bundled PostgreSQL (up to a minute). Later starts take seconds.
   - Do **not** "Run as administrator" — PostgreSQL refuses elevated users. The script detects it and relaunches itself without admin automatically.
3. Your browser opens **http://127.0.0.1:8787**. On first visit, `/setup` asks for the **one-time setup token** printed in the console (also saved to `logs\setup-token.txt`). Use it to create your admin username/password.
4. **Add an LLM** in *System → LLM*: Anthropic, OpenAI, any OpenAI-compatible `/v1` endpoint, or a keyless local [Ollama](https://ollama.com) (`http://127.0.0.1:11434/v1`). ARTEX's engine idles until a provider is configured. Set worker concurrency to 2+ in *System → Settings*.
5. *(Optional but recommended)* **Double-click `INSTALL-TOOLS.bat`** to arm the agents with the full pentest toolchain (see below), then restart ARTEX once.
6. Create a task (goal + scope) and let it explore. **Only test systems you own or are authorized to test.**

## Scripts

| Script | What it does |
| --- | --- |
| `START-ARTEX.bat` | Starts PostgreSQL + ARTEX (supervisor restarts artex after a crash, with backoff). Opens the UI. Prints the setup token. |
| `STOP-ARTEX.bat` | Stops ARTEX and PostgreSQL cleanly, leaving the database in a clean state. |
| `INSTALL-TOOLS.bat` | One-shot installer for the portable pentest toolchain (below). Idempotent, no admin needed. |
| `OPEN-ARTEX-UI.bat` | Just opens the web UI. |
| `ALLOW-IN-DEFENDER.bat` | One-time fix if Windows Defender blocks `artex.exe` (adds a folder exclusion, UAC prompt). |

## What's inside

```
ARTEX-Portable\
├── app\                 ARTEX v0.6.0 (artex.exe + skills\ + official start.bat)
├── pgsql\               portable PostgreSQL 16.16 (server only, runs from this folder)
├── tools\               created by INSTALL-TOOLS.bat (nmap, nuclei, ...)
├── pgdata\              database cluster (created automatically on first run)
├── appdata\             tool configs/caches, kept inside the bundle
├── nuclei-templates\    created when nuclei templates are downloaded
├── logs\                runtime logs + setup-token.txt
└── README-PORTABLE.txt  the same quick guide, as plain text
```

Everything — database, task data, findings, tool configs — lives inside this folder. Copy/zip it to back up or move to another PC.

## The portable pentest toolchain (INSTALL-TOOLS.bat)

ARTEX's worker agents use whatever tools are on `PATH`. `INSTALL-TOOLS.bat` gives them, portably (into `.\tools\`, nothing registered on the system):

| Tool | Source |
| --- | --- |
| nmap 7.99 (ncat, nping; extracted from the official setup.exe) | nmap.org |
| nuclei (+ templates) | projectdiscovery/nuclei |
| httpx | projectdiscovery/httpx |
| katana | projectdiscovery/katana |
| subfinder | projectdiscovery/subfinder |
| ffuf | ffuf/ffuf |
| dalfox | hahwul/dalfox |
| ripgrep (rg) | BurntSushi/ripgrep |
| Python 3.12 (embeddable) | python.org |
| sqlmap (+ `sqlmap` command shim) | sqlmapproject/sqlmap |
| Node.js LTS (+ npm, npx) | nodejs.org |

All downloads come from the projects' official release sources and are **SHA-256-verified** where a digest is published. Already-installed tools are skipped; reinstall with `powershell -File INSTALL-TOOLS.ps1 -Force`. `START-ARTEX.ps1` puts `.\tools\*` on `PATH` for ARTEX's workers automatically.

Running `INSTALL-TOOLS.bat` **as administrator** additionally installs the **Npcap** driver (faster nmap SYN scans; without it nmap uses connect scans) and adds a Windows Defender exclusion for the folder.

## Security notes

- **Loopback only**: the UI/API binds `127.0.0.1:8787`, the recording proxy `127.0.0.1:8788`, PostgreSQL `127.0.0.1:54329`. Nothing is exposed to the network.
- **First-run claim**: the `/setup` page requires the one-time token printed at startup; login is rate-limited.
- **Defender false positive**: some Defender signature versions flag fresh Go binaries like `artex.exe` (e.g. `Trojan:Win32/Kepavll!rfn`) and block it from starting. The binary is the official v0.6.0 release asset, taken from a release zip whose SHA-256 was verified against GitHub's release digest. If Defender complains: click *Allow*, or run `ALLOW-IN-DEFENDER.bat` once. Verify any time:
  `certutil -hashfile app\artex.exe SHA256` → `b14c0d1fe8d8b4e516f25b4d10501c53ae93c8b76cd525d911f1548facbe5529`
- **LLM keys** are stored encrypted at rest in the local database (key in `app\jwt.key` / `secret.key`) — back up the whole folder to keep them.

## Stopping, moving, resetting

- **Stop**: `STOP-ARTEX.bat` (or Ctrl+C in the START window, then `STOP-ARTEX.bat` for the database).
- **Move/backup**: stop, then copy the whole folder. It runs from anywhere.
- **Reset to fresh**: stop, delete `pgdata\` and `app\data\` (all tasks/findings/settings are lost), start again.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "PostgreSQL did not become ready" | Check `logs\postgres.log`; another PostgreSQL may use port 54329 — edit `$PgPort` at the top of `START-ARTEX.ps1`. |
| artex.exe won't start | `logs\artex.log`; see the Defender note above. |
| Setup token lost | `logs\setup-token.txt` (re-printed on every start until the admin password is set). |
| nuclei "no templates" | Run `tools\nuclei\nuclei.exe -update-templates` (with `HOME` pointing at the bundle, i.e. from a START console). |

## Updating

To upgrade ARTEX: download the new [release zip](https://github.com/BaaRai/ARTEX/releases), stop the stack, overwrite `app\artex.exe` and `app\skills\`, keep `pgdata\` and `app\data\`, restart — ARTEX applies its schema migrations automatically on start.

## Licenses & credits

- **ARTEX** — [AGPL-3.0](https://github.com/BaaRai/ARTEX/blob/main/LICENSE), by [BaaRai](https://github.com/BaaRai/ARTEX) (English translation and continuation of ARTEX by [Autumn-27](https://github.com/Autumn-27)). This bundle repackages the unmodified official v0.6.0 release binary.
- **PostgreSQL** — [PostgreSQL License](https://www.postgresql.org/about/licence/); binaries from [EDB](https://www.enterprisedb.com/download-postgresql-binaries).
- **Toolchain** — each tool under its own license (nmap NPSL, nuclei/httpx/katana/subfinder MIT, ffuf MIT, dalfox MIT, ripgrep MIT/UNLICENSE, Python PSF, sqlmap GPLv2, Node.js MIT).
- **Launcher/installer scripts** in this bundle — MIT.

## Legal disclaimer

ARTEX is an offensive-security tool. Use it only against systems you own or are explicitly authorized to test (your lab, your organization's assets, or in-scope bug bounty / vulnerability disclosure targets). All legal responsibility lies with the user.

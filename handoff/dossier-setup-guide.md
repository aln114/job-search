# Dossier local setup guide

Checked on 30 December 2026

[Dossier](https://github.com/AienTech/dossier) is a free, open-source app that runs your job search on your own computer. You fill in one profile. For each job, it writes a tailored resume and cover letter from that profile, then tracks the application from draft to offer. It is made for one person per install, on a laptop or desktop screen.

## Pick your route

On Windows, start with Route A unless you specifically want Docker. Both routes run the same app.

|  | Route A: desktop app | Route B: Docker |
| --- | --- | --- |
| Works on | Windows, Linux | Windows, macOS, Linux |
| You install | One file | Docker Desktop, then a few commands |
| Opens in | Its own window | Your browser, at `http://localhost:3000` |
| Password | None | One you choose |
| Data is kept in | One folder on your computer | Docker volumes on your computer |
| Runs in the background | No, only while the window is open | Yes, while Docker is running |

Follow one route, then continue at “First sign-in and AI setup”.

## Route A: desktop app (Windows, Linux)

### Windows

1. Open the [latest Dossier release](https://github.com/AienTech/dossier/releases/latest).
2. Under **Assets**, download the file whose name ends in `win-x64.exe`. It is about 213 MB. Only download it from this page.
3. Run the file. It installs for your Windows user only, needs no admin rights, and adds Dossier shortcuts to the desktop and Start menu.
4. If Windows says “Windows protected your PC”, choose **More info**, then **Run anyway**. The warning appears because the app isn’t signed yet.
5. When Dossier asks “Where should Dossier keep your data?”, choose **On this computer**.
6. Wait while Dossier starts and creates its database. Then continue at “First sign-in and AI setup”. There is no password on this route.

### Linux

On Ubuntu or Debian, download the `.deb` file from the same page and install it with `sudo apt install ./<file name>`. On other distributions, use the `.AppImage` file: make it runnable with `chmod +x <file name>`, then open it.

Your data is in `%LOCALAPPDATA%\Dossier` on Windows and `~/.config/Dossier` on Linux. **File → Open the data folder** opens it.

## Route B: Docker (Windows, macOS, Linux)

Docker runs apps in ready-made packages called containers. Dossier uses two: the app and its PostgreSQL database. You don’t need Git, Node.js or a copy of the source code.

### Step 1: Check your computer

- **Windows:** Windows 10 22H2, or Windows 11 23H2 or later, with 8 GB of memory and virtualization turned on in the BIOS.
- **macOS:** the current version or one of the two before it, with 4 GB of memory.
- **All systems:** about 2 GB of free memory and at least 3 GB of free disk space for Dossier itself.

### Step 2: Install Docker

**Windows**

1. Right-click the Start button, open **Terminal (Admin)** or **PowerShell (Admin)**, and run `wsl --install`. If it only prints help text, WSL is already installed.
2. Restart the computer.
3. Install [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Keep **Use WSL 2 instead of Hyper-V** selected if the installer asks.
4. Open Docker Desktop from the Start menu and accept the agreement. Leave it running.

**macOS:** install [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/). Pick the download for your chip, Apple silicon or Intel, then open Docker once and accept the agreement.

**Linux:** install [Docker Engine](https://docs.docker.com/engine/install/) with its Compose plugin.

Docker Desktop is free for personal use. Companies with 250 or more employees, or $10 million or more in yearly revenue, need a paid plan.

To check that Docker works, open a normal PowerShell window (Terminal on macOS and Linux) and run:

```bash
docker compose version
```

It should print a version number.

### Step 3: Create the Dossier folder and settings

This makes a `dossier` folder in your home folder, downloads Dossier’s Compose file (the list of containers to run), and creates a settings file named `.env` with two random secrets. Run it once only: running it again replaces the secrets, and the app can then no longer open its database.

**Windows (PowerShell)**

```powershell
mkdir $HOME\dossier
cd $HOME\dossier
curl.exe -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/main/compose.production.yml
function New-Secret { $b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); -join ($b | ForEach-Object { $_.ToString('x2') }) }
Set-Content .env -Encoding ascii -Value "POSTGRES_PASSWORD=$(New-Secret)", "DOSSIER_SECRET=$(New-Secret)"
```

**macOS and Linux (Terminal)**

```bash
mkdir ~/dossier && cd ~/dossier
curl -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/main/compose.production.yml
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
echo "DOSSIER_SECRET=$(openssl rand -base64 32)" >> .env
chmod 600 .env
```

### Step 4: Choose your password

```bash
docker run --rm -it ghcr.io/aientech/dossier hash-password
```

The first run downloads Dossier, about 1.7 GB, so it can take a while. Then type the password you want and press Enter, and type it again. Nothing shows on screen as you type; that is normal.

It prints one line that starts with `argon2id:`. This is a scrambled form of your password, called a hash. Copy the whole line.

### Step 5: Save the password and your time zone

Replace `PASTE_THE_LINE_HERE` with the line you copied, keeping the quotes. Replace `Asia/Kolkata` with [your own time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

**Windows (PowerShell)**

```powershell
Add-Content .env -Encoding ascii -Value 'DOSSIER_PASSWORD=PASTE_THE_LINE_HERE'
Add-Content .env -Encoding ascii -Value 'TZ=Asia/Kolkata'
```

**macOS and Linux (Terminal)**

```bash
echo 'DOSSIER_PASSWORD=PASTE_THE_LINE_HERE' >> .env
echo 'TZ=Asia/Kolkata' >> .env
```

The finished `.env` file has four lines: `POSTGRES_PASSWORD`, `DOSSIER_SECRET`, `DOSSIER_PASSWORD` and `TZ`. Never share this file. Each person who follows this guide creates their own.

### Step 6: Start Dossier

```bash
docker compose up -d
docker compose logs -f app
```

Wait until the log says `Ready`, then press Ctrl+C. That stops the log view; Dossier keeps running.

Open <http://localhost:3000> and sign in with the password you typed in Step 4, not the `argon2id:` line. Only your own computer can open this address.

## First sign-in and AI setup

A setup guide opens by itself the first time. Press **Let’s start**. It has five steps, and you can skip any of them and return later from **Settings → About**.

| Step | What to do | Needed? |
| --- | --- | --- |
| 1. AI | Choose the AI that writes your documents (see below) | Yes, to write resumes and letters |
| 2. Job search | Pick your country and tick job portals. FreeHire needs no key or account | Only to search for jobs inside Dossier |
| 3. Scoring | Keep **Your AI** | No change needed |
| 4. Gmail and Calendar | Skip it at first; it is the longest step | No |
| 5. Profile | Upload your resume (PDF, Word or Markdown) and press **Read my resume** | Yes; without an AI, fill it in by hand |

Dossier may also ask whether to send a daily usage ping. Either answer is fine, and nothing is sent unless you agree.

### Choose an AI

A ChatGPT Plus, Claude Pro or Google AI subscription does not cover this. Hosted AIs need an API key, which is paid for separately.

| Option | Cost | Good to know |
| --- | --- | --- |
| Ollama or LM Studio, on your computer | Free | Private, but takes minutes per document and wants a recent computer |
| OpenAI | Prepaid credit, from $5 | Fast; needs a phone number for the first key |
| Claude (Anthropic) | Prepaid credit | Fast; the key starts with `sk-ant-` |
| Gemini | Prepaid credit, from $5 | Set up billing before using the key, or Google may use what you send |
| Mistral | Prepaid credit | Turn off **Anonymous improvement data** in its privacy settings |

**Free option with Ollama**

1. Install [Ollama](https://ollama.com/download).
2. In PowerShell or Terminal, run `ollama pull qwen2.5:7b`. It downloads about 5 GB, and the model needs about 6 GB of memory. On a smaller computer, use `qwen2.5:3b` instead.
3. Leave Ollama running. In Dossier’s AI step, choose **Free and private**, then **Ollama**, then press **Find Ollama**.

**Hosted option:** pick the company in Dossier’s AI step. It links to the right pages, tells you what to click, and gives you a box for the key. Copy the key when it is created, because it is shown only once.

## Your first application

1. Open **Profile** and check what was read from your resume. Dossier only writes from these facts, so add anything missing.
2. Open **Base resume** and pick a theme.
3. Press **New application**, paste a job posting, and press **Read the posting**. Dossier shows how you match, including gaps.
4. Let it write the resume and cover letter, then ask for changes in the chat beside them.
5. Download the PDFs and send them yourself. Dossier does not apply for you.
6. In **Applications**, move the job along as things happen: Draft, Sent, Screening, Interview, Offer.

To search instead of pasting, switch on a portal in **Settings → Job search**, then open **Positions**. To record a job without any AI, choose **Just track it** in New application.

## Everyday use

**Back up (both routes):** open **Settings → Data and backups** and press **Export**. Keep the file somewhere other than this computer. **Import** on the same page restores it and replaces what is there.

**Desktop app:** open and close it like any app. To update, download the new version from the [release page](https://github.com/AienTech/dossier/releases/latest) and install it over the old one; your data stays.

**Docker:** open PowerShell or Terminal, go to the folder with `cd ~/dossier`, then:

| To | Run |
| --- | --- |
| Stop | `docker compose stop` |
| Start again | `docker compose start` |
| Apply a change to `.env` | `docker compose up -d` |
| Update (export a backup first) | `docker compose pull`, then `docker compose up -d` |
| See the log | `docker compose logs app` |
| Remove Dossier, keep the data | `docker compose down` |
| Remove Dossier and delete all its data | `docker compose down -v` |

After a computer restart, Dossier comes back once Docker Desktop is running, unless you had stopped it.

## Fix common problems

| What you see | What to do |
| --- | --- |
| `docker` is not recognized, or command not found | Close and reopen PowerShell or Terminal after installing Docker |
| Cannot connect to the Docker API or daemon | Open Docker Desktop and wait until it says it is running |
| `no configuration file provided` | You are in the wrong folder. Run `cd ~/dossier` first |
| `required variable DOSSIER_PASSWORD is missing` | Do Step 5 again, then run `docker compose up -d` |
| `DOSSIER_PASSWORD must be a hash of your password` | `.env` has the password itself. Put the `argon2id:` line there instead |
| Port 3000 is already in use | Add `DOSSIER_PORT=3001` to `.env`, run `docker compose up -d`, and open `http://localhost:3001` |
| Forgot the password | Run Step 4 again, replace the `DOSSIER_PASSWORD` line in `.env`, then run `docker compose up -d` |
| Too many attempts | Wait. The pause starts at 30 seconds and grows to 15 minutes |
| Dossier can’t find Ollama or LM Studio | Check that it is running. With Docker, the address is `http://host.docker.internal:11434` for Ollama and `http://host.docker.internal:1234` for LM Studio, not `localhost` |
| The AI times out | Use a smaller model, or raise **Timeout** in **Settings → AI provider** |

To edit `.env` on Windows, run `notepad .env` in the `dossier` folder. For anything else, see Dossier’s [Troubleshooting page](https://github.com/AienTech/dossier/wiki/Troubleshooting) or ask in its [Discord](https://discord.gg/4pfxADVSf9).

## Sources

These steps match Dossier 1.17.0, checked on 30 December 2026:

- **Route A:** installed and opened on a Windows PC. The security warning in step 4 comes from Dossier’s wiki and may not appear for everyone.
- **Route B:** the Docker setup ran on Linux, using a copy built from the source code. It has not been run on Windows or macOS.
- **Not tested:** writing documents with an AI, and creating PDFs.

The instructions come from these pages:

- [Dossier README](https://github.com/AienTech/dossier)
- Dossier wiki: [Desktop app](https://github.com/AienTech/dossier/wiki/Desktop-app), [Docker Compose](https://github.com/AienTech/dossier/wiki/Run-locally-with-Docker-Compose), [AI providers](https://github.com/AienTech/dossier/wiki/Choosing-an-AI-provider), [job portals](https://github.com/AienTech/dossier/wiki/Choosing-a-job-source), [backups](https://github.com/AienTech/dossier/wiki/Backups-and-restore)
- [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/) and [for Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
- [Microsoft: install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

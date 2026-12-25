# CLAUDE.md — HTB Writeups (7anF)

Guidance for Claude Code: how to solve a Hack The Box machine end-to-end and turn it
into a published writeup in this repo's house style. Read this fully before starting,
then read `Windows/Cicada.md` and `Windows/Scrambled.md` to absorb the writeup voice.

## Scope & authorization
- Only ever target a machine the operator (Ahmad / **7anF**) has spawned on **his own HTB
  account**, with the HTB VPN connected on this host. That is sanctioned, legal lab practice —
  the whole purpose of the platform.
- Confirm the **target IP** and that the **VPN is up** (`ip a show tun0`) before scanning.
  Never scan anything outside the HTB lab range you were given.
- Do **not** publish a writeup for a machine that is still **ACTIVE** on HTB — retired only.
  If you can't confirm it's retired, ask before pushing.

## Environment
- Kali Linux, HTB VPN on `tun0`. Expected tooling: `nmap`, `netexec`/`nxc`, `kerbrute`,
  `impacket-*` (getTGT, GetUserSPNs, ticketer, lookupsid, secretsdump, mssqlclient, smbclient),
  `evil-winrm`, `hashcat`, `feroxbuster`/`ffuf`, `bloodhound-python`, `nc`/`ncat`, `seclists`,
  netcat binaries under `/usr/share/windows-resources/binaries` and `/usr/share/binaries`,
  and a `ysoserial.net` build (prefer a Windows VM for gadgets — mono-built gadgets often fail
  on Windows targets).
- Keep per-machine work in `~/Machines/<OS>/<difficulty>/<Machine>/` (an `nmap/` dir, loot,
  and a `screenshots/` dir). The git repo is separate — only the finished writeup + images
  go into it.
- For interactive post-exploitation (reverse shells, evil-winrm sessions) use **tmux** so the
  session survives and you can read scrollback; capture key frames as screenshots.

## Methodology — work the box, don't guess
1. **Recon:** `nmap -sC -sV -oA nmap/<Machine> <ip>`. Note OS, domain, every service. On
   Windows, generate the hosts entry (`nxc smb <ip> --generate-hosts-file /etc/hosts`) and
   fix Kerberos clock skew (`ntpdate <dc>` / `rdate`) **before** any Kerberos step.
2. **Enumerate every service before exploiting.** Re-enumerate after **every** new credential —
   access is per-identity (a share or right invisible to one account opens for the next).
3. **Foothold:** chase disclosure first — web content, readable shares, AD `description`
   fields, default/guessable creds, config files with secrets.
4. **AD specifics:** if NTLM is disabled, go **Kerberos-only** (`getTGT` → `export KRB5CCNAME`
   → `-k` on every tool, hostnames not IPs). Kerberoast / AS-REP roast, run BloodHound for
   paths, check ACLs and token privileges (`SeBackupPrivilege`, `SeImpersonate`, etc.).
5. **Privesc:** `whoami /all` and `whoami /priv` first; enumerate; prefer the intended path.
6. **Capture EVERYTHING:** tee command output to a log, and save screenshots to `screenshots/`
   as `NN-step.png`, numbered in attack order (`01-nmap.png`, `02-...`, through the
   "solved" badge). These become the writeup images.
7. **Don't hardcode real flag values** in the writeup. Cracked passwords/hashes for a
   *retired* box are standard to include.

## Writeup style — the "Bolaji" narrative
Match `Windows/Cicada.md` and `Windows/Scrambled.md` exactly — read them first.
- **First-person past tense, warm and conversational**, like a human actually sat down and
  typed it. Open with "Welcome to another Hack the Box exercise…".
- **Structure:** H1 title → byline `**Ahmad Hanafiah (7anF) — <date>**` → the **solved-badge
  image right under the byline** (featured) → short intro → `## About the Machine` (two
  paragraphs: the whole chain summarized, ending on the lesson) → the narrative walkthrough
  with `##` section headers → `## Wrapping up` (recap + defensive takeaways) → a short
  "find me here" block with **GitHub** `github.com/7anF` and **LinkedIn**
  `linkedin.com/in/ahmad-hanafiah` → `*— 7anF*`.
- **Narrative:** every command gets a sentence of *why* before it and a reaction after. Flag
  moments get a beat. **Document the dead ends and failures** — they're part of the story
  (e.g. a tool flag that didn't work, Defender eating a payload, the wrong gadget).
- Keep **all commands and outputs verbatim** in fenced code blocks — exhaustive, nothing
  trimmed.
- **Avoid the AI-report look:** no `> **Why this matters:**` callout boxes, no big
  summary/credentials tables, no emoji-bullet "Key Takeaways" list. Flowing paragraphs; fold
  the "why" into sentences.
- **Embed every screenshot in order** with a descriptive alt caption, right under the step it
  illustrates.

## Repo layout & publishing
- Writeup: `Windows/<Machine>.md` or `Linux/<Machine>.md`.
- Images: `Windows/images/<machine-lowercase>/NN-name.png` (`Linux/images/<machine>/` for Linux).
- Image references in the markdown: `images/<machine-lowercase>/NN-name.png`.
- Update `README.md`: add a row to the correct OS table —
  `| <Machine> | <Difficulty> | <short technique summary> | [Read](./<OS>/<Machine>.md) |`
  (keep rows alphabetical).
- Verify **every image path resolves** before committing.
- Commit as the repo's existing author: `7anF <ahmadhanafiah.2005@users.noreply.github.com>`.
  Message: `Add <Machine> (<Difficulty>) writeup` plus a short body summarizing the chain.
- Push to `main`: `git -c push.negotiate=true push origin main`.

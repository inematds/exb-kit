# What you can build with AI

[![What you can build: solutions INEMA already runs, with a guide and an open kit](guia/assets/banner-en.jpg)](https://inematds.github.io/exb-kit/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 English · 🇪🇸 [Español](README.es.md)**

🎬 Video in production for INEMA’s channels.

## What it is

**You want to build something with AI that actually works, whether for yourself or to sell to a client.** This repository is a free knowledge base covering 10 solutions INEMA already uses in its day-to-day work (an assistant, customer support, content production, monitoring, research, routine checks, apps, continuous automation, safeguards, and consulting). Each solution comes with a guide and a kit to get started, its current limitations, and its 2027 goal. It’s for anyone who uses AI and wants to put a solution together, with no programming required. All you need is an AI tool that can read files, such as Claude Code or Codex.

## 📖 User guide

Full guide (landing page and nontechnical step-by-step instructions) **https://inematds.github.io/exb-kit/guia/en/**

**Three views.** The Roadmap is the [guide](https://inematds.github.io/exb-kit/guia/en/). The Kit is this repository, including [CATALOGO.md](CATALOGO.md) (in Portuguese) and the [consolidated knowledge base](VISAO-DO-SISTEMA-CONSOLIDADO.md) (in Portuguese). This project points you to the kits, and each kit in the catalog has its own Playbook.

## Getting started without coding

Open Claude Code or Codex in a folder of your own and paste the following.

```text
Read the repository at https://github.com/inematds/exb-kit (the README, CATALOGO.md, and VISAO-DO-SISTEMA-CONSOLIDADO.md). Then ask me up to 5 simple questions, one at a time, about what I want to build, who it’s for (myself, my company, or a client), what I already do with AI, and what computer I have. Based on my answers, tell me where I am on the AL1–AL6 ladder and which of the 10 solutions in the catalog I should set up first. Include links to its guide and kit. Also tell me what the kit does today, what it doesn’t do yet (what’s simulated or still pending), and what I need to get started. Don’t install or change anything on my computer until I say yes. If I say yes, read the README for the kit we chose and walk me through the setup one step at a time, starting with the first step.
```

## What it doesn’t promise

- **Real-world usage figures.** Measurement is ongoing. The three pilots (video, Zelador, and EngineBridge) start in January 2027.
- **Production readiness across all kits.** Controle AL6 and the ad agency are simulations. The live EngineBridge integration is pending. Explicavideos runs in INEMA’s environment.
- **Guaranteed outcomes for 2027.** The 2027 goals describe what the project aims to achieve.

## How much it costs

The guide and the kits are free: R$ 0 (checked on December 20, 2026). You need to already have a Claude or ChatGPT subscription. This kit doesn't charge for usage, but some solutions need a separate paid service, like HeyGen for avatar videos: check the price on the official site.

- **🧠 AI:** It reads the catalog, asks up to 5 questions, tells you which rung you're on and which solution to start with, and guides you through the first step. It uses your plan's limit.
- **⚙️ Software, no AI:** This kit has no program to install: it's text and a page. Reading the guide and the catalog in your browser doesn't use any AI.
- **🔌 External service:** This kit doesn't call any API. The solution you choose may need a third-party service, like HeyGen, paid separately. Its guide tells you.

## What’s in the kit

This kit helps you choose which AI solution to build first, for yourself or a client, by showing what each one does today and what still needs work. Here’s what you get:

**The main pieces**

- **[Catalog of the 10 solutions (in Portuguese)](CATALOGO.md)**: shows what each solution does today and who it’s for, with links to its guide and kit.
- **[Limits and goals for each solution (in Portuguese)](CATALOGO.md)**: distinguishes features that are still simulated or unfinished from goals planned for 2027.
- **[Autonomy ladder, from AL1 to AL6 (in Portuguese)](CATALOGO.md)**: explains all six rungs, from getting started with AI to building systems that test changes and keep what works, with a link to find your rung.
- **[Guidance for your AI (in Portuguese)](CATALOGO.md)**: suggests which solution your AI should start with and asks it to explain the limits and wait for your approval before installing it.

**What’s included**

- **[License status (in Portuguese)](CATALOGO.md)**: shows which kits still had no license granting permission to use them as of December 20, 2026, so you can check before selling a solution.
- **[Template for presenting a solution (in Portuguese)](VISAO-DO-SISTEMA-CONSOLIDADO.md)**: lists eight sections for describing a system, from the problem it solves to how you’ll measure results, and explains what to include in the business plan.
- **[Ideas for services you can offer (in Portuguese)](VISAO-DO-SISTEMA-CONSOLIDADO.md)**: lists 10 AI services and walks through the stages of working with a client, from the initial assessment to follow-up.
- **[Ten metrics to track (in Portuguese)](VISAO-DO-SISTEMA-CONSOLIDADO.md)**: shows what to track in a system, including hours saved, cost per task, and recurring errors.
- **[How INEMA works (in Portuguese)](VISAO-DO-SISTEMA-CONSOLIDADO.md)**: brings together INEMA’s 12 work areas, three pilot projects, and 2027 plan, and flags figures that still need to be verified.

---

## Technical setup

The repository contains Markdown files and the guide is static HTML, so there’s nothing to install.

### Prerequisites

- An AI tool that can read files (Claude Code or Codex) to follow the prompt above, or just a browser to read the guide and catalog.
- To set up a solution, check the prerequisites in the chosen kit’s README. Most kits require Python 3, and some require Linux.

### Download

```bash
git clone https://github.com/inematds/exb-kit.git
cd exb-kit
```

### Files

| File | What it contains |
|---|---|
| `CATALOGO.md` | The 10 solutions → guide, kit, current capabilities, limitations, intended users, and 2027 goal |
| `VISAO-DO-SISTEMA-CONSOLIDADO.md` | The working reference covering the AL1–AL6 ladder, the 12 areas, metrics, pilots, and the status of each figure (🟢/🟡/🔴) |
| `guia/index.html`, `guia/en/`, `guia/es/` | The guide in PT, EN, and ES (one HTML page per language, no build step) |
| `guia/assets/` | Banners, photos, and images for the guide |
| `capa/capa.png` | The cover for the portal’s catalog |

### View the guide on your computer

```bash
python3 -m http.server 8000
# open http://localhost:8000/guia/en/
```

### Check the catalog links

```bash
grep -oE 'https://inematds\.github\.io/[a-z0-9-]+/guia/' CATALOGO.md | sort -u | while read u; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$u")" "$u"; done
```

On December 20, 2026, all links returned HTTP 200.

## The process, from start to finish

Who does what — 🧠 session with Nei · ⚙️ script/timer · 🤖 `claude -p` or subagent.

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Merge the INEMA.PRO reports into the consolidated knowledge base and remove unaudited figures | Edit `VISAO-DO-SISTEMA-CONSOLIDADO.md` | 🧠 |
| 2 | Verify that each kit’s guide is live and check its README and actual limitations | Run the block under “Check the catalog links” and read the READMEs | 🤖 |
| 3 | Update the catalog | Edit `CATALOGO.md` | 🤖 |
| 4 | Write the guide using the INEMA v2 standard | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-kit` → write the guide body → `--monta` | 🤖 |
| 5 | Generate banners, the cover, and photos (Codex image_gen) | `gerar-banner.sh` (6×) + `gerar-capa.cjs --gerador auto` | 🤖 |
| 6 | Translate into EN and ES | `novo-guia.py exb-kit --idiomas` (uses `inema-traduz`) | 🤖 |
| 7 | Run checks before review | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-kit` | ⚙️ |
| 8 | Get an independent review | Assign a fresh reviewer using the `revisor-independente.md` runbook | 🤖 |
| 9 | Publish (commit and push, with Pages deployed through Actions) and add to the portal | `git push` + the `atualiza-portal` skill | 🧠 |
| 10 | Measure the January 2027 pilots and update the catalog and knowledge base | Record results for each pilot in the consolidated knowledge base | 🧠 + 🤖 |

## Sources

- INEMA.PRO reports “2026 Achievements / 2027 Goals” and “System Vision Assessment” (December 2026).
- The README and guide for each kit in the catalog, read on December 20, 2026.

Free at [inema.club](https://inema.club), directly online.
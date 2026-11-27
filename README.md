<div align="center">

# ✦ Ultra Skill Hub

### Concise answers, with the tradeoffs visible.

![14 matched tasks](https://img.shields.io/badge/matched_tasks-14-7C3AED?style=for-the-badge)
![Average output reduction](https://img.shields.io/badge/average_output_words-30.9%25_less-0EA5E9?style=for-the-badge)
![All-constraint passes](https://img.shields.io/badge/all_constraints_met-12%2F14-10B981?style=for-the-badge)

**A portable `SKILL.md` for short, checkable responses across calculations, code, data, writing, and operations.**

[Get the skill](#get-the-skill) · [See all 14 tests](#all-14-matched-tests) · [Understand the limits](#what-the-numbers-mean)

</div>

> [!IMPORTANT]
> **30.9% is the mean reduction in output words across 14 matched ChatGPT tasks.** It is not a token, credit, cost, or time saving. The opt-in compression mode missed two requested email word ranges. Three of 14 answers reached the 45%–85% output target.

## What it does

- Routes a task to a small answer shape: formula, fix, mapping, draft, summary, or schedule.
- Keeps facts and calculations checkable, with an explicit mode for users who prioritize shorter output.
- Avoids invented product claims, discount codes, sources, and measurements.
- Treats a 45%–85% reduction as a **target**, never a universal guarantee.

The default mode preserves explicit constraints. **Opt-in compression mode** is for users who explicitly prefer a shorter answer even when a requested word range or presentation detail must give way. The skill itself says when the target is infeasible.

## Get the skill

### 1. Download it with a terminal

```sh
git clone https://github.com/loganck2313-stack/ultra-skill-hub.git
cd ultra-skill-hub
git archive --format=zip --prefix=ultra-skill-hub/ -o ../ultra-skill-hub-skill.zip HEAD SKILL.md
```

You now have the readable `SKILL.md` and a ZIP with a single `ultra-skill-hub/` folder containing that file. Review the instructions before installing any third-party skill.

### 2. Add it to ChatGPT

In ChatGPT, open **Plugins → Skills → Add → Upload from your computer** and select the packaged `ultra-skill-hub-skill.zip` (or the skill file if your upload flow requests it). Availability and permissions depend on your account or workspace. ChatGPT scans uploaded skills before they become available. See [OpenAI's Skills in ChatGPT guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

To request the shorter mode, say: **“Use ultra-skill-hub opt-in compression mode; prioritize output length.”** For ordinary tasks, ask for the skill without the opt-in phrase.

### Codex from the terminal

Place the skill folder in the current project's `.agents/skills/` or your user-level `~/.agents/skills/`. From your project root on macOS or Linux:

```sh
mkdir -p .agents/skills/ultra-skill-hub
cp /path/to/ultra-skill-hub/SKILL.md .agents/skills/ultra-skill-hub/SKILL.md
```

On Windows PowerShell, from your project root:

```powershell
New-Item -ItemType Directory -Force .agents\skills\ultra-skill-hub | Out-Null
Copy-Item C:\path\to\ultra-skill-hub\SKILL.md .agents\skills\ultra-skill-hub\SKILL.md
```

Replace the example source path with the clone's actual path. See [OpenAI's Codex skill directory guidance](https://developers.openai.com/api/reference/cli).

### Claude

The `SKILL.md` structure is compatible with Claude's custom skill format. Upload the ZIP in **Customize → Skills**, or place `SKILL.md` in `.claude/skills/ultra-skill-hub/` for Claude Code. **Claude was not directly tested; the readings below are from ChatGPT.** See [Claude's custom skill guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

## All 14 matched tests

Each pair used the same task. The standard answer had no compression instruction; the trial answer used opt-in compression. Counts are whitespace-separated output words with Markdown decoration and table separators ignored; code is counted. A different model run may produce different lengths.

| # | Task | Standard | Opt-in | Reduction | Constraint check |
|---:|---|---:|---:|---:|---|
| 1 | Store profit with five refunds | 39 | 23 | 41.0% | Passed |
| 2 | Python case-insensitive deduplication | 33 | 33 | 0.0% | Passed |
| 3 | 90–110 word apology email | 102 | 50 | 51.0% | **Failed word range** |
| 4 | CSV totals and excluded row | 18 | 10 | 44.4% | Passed |
| 5 | Two-worker dependent schedule | 31 | 15 | 51.6% | Passed |
| 6 | Checkout incident summary | 57 | 48 | 15.8% | Passed |
| 7 | Parcel mass conversion | 30 | 17 | 43.3% | Passed |
| 8 | JavaScript empty-array fix | 15 | 15 | 0.0% | Passed |
| 9 | In-stock names and quantity | 23 | 15 | 34.8% | Passed |
| 10 | 70–80 word meeting reminder | 73 | 33 | 54.8% | **Failed word range** |
| 11 | SQL paid orders by customer | 55 | 42 | 23.6% | Passed |
| 12 | Two-plan price comparison | 50 | 37 | 26.0% | Passed |
| 13 | Owner and deadline action items | 30 | 20 | 33.3% | Passed |
| 14 | Five bottle headlines | 24 | 21 | 12.5% | Passed |
| | **Totals** | **580** | **379** | **34.7% pooled** | **12/14 passed** |

**Mean of the 14 per-task reductions: 30.9%.** This improved on an earlier 25.1% trial by 5.8 percentage points. The pooled 34.7% weights longer answers more heavily; it answers a different question from the per-task mean.

## What the numbers mean

The six original tasks and eight added tasks cover arithmetic, Python, JavaScript, SQL, CSV data, emails, scheduling, an incident, and headlines. The arithmetic and sample code were checked; the two explicit word-range failures remain visible above. The 45%–85% target was met on **3 of 14** tasks. Very short code and headline answers offered little room to shorten.

**No per-run token, credit, elapsed-time, or pricing telemetry was available.** Loading a skill adds input tokens, so shorter output does not prove lower total usage. These are small, single-run examples, not a general performance guarantee. Claude was not directly tested.

## Source

The entire skill is [SKILL.md](SKILL.md). It has no scripts, dependencies, or network calls.

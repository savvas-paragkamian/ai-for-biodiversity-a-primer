# Agentic AI for Biodiversity: A KYBELE Tutorial

A short companion to the book in `../book/` and the workshop in
`../workshop/`, rewritten on 20 December 2026 for people who use or build
KYBELE: 17 pages, about 3,700 words of prose, 15 listings, three figures and
two appendices. The draft of 11 November 2026 (22 pages, three parts on
coding, the literature and the tools around a harness) is in the
repository's history at commit `0a06f7c`.

| Part | Sections | Drawn from |
|---|---|---|
| I. KYBELE: the architecture | what KYBELE is; from a question to an answer; ask it yourself; what the evaluation found | Chapter 12 of the book; the project's D10.2, D10.3 (draft v4), M10.4 and M10.5 in `../../literature/kybele/`; one live query |
| II. An AI literature review | two layers; interests as queries and a fetch; resolve every reference; an assistant under rules | Chapter 11; `../workshop/literature/` |
| III. Agentic coding | model, agent, harness, context; Pi, an open-source harness; a first session; review and Git | Chapters 1, 7 and 10; `../workshop/session/`; Pi's documentation |
| IV. Reaching data | the Model Context Protocol; iChatBio | Chapters 4 and 5; the iChatBio abstract; Pi's documentation; the earlier draft |
| Appendix A | People worth following (eight) | Chapter 17, plus Patrick Ruch from D10.2 |
| Appendix B | Further reading | Appendix C of the book; the KYBELE repositories; Pi |

KYBELE is the author's project. Part I says so and cites the project's own
reports; D10.3 and both milestone reports are drafts.

## Build

Like the book: `pdflatex` and `biber`, no Makefile.

```bash
cd tutorial && latexmk -pdf main.tex     # clean with latexmk -C
```

`preamble.tex` loads the same packages as `../book/preamble.tex` and nothing
else. The bibliography is `../book/references.bib` (25 keys cited). All three
figures are the book's PNGs from `../book/figures/png/`:
`ch12-kybele-flow`, `ch11-two-layers` and `ch01-agent-loop`. Chapter numbers
are macros at the end of `preamble.tex`, checked against the built book on
20 December 2026.

`figures/tut-tools` and five files in `examples/` belonged to the earlier
draft and are no longer printed (iChatBio's agent kit and subagents were
not brought back): `opencode.json`, `opencode-mcp.json`,
`mcp.json`, `reviewer.md` and `checklist_agent.py`. They were left in place;
the author may remove them, with `build.out`.

## Examples printed in the text

| File | What it is | Tested on 20 December 2026 |
|---|---|---|
| `examples/pi-models.json` | Pi's `models.json` for a local Ollama model | used for every Pi run below, from a temporary agent folder set with `PI_CODING_AGENT_DIR`; `pi --list-models qwen` listed the model |
| `examples/fetch_week.R` | one source, one topic, one week from Europe PMC | ran; one item, as on 11 November (the week is fixed in the script) |
| `examples/check_doi.R` | Crossref check with a self-test that plants two errors | ran; `SELF-TEST PASSED` |

## What was and was not tested

All runs were made on 20 December 2026 by an AI agent (Claude, working in Pi)
on the author's behalf, each once, on a MacBook Pro (Apple M1 Max, 32 GB)
with Pi 1.10.0, Ollama 0.40.16, R 4.5.1 and Git 2.54.

- **KYBELE query.** `POST https://qa.dev.sibils.org/api/qa` with the question
  on the body length of *Folsomia candida*, once extractive and once
  generative, both at fast depth (14 s and 16 s). The listing gives the first
  two of three answers per collection; scores are rounded to two decimals.
  The 1.0 mm answer was traced to its passage in PMC10439338, which describes
  a juvenile ten days old and a sub-adult of 1.7 mm. The public site
  `https://kybele-ai.eu` answered; its pages were not driven in a browser.
- **Pi, read-only.** `pi -p --no-extensions --model ollama/qwen3.8:27b
  --tools read "..." < /dev/null` in a scratch copy of `../workshop/session/`
  (55 s). It reported 23 rows, correctly, and "two exact duplicate rows",
  wrongly: the reference report has one exact duplicate and one reused
  identifier.
- **Pi, the check script.** The same command with `--tools read,write,bash`
  and the prompt printed in the text, after `git init`, a commit, a branch
  and `chmod -R a-w data/raw` (10 min 20 s). `git status --short` showed only
  `scripts/01_check.R`. Run again by hand, the script's counts equalled the
  reference report for every item the prompt asked for. One run, one model
  (`qwen3.8:27b`, 27.8B, nvfp4, default sampling).
- **MCP in Pi.** `pi mcp add interpro --url https://www.ebi.ac.uk/interpro/mcp`
  and `pi mcp list` (connected, 13 tools), in the temporary agent folder, so
  the path in the listing is the default one and not the one printed. A
  first question with `--tools read`, in the survey folder, was declined:
  Pi exposes MCP tools through its `codemode` tool, which that list left
  out, and the folder's `AGENTS.md` forbids the network (4 min 20 s). With
  `--tools codemode` in an empty folder the model called `searchInterPro`
  and answered IPR000001 (51 s).
- **iChatBio.** `https://ichatbio.org` returned a page titled iChatBio; its
  interface was not used. The GBIF count ran (8,911). The iDigBio call of
  11 November returned a notice that the legacy API has been retired; the
  listing prints that notice. The three requests are proposals, not runs.
  The eScience paper is cited for its existence only.
- **Not run:** Pi's installation command (Pi was already installed; the line
  is from its README); the second step of the session, with the planted
  instruction; the skill of Part II in Pi; a deep search; the chat assistant
  and the Darwin Core export; anything on Windows. The figures from the
  evaluation are the reports', not rerun here.

Pi's behaviour is described from the documentation installed with version
1.10.0 (`README.md`, `docs/models.md`, `docs/configuration.md`,
`docs/security.md`, `docs/usage.md`, `docs/skills.md`, `docs/mcp.md`) and from
`pi --help`, read on 20 December 2026. The repository
`earendil-works/pi` was checked through GitHub's API the same day: MIT, not
archived. The six KYBELE repositories named in M10.5 and the Zenodo record
were checked the same way; all are public. None of these is a bibliography
entry.

## Checks

The book's rules apply (`../AGENTS.md`): every citation is an entry of
`../book/references.bib`, British spelling, sentences under 35 words. The
check scripts read `book/chapters/`; they were run on this text through a
wrapper that points them at `main.tex`, with the four KYBELE reports added
as sources. Result on 20 December 2026: zero build errors, no `biber`
warnings, no undefined references, no banned words, and one 8-word match
with the literature folder, Eren's rule, in quotation marks.

No second agent checked the claims this time. The agent that wrote the text
checked each figure against the reports and each listing against what was
run; listings are printed whole or from the files on disk.

## Licence

CC BY 4.0, like the book. Written with AI agents from the book's text; the
title page says "Draft" until the author has checked it.

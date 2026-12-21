# Workshop slides: *AI in Practice, or: How I Learned to Stop Worrying and Love the Agent*

The workshop's title (chosen 6 November 2026) is on every title page, with
the subtitle *A toolbox and worked examples for biodiversity researchers*.

Four Beamer decks of about thirty slides each, and a shorter setup deck
(deck 0) taught before the hands-on sessions. They are for the HCMR workshop
and for teaching the same material to the KYBELE team. The decks stand on
their own (author's instruction, 20 December 2026): no slide names another
publication of the author's as its source, and every statement carries its
citation, listed at the end of the deck. The citations are entries of the
shared bibliography file, `../book/references.bib`, and the diagrams are read
from `../book/figures/png/`. Deck 0's installation commands and harness
controls come from the tools' own documentation and `--help`, read on the
date each slide states.

| Deck | Folder | Covers |
|---|---|---|
| 0 | `00-setup/` | Setting up before the hands-on sessions: installing Git, Ollama, OpenCode, Claude Code and Codex; Git in ten commands; the controls of a harness (model, effort, context and usage, permissions, one-shot runs, rules and memory files). Same text, for copying, in `../workshop/SETUP.md` |
| 1 | `01-landscape-and-data/` | The landscape (models, chatbots and agents; why now; powers and limitations; applications in biology and ecology) and the data (AI-ready data; organising and protecting your own) |
| 2 | `02-agents-and-local-first/` | Working with agents (the agentic workflow, the software stack, reproducibility, an agent session, a weekly review) and local-first (the case and its costs, hardware, testing a model on your own task) |
| 3 | `03-workshop-walkthrough/` | The three hands-on exercises in action, with the companion in `../workshop/` |
| 4 | `04-risk-and-keeping-up/` | Security, biorisk and governance; changes across the scientific workflow; how to keep up; the wider frame; checklists and further material |
| 5 | `05-kybele/` | *AI for Biodiversity Literature: The KYBELE Case Study*, a talk of its own (20 December 2026): terms and a short history, the three essentials behind "why now", AI in biology, then KYBELE's structure, screenshots of the service, the evaluation's charts and the gap it bridges (interaction, retrieval, training). It uses the project's reports, logos and charts; see `05-kybele/README.md` |

`AGENDA.md` is the one-day programme, in deck order 1, 2, 0, 3, 4, with a
paragraph describing the course.

The structure follows Stanford's CME 295 lectures (in `../../literature/standford-class/`):
goals, an outline repeated at each section, one idea per slide, a running
example, and takeaways at the end. Thirty important sources (papers,
reports and two web pages) appear as a screenshot of their first page beside
what the slide takes from them, with the source line underneath.

## Build

Each deck builds on its own, with `pdflatex` and `biber`:

```bash
cd presentations/01-landscape-and-data && latexmk -pdf main.tex
```

`common/preamble.tex` holds the shared style and macros (`\fig`,
`\paperslide`, `\screenshot`, `\source`, `\kp`, `\code`, `\term`). The figures
are read from `../book/figures/pdf/` and the paper screenshots from
`common/screenshots/`, where each is named by its bibliography key.

## Screenshots

`common/screenshots/<key>.png` is page 1 of the paper's PDF in
`../../literature/`, rendered with `pdftoppm -r 110 -f 1 -l 1 -png`. The four
added on 6 November 2026 (`pombase2026curation`, `apertus2026report`,
`jiralerspong2026slopcliff`, `anthropic2026aiforscience`) were made the same
way, as were the four added on 9 November 2026 for deck 1's frames on how the
founders of the field worked (`thompson1905aberdeen`, `fisher1926arrangement`,
`tukey1962future`, `michener2012ecoinformatics`); the Fisher and Michener
files open with two sheets added by the repository or publisher, so their
screenshots are page 3 of the PDF, the paper's own first page, and the Fisher
scan is cropped to the text block to leave out a black strip from scanning
(`-x 245 -y 0 -W 660 -H 1060`). Five more were added on 14 November 2026, each page 1 of its PDF:
`gardiner2026foundation`, `abbad2026herbarium` and `sun2026naturalists` (deck 1),
`kakabra2026taxonova` (deck 2) and `millard2026credits` (deck 4). Two were
added on 20 December 2026 for deck 5: `wu2026autodna` and
`evans2026alquraishi`, a magazine page that carries a portrait photograph. The Sun page is
the title page of an unpublished manuscript and its frame says so; the Taxonova
page carries the publisher's "uncorrected proof" stamp; the Gardiner article is
not open access. `common/preamble.tex` drops the `note` field from cite commands, so a
`\fullcite` source line does not print how a web page was saved. They are shown for
teaching, with the full reference under each; check the publisher's terms
before distributing the slides outside the workshop.

## Licence

CC BY 4.0. Written with AI agents; the author checks every slide.

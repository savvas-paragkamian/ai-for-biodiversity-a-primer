# Agentic AI for Biodiversity: A KYBELE Tutorial

One of three documents written together in December 2026, with the
presentation *AI for Biodiversity Literature: The KYBELE Case Study*
(`../presentations/05-kybele`) and the essay *AI in Biodiversity: A Recap of
2026* (`essay.tex`, below). The tutorial opens by describing all three and
who should read which. It is 26 pages: about 6,400 words of prose, 15
listings, six figures and two appendices. The draft of 11 November 2026 is
in the repository's history at commit `0a06f7c`.

| Part | Sections | Drawn from |
|---|---|---|
| Title block; Description; Three documents, one subject; The KYBELE team; Purpose | the same nine-author byline as the essay, with the line "This work is based on the deliverables and discussions of the KYBELE team" (author's request, 21 December 2026); the author's own description of the training, set as supplied on 21 December 2026 (do not edit it); what the presentation, the essay and the tutorial each are; a table of who starts where; the twelve people of the project by ELIXIR Node and institution, as on the presentation's team slide | the three documents; the author lists of the project's reports, the catalogue's metadata and the proposal (Luc Mottin is named only in the proposal) |
| I. KYBELE without code | finding your way around; asking a question; reading the evidence; the chat assistant; five rules and a way of working; words you will meet (a glossary of 29 terms) | the service's Training lessons in the KYBELE-UI repository (`training/*.md`, updated 19 December 2026); M10.4, including its two screenshots |
| II. KYBELE: the architecture | what KYBELE is; before the platform (the list of taxa, names, the vocabulary, annotation, three cycles of curation, and the catalogue); the layer underneath (SIBiLS and Biodiversity PMC, and why agents build on it); from a question to an answer; ask it yourself; what the evaluation found | the project's M10.1, M10.2, D10.2, D10.3 (draft v4), M10.4 and M10.5 and the catalogue's RO-Crate in `../../literature/kybele/`; the Biodiversity PMC abstract; one live query |
| III. An AI literature review | two layers; interests as queries and a fetch; resolve every reference; an assistant under rules | `../workshop/literature/` |
| IV. Agentic coding | model, agent, harness, context; Pi, an open-source harness; a first session; review and Git | `../workshop/session/`; Pi's documentation |
| V. Reaching data | the Model Context Protocol; iChatBio | the iChatBio abstract; Pi's documentation; the earlier draft |
| Appendix A | People worth following (six: Lars Juhl Jensen was added and Patrick Ruch, Donat Agosti and Sophia Ananiadou were removed, at the author's request on 21 December 2026) | each entry names that person's work; Jensen's is his Seshat repository, checked through GitHub's API, since the bibliography has no work of his own |
| Appendix B | Further reading | the KYBELE repositories; Pi; courses |

Part I is for readers who do not write code. It was written from the
service's own guidelines and not by driving the pages in a browser; the
example it reads is the query of Part II. The three documents make the same
point about foundations: KYBELE stands on a curated, annotated literature
index, and an assistant or agent is only as good as what that layer returns.

KYBELE is the author's project. The tutorial lists the author in "The KYBELE
team" and says of the evaluation figures that they are the builders' own. By
the author's instruction of 21 December 2026 the sentence in Purpose that
declared this, and that two of the cited reports are drafts, was removed;
the bibliography still marks each report as a draft.

## Build

`pdflatex` and `biber`, no Makefile.

```bash
cd tutorial && latexmk -pdf main.tex     # clean with latexmk -C
```

The tutorial stands on its own (author's instruction, 20 December 2026): its
text names no other publication of the author's as a source. It still reads
two shared files: the bibliography `../book/references.bib` (28 keys cited)
and three diagrams from `../book/figures/png/` (`ch12-kybele-flow`,
`ch11-two-layers` and `ch01-agent-loop`). The two screenshots of Part I and
the essay's logos are read from `../presentations/05-kybele/figures/`.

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

The project's rules apply (`../AGENTS.md`): every citation is an entry of
`../book/references.bib`, British spelling, sentences under 35 words. The
check scripts read `book/chapters/`; they were run on this text through a
wrapper that points them at `main.tex`, with the four KYBELE reports added
as sources. Result on 20 December 2026: zero build errors, no `biber`
warnings, no undefined references, no banned words, and one 8-word match
with the literature folder, Eren's rule, in quotation marks.

No second agent checked the claims this time. The agent that wrote the text
checked each figure against the reports and each listing against what was
run; listings are printed whole or from the files on disk.

## The essay (`essay.tex`)

*AI in Biodiversity Literature* (until 28 December 2026 *AI in Biodiversity:
A Recap of 2026*), written on 20 December 2026 from the
note of that date in `../NOTES.md`, as the companion text to deck 5
(`../presentations/05-kybele`). Six pages, in the third person. Until
28 December 2026 it had about 1,995 words before the reference list (the
limit asked for was 2,000) and 15 references; the revision of that date,
described below, takes it past both, and the author accepted that the same
day. Its prose was revised on 21 December 2026 against `../WRITING_STYLE.md`:
short sentences were joined into connected paragraphs (mean sentence length
from about 16 to about 21 words, none over 35 outside the quotations). It
stands on its own, like the tutorial. It borrows the layout of the project's deliverables in a simpler
form: the six logos (read from `../presentations/05-kybele/figures/`), the
service line and a title row. It also had an executive summary until
28 December 2026, when the author had it removed. By the author's
instruction of 21 December 2026 the "Document info" block was removed: the
author table, and the lines saying that it is an essay and not a contractual
deliverable, a draft written with AI agents, and that the author is a member
of KYBELE. The title row still reads "Essay". Later the same day the author
supplied a list of nine authors with their institutions, and asked for it in
compact form with the line "This work is based on the deliverables and
discussions of the KYBELE team"; it is under the title, without roles or
ORCIDs.

Sections: a hundred years of the noosphere; the same work done differently
(Tukey and Michener, then three examples: AlphaFold, an AI laboratory and
iChatBio's structure); the triad of data, algorithms and hardware; KYBELE,
with the literature services it stands on as the baseline that agents build
on; the triad of data, algorithms and hardware; KYBELE;
keeping up, and concerns; jagged intelligence and intelligence as a
commodity (Mitchell, and AlQuraishi in the Quanta interview), added at the
author's request on 21 December 2026 as the essay's closing ideas; craft and
meaning, which ended on the two passages from Kempes and Krakauer that the
note asks for (the first was removed on 28 December 2026; see below).

Build: `latexmk -pdf essay.tex`. Checks on 20 December 2026: zero build
errors, no `biber` warnings, no banned words. The two passages from Kempes
and Krakauer and the line from Vernadsky were compared with the PDFs'
text and match word for word; the check script reports the two passages as
unquoted because they are set as block quotations, not in quotation marks.
The centenary rests on two sources in `../../literature/`: the introduction
to the Vernadsky translation (the 1926 monograph and its French edition of
1929) and Vidal (the Sorbonne lectures, Teilhard's use of the word in 1925,
Le Roy's lecture of 1926). The Vernadsky entry is dated 1938, the year of
the text; the 1926 monograph itself is not in the folder and is not cited.

### Revision of 28 December 2026

Made at the author's request, from a reader's review of the PDF and the
author's own notes.

- **Title.** *AI in Biodiversity Literature*. The tutorial's three mentions
  and deck 5's one were changed with it.
- **Reference notes.** The `note` fields of `../book/references.bib` record
  how an entry was verified, and were printing here. `essay.tex` now holds a
  `\DeclareSourcemap` that drops every note unless its key is listed, and
  replaces five with the part a reader needs (for D10.3, "Version 4 of the
  draft, 1 October 2026, before review"). A newly cited entry's note stays
  out of print until it is added there. The same map sets the two arXiv
  preprints as `@misc`, so that no bare "In:" is printed. The notes are
  unchanged in the shared file; the book, the tutorial and the decks still
  print them.
- **URLs.** The Quanta and Nautilus entries carry the addresses of the live
  pages, opened on 28 December 2026, with title and date matching.
- **Opening.** After the Vernadsky paragraphs, a paragraph on the
  Biodiversity Heritage Library's first year without the Smithsonian
  Institution (`kearney2026bhl`, the library's own blog post, saved in
  `../../literature/`). The library's page "The Future of BHL", read the
  same day, says a fiscal sponsor (CLIR) was in place from August 2025, so
  the text does not say the library had no administrative home on 1 January.
- **The EMBL AI Librarian** (`sigillo2026embllibrarian`) is in the KYBELE
  section, beside the literature services. The sentence rests on the
  abstract of version 2, which is in `../../literature/` since 22 December.
- **Patterns removed:** sentences that closed a paragraph on a maxim, the
  months-years-decades-career ladder, "did not X; it Y" contrasts, counted
  lists ("three examples", "three lessons", "two ideas") and signposts. The
  executive summary now gives the finding instead of listing the sections.
- **Content.** AlphaFold is presented as the earlier case, from 2020, and as
  a machine-learning system, not as a language model of 2026. "Close to a
  century" (a photo caption in the Quanta piece) became "for generations"
  (its body text says "multigenerational"). "338 taxa" was dropped, because
  no report says how it relates to the 330 species of the trait pipeline.
  Three figures were corrected against the sources: the citation audit
  *estimated* about 147,000 references; the service gave a body size for 14
  to 22 of 30 species, depending on the reader, where the text had 14; and
  Le Roy's lecture of 1926 was published in 1928.
- **Ending.** A closing paragraph after the two passages from Kempes and
  Krakauer, in the team's voice and built only from M10.2 and the library's
  post. It is a draft for the first author to replace with his own.
- **Use of AI.** Two lines before the references. The author had the earlier
  "Document info" block removed on 21 December; this is shorter and was
  asked for with the review, and the co-authors have not seen it.

- **First Kempes and Krakauer passage removed**, later the same day, at the
  author's request. One sentence in the lead-in now paraphrases it (in each
  of the three cases people came to care less about the usefulness of the
  activity than about its craft and its meaning), so that "craft" in the
  section title and in the closing paragraph still has something to refer
  to. The passage that ends their essay stays.

- **Register**, later still, at the author's request: plainer language,
  fewer phrasal verbs, more nouns, fewer metaphors. The body was rewritten
  ("examines" for "looks back at", "depends on existing literature
  services" for "stands on a layer", "measured this dependence" for "put a
  number on"). Language model, agent, taxonomic treatment, trophic guild,
  false absence and digital commons are explained at first use. The two
  Vernadsky paragraphs changed in two phrases only. The phrasal verbs left
  are inside quotations and in the heading "Keeping up".
- **New ending**, asked for with the register. Two sources, both read in
  full: Bollacker's "Avoiding a Digital Dark Age" (2010) and Open Future's
  policy brief *More Than Code* (December 2026). The essay now ends on
  three paragraphs: the judgement of KYBELE's taxonomists; the conditions
  of preservation (medium, readability, and the support of the people who
  maintain a commons); and Vernadsky's "I look forward with great
  optimism", which is a text of 1945 quoted through Vidal, not read
  directly.

- **Executive summary removed**, last, at the author's request. The essay
  now opens with the Vernadsky section, directly under the title block.

Result: seven pages, 2,694 words by `texcount -sum` (1,937 before the
revision, by the same count), 19 references. Checks on 28 December 2026: zero build errors, no
`biber` warnings, no banned words, no sentence over 35 words outside the
quotations; the 8-word matches are the block quotation, two quotations in
quotation marks and the names of the three cases (chess and Go, the
marathon and the mechanical watch). The line from Vernadsky quoted through
Vidal matches Vidal's text. Every figure and quotation was compared with
its source again; Tukey's, an image scan, was read on page 64.

## Licence

CC BY 4.0. Written with AI agents; the
title page says "Draft" until the author has checked it.

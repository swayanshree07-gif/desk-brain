# Desk Brain

[![tests](https://github.com/swayanshree07-gif/desk-brain/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/swayanshree07-gif/desk-brain/actions/workflows/tests.yml)

Desk Brain is a local web app that turns a folder of Markdown notes (by default `~/Personal-Desk`)
into a searchable, linked study tool. It runs entirely on your own machine, serves on
`127.0.0.1:8765` only, and **never writes to your notes**.

![Tour of Desk Brain: home, search, ask, graph, doubts, review, digest](docs/media/tour.gif)
*A tour of the real UI running on the made-up sample desk (`tests/fixtures/desk`). Regenerate with `tools/make_media.sh`.*

What it gives you:
- **Search**: keyword (BM25), meaning-based (semantic, MiniLM embeddings) and hybrid search across all pages.
- **Ask the desk**: answers made of sentences copied verbatim from your notes, each citing the note it came from; it says "I don't know" when nothing fits. Works offline with no LLM.
- **Related notes** on every page, plus backlinks.
- **Knowledge graph** of pages and links, with broken links and orphan pages highlighted.
- **Doubts board**: every `### 🔴 Q:` (open) and `### 🟢 Q:` (answered) question across pages.
- **Flashcards** built automatically from answered doubts and dated findings, scheduled with SM-2 spaced repetition.
- **Weekly digest**: what changed, what was answered, what is still open.
- **Phone-friendly** layout (usable at 375 px) and an optional token-protected **LAN mode** so you can open it on your phone.

It is interesting because it is small and private: no PyTorch, no Node build, no cloud. Search uses
a ~90 MB ONNX model, re-indexing is incremental, and everything it stores lives in `data/`.

### How it works
A scanner walks the notes folder (skipping private folders), a parser pulls out titles, links,
doubts and findings, and a chunker splits pages into heading sections stored in SQLite. Search
fuses BM25 and embedding results with reciprocal-rank fusion; Ask groups the top sections by page
and picks the best sentences. A FastAPI server exposes everything as JSON to a plain HTML/JS frontend.

```
~/Personal-Desk (read-only)
   │ scanner.py  walk, skip private dirs/symlinks        parser.py  titles, links, doubts, findings
   ▼
 chunker.py  heading sections ──► store.py  data/index.sqlite (incremental, change-event log)
                                    ├─ bm25.py   keyword ranking      ┐
                                    ├─ embed.py  MiniLM vectors (npy) ┴► search.py hybrid (RRF)
                                    ├─ graph.py / doubts.py / digest.py / related.py
                                    ├─ cards.py ──► review.py  data/flashcards.sqlite (SM-2)
                                    └─ ask.py (+ optional llm.py) cited answers
 app.py  FastAPI: /api/* JSON + static/ (plain HTML/JS/CSS, no build step)
         harden.py headers + rate limits · lan.py/auth.py optional LAN token mode
```
Re-indexing is incremental: pages are re-read only when mtime/size change, and sections are
re-embedded only when their content hash changes.

### Data flow
```mermaid
flowchart LR
  D[("~/Personal-Desk<br/>read-only")] --> S[scanner.py<br/>skip activity/ Personal/ tools/ _templates/]
  S --> P[parser.py<br/>titles · links · doubts · findings]
  P --> C[chunker.py<br/>heading sections]
  C --> DB[("data/index.sqlite")]
  DB --> B[bm25.py]
  DB --> E[embed.py<br/>MiniLM ONNX]
  B --> H[search.py<br/>hybrid RRF]
  E --> H
  DB --> G[graph / doubts / digest / related]
  DB --> K[cards.py] --> R[("review.py<br/>flashcards.sqlite SM-2")]
  H --> A[ask.py<br/>cited answers]
  H & G & R & A --> API[app.py FastAPI /api/*]
  API --> UI[static/ HTML+JS<br/>127.0.0.1:8765]
```

### Search and Ask pipeline
```mermaid
flowchart TD
  Q[query] --> M{mode}
  M -->|keyword| KW[BM25 over sections]
  M -->|meaning| SE[cosine over MiniLM vectors]
  M -->|hybrid| BOTH[both lists]
  BOTH --> RRF[reciprocal-rank fusion]
  KW & SE & RRF --> CUT[gibberish / low-score cut-off]
  CUT --> RES[ranked sections + highlighted snippets]
  RES -->|Ask tab| GRP[group by page ≤4 pages, ≤2 sections]
  GRP --> SENT[score sentences, keep ≤3 verbatim]
  SENT --> OK{score high enough?}
  OK -->|yes| ANS["answer with [n] citations"]
  OK -->|no| DK["I don't know + sources"]
  ANS -.optional loopback LLM.-> LLM[rephrase; drop sentences without valid n]
```

Re-indexing is incremental: pages are re-read only when mtime/size change, and sections are
re-embedded only when their content hash changes.

### Data flow
```mermaid
flowchart LR
  D[("~/Personal-Desk<br/>read-only")] --> S[scanner.py<br/>skip activity/ Personal/ tools/ _templates/]
  S --> P[parser.py<br/>titles · links · doubts · findings]
  P --> C[chunker.py<br/>heading sections]
  C --> DB[("data/index.sqlite")]
  DB --> B[bm25.py]
  DB --> E[embed.py<br/>MiniLM ONNX]
  B --> H[search.py<br/>hybrid RRF]
  E --> H
  DB --> G[graph / doubts / digest / related]
  DB --> K[cards.py] --> R[("review.py<br/>flashcards.sqlite SM-2")]
  H --> A[ask.py<br/>cited answers]
  H & G & R & A --> API[app.py FastAPI /api/*]
  API --> UI[static/ HTML+JS<br/>127.0.0.1:8765]
```

### Search and Ask pipeline
```mermaid
flowchart TD
  Q[query] --> M{mode}
  M -->|keyword| KW[BM25 over sections]
  M -->|meaning| SE[cosine over MiniLM vectors]
  M -->|hybrid| BOTH[both lists]
  BOTH --> RRF[reciprocal-rank fusion]
  KW & SE & RRF --> CUT[gibberish / low-score cut-off]
  CUT --> RES[ranked sections + highlighted snippets]
  RES -->|Ask tab| GRP[group by page ≤4 pages, ≤2 sections]
  GRP --> SENT[score sentences, keep ≤3 verbatim]
  SENT --> OK{score high enough?}
  OK -->|yes| ANS["answer with [n] citations"]
  OK -->|no| DK["I don't know + sources"]
  ANS -.optional loopback LLM.-> LLM[rephrase; drop sentences without valid n]
```

### Screens
| Search (hybrid) | Ask the desk |
|---|---|
| ![Hybrid search results](docs/media/search.png) | ![Ask answer with citations](docs/media/ask.png) |
| *Keyword + meaning search, fused with RRF.* | *Extractive answer; every sentence cites its note.* |
| ![Knowledge graph](docs/media/graph.png) | ![Doubts board](docs/media/doubts.png) |
| *Graph of pages and links (broken links shown).* | *🔴 open and 🟢 answered doubts across pages.* |
| ![Flashcard review](docs/media/review.png) | ![Weekly digest](docs/media/digest.png) |
| *Flashcards from answered doubts, SM-2 scheduling.* | *Weekly digest: what changed, what is still open.* |

<img src="docs/media/phone.png" width="240" alt="Phone view at 375px"> *Phone view at 375 px width.*

- `#/` — home: recently changed notes and open doubts; phone-friendly (header wraps, full-width search, ≥ 40px tap targets at 375px)
- `#/search?q=…` — search results; `#/page/<path>` — page view with backlinks
- `#/graph` — knowledge graph (canvas): colour = area, size = links, red ring = has bad links, dashed ring = orphan;
  area filter, folder/orphan toggles, highlight box; drag to pan, wheel to zoom, click a page to open it
- `#/doubts` — open / answered columns, area filter, search within doubts; each card links to the doubt in its page
- `#/digest?week=…` — weekly digest: answered, new doubts, findings, pages changed, still open (oldest first); previous/next week links
- `#/review` — flashcard review: front → **Show answer** (space) → grade 0–5 (keys 0–5; 0–2 = forgot, back tomorrow), link to the source section

### Privacy rules
- **The notes folder is read-only.** The app only opens files for reading; it never writes, moves or
  deletes anything there, and never runs git there.
- **Never indexed or shown:** `activity/`, `Personal/`, `tools/`, `_templates/`, any `_template/`
  folder and hidden folders (matched case-insensitively). Symlinks are never followed. Links into
  those areas are shown as "private" and never resolved; Ask answers blank them.
- **Nothing from your notes goes into git.** Index, embeddings and flashcard state live in `data/`
  (git-ignored). Tests use the made-up desk in `tests/fixtures/desk/`.
- **Local only.** By default it listens on 127.0.0.1 and rejects foreign `Host` headers. `--lan`
  (off by default) adds this machine's *private* LAN address only, with a token on every route; the
  optional LLM step accepts loopback URLs only. No data leaves the machine.

### Results
![Query latency chart](docs/media/latency.png)
*Real `scripts/perf.py` run on the sample desk (CPU only): median and p95 latency per mode.*

- 416 tests pass; `scripts/check.sh` runs the tests, a page-render safety check and server + LAN smoke tests.
- On a real 68-page notes folder: full index < 0.1 s, full embed ~11 s, hybrid search p95 2 ms,
  Ask p95 ~200 ms, `data/` ~90 MB.
- Keyboard shortcuts `/ ? h a g d r w`; security headers and rate limits on every route.

### Known limitations
- The UI's JS logic is tested with Node and its CSS checked statically, but it has had little
  testing in real desktop and phone browsers.
- "Answered this week" and "new page" in the digest rely on change tracking, which starts at the
  first index build.

### Repository layout
```mermaid
flowchart LR
  R[desk-brain/] --> RUN[run.sh<br/>one-command start]
  R --> DB[deskbrain/<br/>indexer, search, ask, cards, FastAPI app]
  DB --> ST[static/<br/>plain HTML/JS/CSS UI]
  R --> SC[scripts/<br/>check.sh · perf.py · demo.py · smoke tests]
  R --> T[tests/<br/>pytest + made-up fixtures/desk]
  R --> DA[data/ git-ignored<br/>index, vectors, flashcards, model]
  R --> DO[docs/media + tools/<br/>screenshots, charts, generators]
```
<details>
<summary>Module guide</summary>

- `deskbrain/config.py` — paths and exclusion lists
- `deskbrain/scanner.py` — walks the desk (no symlinks, excluded dirs pruned), guarded `read_page`
- `deskbrain/parser.py` — title, headings, links, doubts, dated findings; ignores HTML comments and code fences
- `deskbrain/links.py` — link resolver (relative, folder → README, `#anchors`, `[[wikilinks]]`, assets); links into private areas are `excluded` and never followed
- `deskbrain/chunker.py` — heading-based sections with stable ids, line ranges and breadcrumbs
- `deskbrain/store.py` — SQLite index in `data/` with incremental re-index by mtime/size + content hash, and a change-event log (ids only) for the digest
- `deskbrain/bm25.py` — tokenizer + light stemmer, BM25 ranking, highlighted snippets
- `deskbrain/embed.py` — fastembed MiniLM embeddings, vector store that only embeds changed sections
- `deskbrain/search.py` — keyword / semantic / hybrid (reciprocal-rank fusion) search with gibberish cut-offs
- `deskbrain/graph.py` — knowledge-graph nodes and edges from the index
- `deskbrain/doubts.py` — doubts board data (stable ids, filters, heading anchors)
- `deskbrain/cards.py` — flashcard generation (Q→A from 🟢 doubts; lead / cloze / recall cards from findings)
- `deskbrain/review.py` — SM-2 scheduling, review state + log in `data/flashcards.sqlite`, due queue, card lifecycle (`reconcile`)
- `deskbrain/digest.py` — weekly digest from page mtimes, dated findings/doubts and the index's change `events`
- `deskbrain/render.py` — safe Markdown → HTML for the page view
- `deskbrain/app.py` — FastAPI app; `deskbrain/static/` — plain HTML/JS/CSS frontend (`graph.js` = graph view)
- `tests/` — pytest suite and the fixture desk; `scripts/` — scripted checks

</details>

## System requirements
- **OS:** Linux or macOS (developed and tested on Linux). The scripts are Bash; the smoke tests use `curl` and `ss` (Linux).
- **CPU/RAM:** any modern CPU; no GPU needed (embeddings run on CPU via ONNX). A few hundred MB of free RAM is enough.
- **Disk:** about 400 MB in total: `.venv` ~255 MB, embedding model ~90 MB in `data/models/`, plus the index.
- **Python 3.11 or newer** with the `venv` module. On Debian/Ubuntu:
  ```bash
  sudo apt install python3 python3-venv curl
  ```
- **Python packages** (installed automatically into `.venv` by `./run.sh`): `fastapi`, `uvicorn`,
  `markdown-it-py`, `fastembed`, `numpy`, and for tests `pytest`, `httpx`.
- **Network access** for the first install and the one-time model download. After that it works offline.
- **A folder of Markdown notes.** Defaults to `~/Personal-Desk`; use `--desk PATH` or `DESK_PATH` for another one. The repo ships a made-up sample in `tests/fixtures/desk`.
- **Optional:**
  - Node.js: only used by some JS tests; without it those tests are skipped.
  - An OpenAI-compatible LLM server on loopback (e.g. on `127.0.0.1:11434`): only to rephrase Ask answers. Without it Ask returns the verbatim cited sentences.
  - Without the embedding model (or with `--no-semantic`), search is keyword-only and related notes use TF-IDF.

## How to run

1. **Clone the repository**
   ```bash
   git clone <repo-url> desk-brain
   cd desk-brain
   ```

2. **Set up** (optional: `./run.sh` does this for you on first run)
   ```bash
   python3 -m venv .venv
   .venv/bin/pip install fastapi uvicorn markdown-it-py fastembed numpy pytest httpx
   ```
   Then download the embedding model (~90 MB, into `data/models/`) and embed your notes, to enable meaning-based search:
   ```bash
   .venv/bin/python -m deskbrain embed
   ```
   If `python3 -m venv` fails with "ensurepip is not available", install `python3-venv` (see above).
   If the model download fails (no network), skip it: the app still works in keyword-only mode.

3. **Run**
   ```bash
   ./run.sh                               # your notes in ~/Personal-Desk
   ./run.sh --desk tests/fixtures/desk    # or try the made-up sample desk
   ```
   Options: `--desk PATH`, `--port N`, `--no-semantic`, `--lan [ADDR]`.

4. **What you should see:** the server indexes the notes (incrementally on later starts) and serves
   at <http://127.0.0.1:8765>. Open it in a browser: the home page shows recently changed notes and
   open doubts. Press **Re-index** after editing notes; the button is outlined when the index is stale.
   Stop the server with `Ctrl+C`.
   If port 8765 is busy, use `./run.sh --port 8766`. If search says it is keyword-only, run the `embed` step above.

5. **Run the tests and checks**
   ```bash
   scripts/check.sh            # tests + page-render check + server and LAN smoke tests on the sample desk (~30 s)
   .venv/bin/pytest -q         # tests only (embedding tests skip until the model is downloaded)
   ```
   All 416 tests and every check pass — see [full test results](docs/TEST_RESULTS.md).
   `scripts/check.sh` ends with `ALL CHECKS PASSED`. If it says "no .venv yet", run `./run.sh` once first.

6. **Run the demo**
   ```bash
   .venv/bin/python scripts/demo.py           # exercises every feature via the API on the sample desk, prints a summary table
   ```
   Add `--real` to use `~/Personal-Desk` instead (still read-only).

### Using it from your phone (LAN mode)
```bash
./run.sh --lan
```
This also serves on this machine's private LAN address, with a token required on every request.
Open <http://127.0.0.1:8765/pair> on the laptop to get the link for your phone. It is off by default and never binds to a public address.

### Optional: LLM-phrased answers
```bash
DESKBRAIN_LLM_URL=http://127.0.0.1:11434/v1 DESKBRAIN_LLM_MODEL=<model> ./run.sh
```
Any OpenAI-compatible server **on loopback only** (other hosts are refused at start). Confident
answers are rephrased from the cited sections only; sentences without a valid `[n]` citation are
dropped, and on any failure the verbatim answer is shown.

### Command line
```bash
.venv/bin/python -m deskbrain scan      # list indexable pages with heading/link/doubt/finding counts
.venv/bin/python -m deskbrain doubts    # list all doubts, open first
.venv/bin/python -m deskbrain links [--broken]   # resolve all links; summary + bad links
.venv/bin/python -m deskbrain chunks    # sections per page (the units search uses)
.venv/bin/python -m deskbrain index [-v]         # build / incrementally update data/index.sqlite
.venv/bin/python -m deskbrain search "sourdough starter"   # hybrid search (-k N, --all-sections, --mode keyword|semantic|hybrid)
.venv/bin/python -m deskbrain cards [--kind qa|lead|cloze|recall] [--show]   # flashcards from answered doubts + findings
.venv/bin/python -m deskbrain review [--new 20]    # today's study queue (due + new cards); state in data/flashcards.sqlite
.venv/bin/python -m deskbrain digest [--week 2026-W45]   # weekly digest (default: last 7 days; a date picks its ISO week)
.venv/bin/python -m deskbrain embed     # embed new/changed sections into data/index-vectors.* (downloads the ~90 MB model to data/models once)
.venv/bin/python -m deskbrain --desk tests/fixtures/desk scan   # any command against the sample desk
```
The desk path defaults to `~/Personal-Desk`; override with `DESK_PATH` or `--desk`.
The notes path defaults to `~/Personal-Desk`; override with `DESK_PATH` or `--desk`.

### More checks
```bash
scripts/smoke_server.sh                  # starts ./run.sh under timeout, curls endpoints, stops it
.venv/bin/python scripts/check_pages.py  # renders every page; fails on unsafe links or private paths
.venv/bin/python scripts/perf.py         # index time, query latency per mode, disk use; exit 1 over limits
tools/make_media.sh                      # regenerate the screenshots and tour GIF
```

### API
<details>
<summary>JSON endpoints under <code>/api/</code></summary>

- `GET /api/health` — desk name, index counts, `semantic` (model available) and `default_mode`
- `GET /api/search?q=…&k=20&all=false&mode=hybrid|keyword|semantic` — section hits with page, section, line,
  highlighted snippet, `match` (keyword / semantic / both), BM25 score and cosine similarity
- `GET /api/graph?folders=true` — page + folder nodes (degree, doubts, findings, bad links, orphan flag), deduplicated link edges, folder edges, broken-link list
- `GET /api/doubts?status=all|open|answered&area=…&q=…` — doubts board: question, status, asked, context, answer, page, line, heading `anchor`, stable `id`; plus whole-desk counts and areas
- `GET /api/cards?kind=all|qa|lead|cloze|recall&area=…` — flashcards: stable `id`, `kind`, `front`, `back`, page, line, anchor, content `hash`; plus counts per kind and areas
- `GET /api/review?new=20` — today's queue: `due` cards (with their SM-2 `review` state, most overdue first) and up to `new` unseen cards per day; plus counts
- `POST /api/review/grade` with JSON `{"id": card id, "grade": 0–5}` — records a review, returns the new schedule (404 for unknown cards)
- `GET /api/review/retired` — studied cards that are gone from the desk (id, page, kind, schedule; their text is not kept)
- `GET /api/review/card?id=` — one live card's schedule, grade log and lifecycle events (edited / renamed / retired / revived)
- `GET /api/page?rel=…` — rendered page (no raw HTML; links rewritten to in-app routes), headings, links, backlinks
- `GET /api/digest?week=2026-W45` — weekly digest (`week` = ISO week or a date in it; empty = last 7 days): changed / new / removed pages,
  new doubts, doubts answered in the window, dated findings, every still-open doubt with its age; `tracking.since` = when change tracking began
- `GET /api/index/status` — last re-index time, counts, pages changed on the desk since (stat-only; the UI polls it every 30 s and outlines the Re-index button when stale)
- `GET /api/related?rel=&k=5` — pages most like this one (mean section embeddings, or TF-IDF without the model, plus a small bonus for direct/shared links); never the page itself or private pages
- `GET /api/ask?q=&mode=` — Ask the desk top sections for a question, grouped per page (≤4 pages, ≤2 sections each), numbered citations `[1]..[n]` with path, heading, slug and line range, plus an extractive `answer`: up to 3 sentences copied verbatim from the cited sections, each tagged with its citation number; `known: false` ("don't know") when no sentence scores high enough. No LLM, works offline. Markdown link targets into `activity/`/`Personal/` are blanked in the returned text. UI: the **Ask** tab (`#/ask?q=`) shows the answer with clickable `[n]` citations that open the page at that heading, plus a collapsible “Sources” list (opened automatically on “I don't know”). Optional: set `DESKBRAIN_LLM_URL=http://127.0.0.1:11434/v1` (any OpenAI-compatible server **on loopback only**; other hosts are refused at start) and optionally `DESKBRAIN_LLM_MODEL`, and confident answers are re-phrased by that model from the cited sections only; every sentence must carry a valid `[n]` or it is dropped, and on any failure the verbatim extractive answer is shown. Response field `llm` = `off`/`skipped`/`ok`/`rejected`/`dont-know`/`error: …`
- `GET /api/recent?limit=10` — most recently changed pages (rel, title, mtime), newest first; private areas never listed
- `POST /api/reindex` — incremental re-index

</details>

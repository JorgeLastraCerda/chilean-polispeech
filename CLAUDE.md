# CLAUDE.md — what this repository is and how to work in it

This file describes the repository **as it currently is**, not as it should be. The target architecture, the design principles it is judged against, and the session protocol live in `BOOTSTRAP.md`. Read that file too before proposing structural changes.

---

## 1. What this is

`chilean-polispeech` is a research pipeline that collects plenary debate transcripts from the Chilean Chamber of Deputies, splits them into speaker turns, links each turn to the deputy who spoke and to that deputy's metadata (party, district, region, sex), stores the result in SQLite, and exposes it through a Streamlit dashboard.

It was built as the final project for the ICSS course (Introduction to Computational Social Science, University of Konstanz, taught by David Garcia). It is now being considered as the basis for a multi-parliament speech database for research use, so decisions made from here on should be judged by whether a second parliament could be added without rewriting the pipeline.

Current corpus, as stored in `data/chilean_polispeech.db`: 44 law sections, 938 speeches, 157 deputies, 29 parties, 403 militancy records, 155 district records. Coverage is the LVI legislative period, 2022-03-11 to 2026-03-10.

---

## 2. Real structure

```
.
├── BOOTSTRAP.md            # brief for the current phase of work; target architecture; style rules
├── CLAUDE.md               # this file
├── README.md               # one line, out of date
├── LICENSE.txt
├── .gitignore              # contains only "/Not to upload"; data IS committed
├── dashboard.py            # Streamlit app, ~550 lines, single file, run from repo root
├── notebooks/
│   ├── 1_intake/
│   │   ├── get_deputies.ipynb   # deputies, parties, militancies, districts -> SQLite
│   │   └── get_laws.ipynb       # scrapes BCN law histories -> data/extracted_laws/
│   ├── 2_cleaning/
│   │   ├── clean_speech.ipynb   # transcripts -> speaker turns -> processed/speeches.csv
│   │   └── matching_sql.ipynb   # name matching -> matched_speeches.csv -> SQLite tables
│   └── 3_exploration/
│       └── Analysis_suite.ipynb # exploratory analysis behind the report
├── data/
│   ├── chilean_polispeech.db    # SQLite, the working corpus
│   ├── discussion_summary.csv   # scrape ledger: one row per discovered discussion
│   ├── extracted_laws/law_<N>/  # per law: raw_page.html, discussion_*.txt, discussion_*.json
│   ├── external/                # comuna and region classification tables, leyes_por_tema.csv
│   └── processed/               # speeches.csv, turns.csv, matched_speeches.csv
└── deliverables/                # ICSS report, images, video, course PDFs
```

There is no package, no `pyproject.toml`, no tests, no CLI, and no requirements file. Dependencies are installed ad hoc inside notebooks. Everything runs by opening a notebook and executing cells top to bottom.

---

## 3. The pipeline, in the order it runs

**1. `notebooks/1_intake/get_deputies.ipynb`** pulls deputy metadata from two sources and writes four tables straight into SQLite with `pandas.to_sql`:

- `https://opendata.camara.cl/camaradiputados/WServices/WSDiputado.asmx/retornarDiputadosXPeriodo` (XML, period id 10 = LVI)
- `https://datos.bcn.cl/catalogo/servicio/ServiciosWebHistoriaDeLaLey/ObtenerParlamentariosActivos`

Produces `deputies`, `parties`, `militancies`, `districts`. A few cases are patched by hand (replacements mid-period, a death in office); those edits are documented in the notebook's markdown cells, not in code comments.

**2. `notebooks/1_intake/get_laws.ipynb`** is the scraper and the most important file in the repo. Per law it:

- GETs `https://www.bcn.cl/historiadelaley/nc/historia-de-la-ley/<bcn_id>/`, extracts law number and title, saves `raw_page.html`
- parses the index tree (`#arbol`) to discover every `Discusión en Sala` entry, recording its constitutional stage (`1.`, `2.`, `3.`) and `section_key` (`1.5`, `3.2`, …)
- filters to entries inside `START_DATE`–`END_DATE`
- for each entry, issues the site's **xajax** POST to open the "Ver documento completo" modal, parses the XML response, pulls the JS command that injects HTML into `$('.modal-body')`, unescapes it, and extracts the transcript
- writes `discussion_<date>_<section_key>.txt` and a `.json` bundle with law metadata, stage, date, paragraph and char counts, and an `is_preliminary` flag
- appends rows to `data/discussion_summary.csv`, deduplicated on `history_url` + `section_key`

Politeness is handled by `pause_random()`: 8-15s between transcripts, 20-40s between laws, with a browser User-Agent. Target laws are a hardcoded `LAW_URLS` list. There is no retry, no backoff, no resume, and no failure record: an exception inside `run_one_law` loses the whole law.

**3. `notebooks/2_cleaning/clean_speech.ipynb`** reads every `*.json` under `data/extracted_laws/`, splits each transcript on the speaker-header regex `^(El|La)\s+(señor|señora|señorita)\s+(.+?)\.-\s*$`, classifies each turn as `floor_control`, `minister`, or `substantive` (by role in parentheses plus procedural phrase matching), and produces `speech_clean` for substantive turns only: lowercased, digits and punctuation stripped, NLTK Spanish stopwords plus a hand-built custom list removed. Writes `data/processed/speeches.csv`.

The cleaning is destructive and bag-of-words oriented. `speech_raw` is preserved, so nothing is lost, but `speech_clean` cannot be used for anything that needs syntax, negation, or sentence boundaries.

**4. `notebooks/2_cleaning/matching_sql.ipynb`** extracts surnames (all-caps token runs) and given names (text after `don`/`doña`) from the speaker header, then matches against `deputies` in two passes: surname + first given-name token, then surname alone where that surname is unique in the chamber. Every row gets a `match_status` of `matched_name_lastname`, `matched_lastname_only`, or `unmatched`. It then creates and fills `law_sections` and `speeches`.

`speeches` is filled with plain `INSERT`, not upsert. Re-running this notebook duplicates rows.

**5. `dashboard.py`** joins the five tables into one dataframe, caches it, and offers top terms, TF-IDF group comparison, raw and ratio frequency comparison, KWIC context snippets, corpus statistics, and a time-dynamics view. Party is resolved through `militancies` with a hardcoded `date_end >= '2026-03-10'` filter, which pins the app to this legislative period. Run with `streamlit run dashboard.py` from the repository root; `DB_PATH` is relative to the working directory.

---

## 4. Conventions that are actually in force

- Notebook paths are relative to the notebook (`../../data/...`); `dashboard.py` paths are relative to the repo root. Nothing reads a central config.
- Raw payloads are kept. `raw_page.html`, the `.txt`, and the `.json` bundle all survive, and `speech_raw` sits next to `speech_clean` in the database. This is the one place where the fetch/parse separation principle is already honoured.
- `discussion_summary.csv` is the closest thing to job state and is the natural seed for a real state table.
- Explanatory prose lives in notebook markdown cells, and there is a lot of it. It is course-quality documentation of intent. Do not throw it away in a migration; move it into `docs/` or into docstrings.
- Naming is `snake_case`, English identifiers, Spanish domain terms kept untranslated (`dipid`, `law_number`, `section_key`).
- Data is committed to git, contrary to the target structure. Changing this is a migration step, not a decision to make silently.

## 5. Known weak points

Listed so no one has to rediscover them:

- Scraping is not resumable and does not retry. One network error loses a law.
- Discovery is a hardcoded URL list. There is no way to ask "every law promulgated in this period".
- The xajax modal extraction is string surgery on a JavaScript payload and will break silently on any site change. Nothing tests it.
- `is_preliminary` is recorded but never acted on downstream.
- Speaker matching is exact-string with no fuzzy fallback and no manual override table. Unmatched rows are counted but not triaged.
- Nothing validates a transcript at ingest. A truncated or empty modal response is saved like any other.
- The database is rebuilt by hand-run notebooks in a fixed order that is documented nowhere except this file.

---

## 6. Language and style

*Copied verbatim from `BOOTSTRAP.md` section 4.*

These rules apply to prose: documentation, README, commit messages, comments, anything written for a human to read. They do not apply to code.

**Do not use:**

- Em-dash-heavy sentence rhythm.
- Three-item lists where two items would do.
- Sentences of the form "It's not just X, it's Y."

<!--
This list is deliberately short and will grow as I notice things.
Add to it only when I ask. Do not extend it on your own initiative,
and do not infer additional rules from the ones above.
-->

Beyond that: match the voice of the samples in `docs/style/` when that folder has content in it. Until it does, write plainly and do not compensate with adjectives.

---

## 7. Working rules

From `BOOTSTRAP.md` section 6, restated because they govern every session:

- One session, one task.
- Before writing code, state which files and functions you will modify and what you will leave untouched. Wait for confirmation.
- When you propose an approach, say what it makes harder later.
- At the end of a task, state what you did not do: skipped cases, deferred cleanups, things you were unsure about.
- Push back when a request departs from settled practice or risks wasted work. Not on style preferences.
- Rewrite `HANDOFF.md` before the session ends: current state, what changed, what was left untouched, the next single task, anything known-broken.

Two further rules specific to this repository:

- **Never re-scrape to fix a parsing bug.** Raw payloads are on disk. If a parser is wrong, fix the parser and re-parse.
- **Treat BCN and camara.cl politely.** Delays and a real User-Agent are not optional, and any change to request volume gets discussed before it runs.

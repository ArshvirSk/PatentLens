<!-- Banner: add docs/banner.png here -->

<h1 align="center">PatentLens</h1>

<p align="center">A prior-art search engine built from scratch: custom inverted index, TF-IDF with cosine similarity, per-zone weighting, and an evaluation harness with real IR metrics — no Elasticsearch, no vector database.</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" />
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white" />
  <img alt="Vanilla JS" src="https://img.shields.io/badge/UI-Vanilla_JS_+_CSS-F7DF1E?logo=javascript&logoColor=black" />
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-1.26-013243?logo=numpy&logoColor=white" />
</p>

## What is PatentLens?

Searching patents for prior art is an information-retrieval problem, not a chat problem: you need ranked, explainable hits over a corpus you can re-index yourself. PatentLens implements the classic IR stack directly — tokenisation and Porter stemming, an inverted index over four document zones, TF-IDF weights, cosine similarity and weighted zone scoring — then evaluates it against labelled queries so the ranking quality is measured rather than asserted. It runs as a single Flask process serving a no-build SPA, which makes the whole pipeline readable in one sitting.

Built for the CSDC7023 Information Retrieval syllabus.

## Screenshots

| Prior-art search | Evaluation dashboard |
| --- | --- |
| ![Search](docs/screenshots/01-search.png) | ![Evaluation dashboard](docs/screenshots/03-evaluation.png) |

| Index explorer | How the ranking works |
| --- | --- |
| ![Index explorer](docs/screenshots/04-index-explorer.png) | ![How it works](docs/screenshots/05-how-it-works.png) |

The evaluation panel above is a live run of the harness against the committed query set: **MAP 0.4926** over 40 queries, with Precision@5 0.1950, Recall@5 0.5125 and F1@5 0.2595.

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Custom inverted index | Builds a term → postings index over `title`, `abstract`, `claims` and `description` without a search library | `src/indexer/index_builder.py`, `scripts/build_index.py` |
| Text processing | Tokenisation, stopword removal and Porter stemming | `src/indexer/preprocess.py`, `parser.py` |
| TF-IDF + cosine similarity | Vector-space scoring with document frequencies precomputed at index time | `src/retrieval/scorer.py` |
| Weighted zone scoring | Per-zone weights, adjustable from the UI | `src/retrieval/scorer.py`, UI zone-weight panel |
| Query parsing | Query tokens mapped onto the index structure | `src/retrieval/query_parser.py` |
| CPC class filter | Restrict results to a CPC class and choose result count | `POST /api/search` |
| Evaluation harness | 40 labelled queries with citation-based ground truth → MAP, Precision@K, Recall@K, F1@K | `src/evaluation/metrics.py`, `POST /api/evaluate` |
| Stats endpoint | Corpus and index statistics for the Index Explorer | `GET /api/stats` |
| Corpus scripts | HuggingFace BigPatent downloader plus a synthetic fallback generator | `scripts/download_real_patents.py`, `scripts/generate_dummy_patents.py` |
| SPA | Search, Evaluation, Index Explorer and How It Works in one dark-themed page | `src/ui/` |

### Status / Roadmap

- **Rocchio relevance feedback is a placeholder.** `src/retrieval/expansion.py` exists but is not wired into scoring, so query expansion is planned rather than implemented.
- **Recall is bounded by the labelled sets.** The evaluation uses 40 queries against citation-derived relevant sets, so the metric says how well this corpus retrieves those citations, not how a patent examiner would judge the results.
- The corpus is a fixed 5,000-record snapshot in `data/raw/patents.json`; there is no incremental indexing.

## Architecture

```
PatentLens/
├─ data/
│  ├─ raw/patents.json                 # 5,000 patent records (id, date, cpc, assignee,
│  │                                   # title, abstract, claims, description)
│  ├─ processed/inverted_index.json    # per-zone postings + precomputed df/TF-IDF
│  └─ queries/evaluation_queries.json  # 40 labelled queries
├─ scripts/
│  ├─ download_real_patents.py         # BigPatent streaming download
│  ├─ generate_dummy_patents.py        # synthetic fallback corpus
│  └─ build_index.py                   # corpus → inverted index
├─ src/
│  ├─ api/app.py                       # Flask: SPA + search/stats/evaluate/patent
│  ├─ indexer/                         # parser, preprocess, index_builder
│  ├─ retrieval/                       # query_parser, scorer (TF-IDF + zones), expansion (stub)
│  ├─ evaluation/metrics.py            # MAP, Precision@K, Recall@K, F1@K
│  └─ ui/                              # index.html, app.js, styles.css
└─ requirements.txt
```

```mermaid
flowchart LR
    C[patents.json] --> B[build_index.py]
    B --> I[(inverted_index.json)]
    Q[Query text] --> QP[query_parser + stemming]
    QP --> S[scorer: TF-IDF, cosine, zone weights]
    I --> S
    S --> R[Ranked results]
    E[evaluation_queries.json] --> EV[POST /api/evaluate]
    R --> EV
    EV --> M[MAP / P@K / R@K / F1@K]
    R --> UI[SPA]
    M --> UI
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | Python 3.11 |
| Web | Flask 3.0, flask-cors |
| Text processing | NLTK 3.8 (stopwords), custom Porter stemmer, regex |
| Data handling | NumPy 1.26, pandas, BeautifulSoup 4 |
| Frontend | Vanilla HTML/CSS/JS (no build step) |
| Evaluation | Custom metrics module (MAP, Precision/Recall/F1@K) |

## Setup

### Prerequisites

- Python 3.11
- pip

### Install

```bash
git clone https://github.com/ArshvirSk/PatentLens.git
cd PatentLens
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

```powershell
git clone https://github.com/ArshvirSk/PatentLens.git
Set-Location PatentLens
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Run

```bash
python src/api/app.py            # http://localhost:5000
```

The index is committed, so no rebuild is needed. To regenerate it:

```bash
python scripts/download_real_patents.py 5000   # needs the `datasets` package
python scripts/build_index.py
```

On first use, NLTK may need its stopword corpus: `python -c "import nltk; nltk.download('stopwords')"`.

### Environment variables

None. The app reads only local files under `data/`.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | SPA |
| POST | `/api/search` | Ranked results for `{query, top_k, cpc?}` |
| GET | `/api/stats` | Corpus and index statistics |
| POST | `/api/evaluate` | Runs the 40-query harness and returns aggregate + per-query metrics |
| GET | `/api/patent/<patent_id>` | Full patent record |

## Testing

No automated test suite is included. Quality is measured through the evaluation harness instead:

```bash
curl -X POST http://localhost:5000/api/evaluate -H "Content-Type: application/json" -d "{}"
```

The committed query set and index reproduce **MAP 0.4926, Recall@5 0.5125** (run while writing this README).

## License

No license file is present in this repository.

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)

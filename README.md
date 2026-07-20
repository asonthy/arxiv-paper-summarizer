# arXiv Paper Summarizer

Give it a list of arXiv IDs or URLs and it fetches each paper's metadata and full
text, sends it to **Claude**, **Gemini**, or **OpenAI** for a structured read, and
assembles the results into a table (and an `.xlsx`) with one row per paper:

Short Summary, Long Summary, Key Takeaways, Techniques Used, Key Results, Key Graphs,
Source Code Location, arXiv URL (clickable), Limitations, Future Research Directions,
Metrics Used.

The full-detail view also pulls each paper's **actual figures and tables** from
arXiv's HTML rendering and displays them inline -- real images and rendered tables,
not just the model's text description of them.

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Copy the env template and fill in the key for whichever provider you plan to use:
   ```bash
   cp notebooks/.env.example notebooks/.env
   ```

   | Provider | Env var | Get a key |
   |---|---|---|
   | Claude | `ANTHROPIC_API_KEY` | https://console.anthropic.com/settings/keys |
   | Gemini | `GOOGLE_API_KEY` | https://aistudio.google.com/apikey |
   | OpenAI | `OPENAI_API_KEY` | https://platform.openai.com/api-keys |

   You only need the key for the provider you set in the notebook (`PROVIDER`
   below) -- the others can be left blank.

3. Open the notebook and run it top to bottom:
   ```bash
   jupyter lab notebooks/summarize_arxiv_papers.ipynb
   ```

## Usage

In the notebook:

- **`PROVIDER`** (Config cell) -- `"claude"`, `"gemini"`, or `"openai"`.
- **`PAPERS`** (Input papers cell) -- edit this list with the arXiv IDs or URLs you
  want summarized. `abs`, `pdf`, and `html` links all work, with or without a
  version suffix, e.g.:
  ```python
  PAPERS = [
      "1706.03762",
      "https://arxiv.org/abs/2005.11401",
      "https://arxiv.org/pdf/2203.02155",
  ]
  ```

Running the rest of the notebook fetches each paper, summarizes it, and renders:
1. A compact styled table of every column.
2. A full-detail card per paper, followed by its actual figures/tables.
3. `paper_summaries.xlsx` written to the project root.
4. Per-paper files under `papers/` (see below).

## Per-paper cache (`papers/`)

Each paper gets its own directory, named `<slugified-title>_<arxiv-id>`:

```
papers/<paper_title>_<arxiv_id>/
  paper_full_text.md                                # extracted full text (flat)
  paper_full_text_with_layout.md                     # same text, with the paper's original headings preserved
  figures/                                            # downloaded images + manifest.json (captions)
  tables/                                             # extracted tables as .html + manifest.json (captions)
  paper_summary_<provider>_<model>.md                 # structured summary, e.g. paper_summary_claude_claude_sonnet_4_5.md
  paper_summary_<provider>_<model>.html               # same content, styled standalone page w/ embedded figures & tables
  paper_summary_with_layout_<model>.md                # layout-preserving summary (see below)
  paper_summary_with_layout_<model>.html              # same content, rendered as a styled standalone page
```

Three independent cache layers, all gitignored (`papers/` is a local cache, not meant
to be committed):

- **Text/figures/tables** -- if a paper was already downloaded, its cached text files,
  `figures/`, and `tables/` are reused instead of re-fetching from arXiv, regardless
  of which provider/model you're using.
- **Structured summary** -- each `PROVIDER`/model combo gets its own
  `paper_summary_<provider>_<model>.md`. If that file already exists, its content is
  parsed back in and reused **with no LLM call** -- re-running with the same model is
  free and instant. Switching `PROVIDER` or the model string produces a new file
  alongside any existing ones (nothing is overwritten), so you can compare how
  different models summarized the same paper.
- **Layout-preserving summary** -- a second, independent kind of summary:
  `paper_summary_with_layout_<model>.md` mirrors the paper's own section headings
  exactly (same text, same nesting, same order) with each section's content replaced
  by a concise summary of *only* that section -- good for skimming a paper in its own
  shape rather than a re-organized one. Uses a separate prompt that explicitly
  instructs the model to leave headings untouched. The matching `.html` renders that
  markdown (headings, paragraphs, lists) as a styled standalone page. Cached the same
  way -- if the `.md` already exists for the current model, it's read back as-is with
  no LLM call (and the `.html` is regenerated from it if missing). Skipped entirely
  for papers with no HTML rendering (nothing to preserve the layout of).

Delete a paper's directory (or just a specific `paper_summary*` file) to force a
re-fetch/re-summarize.

## Notes

- Full paper text is pulled from arXiv's HTML rendering (`arxiv.org/html/<id>`);
  papers without one (mostly pre-2023) fall back to abstract-only summarization (and
  aren't cached, since there's nothing to reuse).
- `notebooks/.env` is gitignored -- never commit real API keys.
- Free-tier Gemini keys typically have **zero quota for `-pro` models**; if you hit a
  404 or 429 on `GEMINI_MODEL`, switch to a `-flash` model (the default,
  `gemini-2.5-flash`, works on free-tier keys) or enable billing on your Google AI
  Studio project.

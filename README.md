# arXiv Paper Summarizer

Give it a list of arXiv IDs or URLs and it fetches each paper's metadata and full
text, sends it to **Claude**, **Gemini**, or **OpenAI** for a structured read, and
assembles the results into a table (and an `.xlsx`) with one row per paper:

Short Summary, Long Summary, Techniques Used, Key Results, Key Graphs, Source Code
Location, arXiv URL (clickable), Limitations, Future Research Directions, Metrics
Used.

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
2. A full-detail card per paper.
3. `paper_summaries.xlsx` written to the project root.

## Notes

- Full paper text is pulled from arXiv's HTML rendering (`arxiv.org/html/<id>`);
  papers without one (mostly pre-2023) fall back to abstract-only summarization.
- `notebooks/.env` is gitignored -- never commit real API keys.
- Free-tier Gemini keys typically have **zero quota for `-pro` models**; if you hit a
  404 or 429 on `GEMINI_MODEL`, switch to a `-flash` model (the default,
  `gemini-2.5-flash`, works on free-tier keys) or enable billing on your Google AI
  Studio project.

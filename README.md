# Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions

![Overview](assets/overview_figure.png)

We extract the research idea (problem, method, evaluation) of every ICLR submission from 2017 to 2027 and look for
methods ("tools") whose use spikes beyond the trend. Niche methods such as Holm correction spike as much as
breakthroughs such as on-policy distillation. Unlike breakthroughs, they cannot be traced to a shared reference.

📝 **Blog post:** [monasch.github.io/blog/ai-influence-on-iclr-submissions](https://monasch.github.io/blog/ai-influence-on-iclr-submissions/)

## Reproduce the figures

```bash
pip install -r requirements.txt
cd notebooks && jupyter nbconvert --to notebook --execute --inplace figures.ipynb
```

[`notebooks/figures.ipynb`](notebooks/figures.ipynb) makes Figures 3–5 of the paper (written to `figures/`) from the
compact CSVs in `data/`. With a LaTeX installation the figures are typeset with LaTeX, as in the paper.

| file | content |
|---|---|
| `papers_per_year.csv` | Method/Observation papers per year |
| `tools.csv.gz` | tool clusters (cosine 0.85) and their labels |
| `tool_counts.csv.gz` | papers per tool and year |
| `tool_papers_2027.csv.gz`, `paper_refs_2027.csv.gz`, `works_2027.csv.gz` | references of the 2027 papers that use an excess tool |

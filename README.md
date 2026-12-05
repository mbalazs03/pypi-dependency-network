# PyPI dependency network

![Packages that depend on typing-extensions, directly or indirectly](figures/banner.png)

Network analysis of the 5000 most downloaded PyPI packages (snapshot: 2026-11-01). An edge A -> B means that A depends on B. Blast radius is the number of packages that depend on a package, directly or indirectly.

## Questions and results

1. Are popular packages also the structurally important ones? Partly. The Spearman correlation between downloads and PageRank is 0.56.
2. Which metric predicts blast radius best? In-degree has the highest Spearman correlation (0.97), but PageRank finds more of the top 50 (35 of 50).
3. How robust is the network? Removing the top 5 packages by PageRank affects 54% of the network, 5 random packages affect about 1%.

### Popularity vs. blast radius

![Downloads vs. blast radius](figures/q1_popularity_vs_blast.png)

### Targeted vs. random removal

![Affected packages and largest component after removal](figures/q3_robustness.png)

## Data

- Download counts (last 30 days): [top-pypi-packages](https://github.com/hugovk/top-pypi-packages) by Hugo van Kemenade (CC BY 4.0)
- Dependencies: the [PyPI JSON API](https://docs.pypi.org/api/json/) (`requires_dist`)

See [data/README.md](data/README.md) for details and licenses.

## Run

```
pip install jupyter requests packaging networkx pandas numpy scipy matplotlib adjustText
jupyter lab notebook.ipynb
```

The data is cached in `data/`, so nothing is downloaded again. To get a fresh snapshot, delete `data/top.json` and `data/requires.json`. The plots are in `figures/`.

## Limitations

- Only the top 5000 packages are included, so the real blast radius can be larger.
- Optional dependencies (extras) are skipped.
- Python version and platform conditions are ignored, so backports like `exceptiongroup` look more important than they are on a recent Python.

## License

Code and figures: [MIT](LICENSE). The files in `data/` keep the licenses of their sources.

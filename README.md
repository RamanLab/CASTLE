# CASTLE: Computational Analysis of SynThetic LEthals

[![Paper](https://img.shields.io/badge/bioRxiv-10.1101%2F2021.02.08.430024-2ea44f)](https://doi.org/10.1101/2021.02.08.430024) [![Project page](https://img.shields.io/badge/Project_page-ramanlab.github.io-ee2128)](https://ramanlab.github.io/software/castle/) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

CASTLE is a database of synthetic lethal genes and reactions predicted computationally from the
genome-scale metabolic models of more than 100 organisms, many of them pathogens or opportunistic
pathogens. For each organism it lists **single, double and triple lethal** sets of genes and
reactions, predicted with the [Fast-SL](https://github.com/RamanLab/FastSL) algorithm run on models
from the [BiGG](http://bigg.ucsd.edu/) and [VMH](https://www.vmh.life/) collections.

**Browse the database:** https://ramanlab.github.io/CASTLE/

## What is in this repository

This repository is the CASTLE website (served with GitHub Pages) and its data:

| Path | Contents |
|---|---|
| `index.html`, `about.html`, `contact.html` | The website |
| `master.csv`, `bifidos.csv` | Summary tables: lethal-set counts per organism and a link to its source model |
| `Single_Lethal_*`, `Double_Lethal_*`, `Triple_Lethal_*`, `Synthetic_Lethal/` | Per-organism result pages |
| `json/`, `CSV/`, `mat/`, `zip/` | Per-organism results in machine-readable formats |

## Citation

If you use CASTLE in your work, please cite:

> Vimaladhasan Senthamizhan, Sunanda Subramaniam, Arjun Raghavan, Karthik Raman (2021). CASTLE: A database of synthetic lethal sets predicted from genome-scale metabolic networks. *bioRxiv*. [doi:10.1101/2021.02.08.430024](https://doi.org/10.1101/2021.02.08.430024)

```bibtex
@article{Senthamizhan2021CASTLE,
  author  = {Vimaladhasan Senthamizhan and Sunanda Subramaniam and Arjun Raghavan and Karthik Raman},
  title   = {CASTLE: A database of synthetic lethal sets predicted from genome-scale metabolic networks},
  journal = {bioRxiv},
  year    = {2021},
  doi     = {10.1101/2021.02.08.430024}
}
```

## Learn more

- **Project page:** [ramanlab.github.io/software/castle](https://ramanlab.github.io/software/castle/): an overview, how others have used it, and related publications
- **Open the database:** https://ramanlab.github.io/CASTLE/
- **Lab:** [Computational Systems Biology Lab, IIT Madras](https://ramanlab.github.io/)
## License

Released under the [MIT License](LICENSE).

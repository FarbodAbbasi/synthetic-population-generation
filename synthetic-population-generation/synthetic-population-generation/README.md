# Feasible and Novel Synthetic Population Generation

Code accompanying **“Feasible and Novel Synthetic Population Generation with Tabular and Sequential Travel Attributes.”**

The framework generates synthetic individuals in two stages:

1. **Tabular synthesis:** WGAN-GP with the vanilla baseline and three regularizers — **IGP**, **LDR**, and **CLAP** — for socio-demographic attributes.
2. **Sequence synthesis:** conditional **Transformer** and **LSTM+Attention** models generate departure-time, trip-purpose, and travel-mode sequences.

In the paper, IGP gives the strongest Stage-1 weighted novelty F1 score, while the best overall sequential combination is CLAP + Transformer.

## Repository structure

```text
.
├── notebooks/
│   ├── 00_full_pipeline.ipynb
│   ├── 01_tabular_generation.ipynb
│   └── 02_sequence_generation.ipynb
├── data/
│   └── README.md
├── outputs/                 # generated locally; ignored by Git
├── paper/
│   └── manuscript.pdf
├── requirements.txt
├── CITATION.cff
└── .gitignore
```

## Setup

Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

Run Jupyter **from the repository root**.

## Data

The Montreal 2018 Origin-Destination survey data are **not included** in this repository. Place the prepared input file at:

```text
data/initial_data_for_GAN.csv
```

Required tabular columns:

```text
m_auto, m_pers, p_sexe, p_grage, p_statut, p_permis, p_mobil
```

Required sequence columns:

```text
d_grhre_vec, d_motif_vec, d_mode_main
```

See `data/README.md` for the expected representation.

## Running the code

For the simplest end-to-end reproduction, run:

```text
notebooks/00_full_pipeline.ipynb
```

For the full experiment workflow:

1. Run `notebooks/01_tabular_generation.ipynb`.
2. Run `notebooks/02_sequence_generation.ipynb`.

Generated files are written under `outputs/`.

> Training is computationally intensive. The notebooks automatically use CUDA when a compatible GPU is available.

## Reproducibility notes

- Default random seed: `42`
- Main paper training fraction: `1%`
- Stage 1: WGAN-GP with vanilla, IGP, LDR, and CLAP variants
- Stage 2: LSTM+Attention and Transformer
- The committed notebooks have outputs cleared to keep the repository clean and machine-independent.

## Citation

If you use this code, please cite the accompanying paper. A GitHub-compatible citation file is provided in `CITATION.cff`.

## License

No open-source license is specified in the supplied materials. Add a license before public release if you want to grant reuse rights beyond GitHub's default terms.

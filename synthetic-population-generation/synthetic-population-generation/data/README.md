# Data

The dataset is intentionally not included in the repository.

Place the prepared analysis file here as:

```text
data/initial_data_for_GAN.csv
```

## Required columns

### Tabular attributes

- `m_auto` — number of vehicles
- `m_pers` — household size
- `p_sexe` — gender
- `p_grage` — age group
- `p_statut` — employment/status category
- `p_permis` — driver's-license status
- `p_mobil` — mobility status

### Sequential travel attributes

- `d_grhre_vec` — departure-time-group sequence
- `d_motif_vec` — trip-purpose sequence
- `d_mode_main` — main travel-mode sequence

The sequence fields are expected to contain integer-coded lists. If loaded from CSV as
strings, the notebooks parse Python-list representations such as `[1, 4, 7]` with
`ast.literal_eval`.

The code also recognizes the study's zero-trip sentinel representation `[0]` when
computing trip-length distributions.

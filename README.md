# What Makes a Hit Song?

An analysis project examining whether happier-sounding songs receive more streams after accounting for other audio features and genre.

**Researchers:** Alex Griffa, Preet Khimasia, Shakthi Kannan, and Yusuf Mirasyedi.

## Research question

Are higher-valence tracks associated with more streams after accounting for other audio features and genre?

Valence measures musical positivity on a scale from 0 to 1. The project uses total recorded streams as a measure of popularity and follows a fictional consulting scenario for Aspy Records. The estimates describe associations in the dataset; they do not establish that changing a song's valence would cause additional streams.

## Main findings

The project uses 10,000 tracks. The table shows how the estimated association changes as the log-stream regressions account for additional audio features and genre.

| Specification | Valence coefficient | Estimated change for +0.10 valence | Adjusted R² |
| --- | ---: | ---: | ---: |
| Raw-stream OLS | 2,879,733 | +287,973 streams | 0.0027 |
| Simple log-stream OLS | 1.3676 | +14.66% | 0.0146 |
| Log streams with tempo, acousticness, and duration | 0.9521 | +9.99% | 0.0555 |
| Initial genre-adjusted benchmark | 0.5041 | +5.17% | 0.0881 |
| Refined log-stream model | 0.5134 | **+5.27%** | **0.0932** |

In the refined model, a 0.10 increase in valence is associated with **5.27% higher fitted geometric mean streams**, with a **95% artist-clustered confidence interval of 2.66% to 7.94%**. We transform the log-stream coefficient using `100 * (exp(0.10 * beta_valence) - 1)`. Models with the same outcome scale can be compared by adjusted R².

The association remains positive with release-year controls (+5.19%) and with artist and release-year fixed effects (+6.19%, 95% CI 2.96% to 9.52%). The Poisson log-link model estimates a **+3.39%** difference in conditional arithmetic mean streams, with a 95% CI of **−1.05% to 8.02%**.

## Repository contents

| File | Purpose |
| --- | --- |
| [what_makes_a_hit_song.ipynb](what_makes_a_hit_song.ipynb) | Analysis notebook with the model progression, expanded specification search, refined equation, and saved results |
| [requirements.txt](requirements.txt) | Python analysis and Jupyter dependencies |
| [.gitignore](.gitignore) | Excludes local environments, notebook checkpoints, credentials, and downloaded data |

## Data

- **Source:** [What Makes a Song Go Viral? — 10,000 Tracks](https://www.kaggle.com/datasets/vedauv/what-makes-a-song-go-viral-10000-tracks/data) by `vedauv` on Kaggle.
- **Dataset handle:** `vedauv/what-makes-a-song-go-viral-10000-tracks`.
- **File loaded:** `viral_songs.csv`.
- **Saved sample:** 10,000 tracks, 17 columns, and ten genres.

The notebook downloads the dataset with `kagglehub.dataset_load` and the Pandas adapter. The CSV is not bundled in this repository. Consult the source dataset for its provenance, current contents, and reuse terms; the project does not independently verify the underlying measurements.

The principal variables are:

| Variable | Meaning and use |
| --- | --- |
| `streams` | Total recorded streams; the dependent variable, in levels or natural logs |
| `valence` | Musical positivity, from 0 to 1; the main explanatory variable |
| `tempo_bpm` | Tempo in beats per minute, evaluated in the benchmark and expanded comparisons |
| `acousticness` | Acousticness score, from 0 to 1; an audio control |
| `duration_sec` | Track duration in seconds; examined in sensitivity models |
| `genre` | Nominal genre category; Pop is the reference category |

The dataset also includes release year, anonymized artist identifiers in `artist`, and audio measures for energy, danceability, loudness, instrumentalness, speechiness, and liveness. The binary `viral` label is excluded from the model because its timing and construction could incorporate streaming success.

## Methodology

The notebook starts with raw streams and simple log-stream OLS, then adds audio controls and genre. Section 8 compares expanded control sets, quadratics, interactions, and splines on the same complete-case sample. The comparisons use joint Wald tests, Holm adjustments for exploratory groups of tests, and five-fold validation that holds out entire artists.

The refined log-stream specification is

```python
np.log(streams) ~ valence + acousticness + energy_c * dance_c + instrumentalness + speechiness + C(genre, Treatment(reference="Pop"))
```

The variables `energy_c` and `dance_c` are centered at 0.50. Their interaction lets the association with one measure vary with the other. The model uses artist-clustered standard errors across 1,987 artist groups, with HC3 as a sensitivity check. Tempo, loudness, liveness, and duration add little jointly in the full linear model (clustered p = 0.318). Release-year controls and artist fixed effects provide separate sensitivity checks.

Clustered Ramsey RESET gives p = 0.432 for the selected model after the reduced linear model gave p = 0.029. The conventional Breusch–Pagan and rank-aware White tests indicate unequal variance. Artist-held-out RMSE on log streams improves modestly from 1.92187 for the original benchmark to 1.91686 for the refined model. The interaction was selected during exploration, and an independent sample would be needed to assess prediction after selection.

## Run the notebook

Use Python 3.10 or newer. Python 3.12 is a reasonable starting point; the original notebook records a Python 3 kernel without an exact version.

1. Download or clone this repository and open a terminal in its folder.
2. Create an isolated environment and install the dependencies.

   **Windows PowerShell:**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m jupyterlab
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   .venv/bin/python -m jupyterlab
   ```

3. Open `what_makes_a_hit_song.ipynb` in JupyterLab. Select the environment's Python kernel, restart it, and run all cells from top to bottom.
4. Allow the data-loading cell to download `viral_songs.csv` from Kaggle. The first run requires internet access. If Kaggle requires authentication or consent for the resource, follow the [official KaggleHub setup instructions](https://github.com/Kaggle/kagglehub#authenticate).

The requirements include `kagglehub[pandas-datasets]` for the [Pandas dataset adapter](https://github.com/Kaggle/kagglehub#load-dataset). `statsmodels>=0.14.6` covers the warning class imported by the diagnostics cell. The requirements file lists the dependencies used in the notebook.

For an offline rerun, first obtain the CSV from the source and place it beside the notebook. Replace the dataset-loading cell locally with:

```python
df_songs = pd.read_csv("viral_songs.csv")
display(df_songs.head())
```

## Reproducibility and limitations

- All 16 code cells completed from a clean Colab runtime. Run them in order because later cells reuse the sample, model fits, and validation folds created earlier.
- The data loader requests the latest Kaggle dataset version. The verified Colab run used version 1. Future reruns may differ if the data or package versions change.
- The common estimation sample requires complete features, genre, release year, an artist identifier, and positive stream counts. All 10,000 tracks met those conditions in the verified run.
- The coefficient describes an adjusted association. Promotion, playlist access, artist reach, and differences in streaming exposure remain plausible explanations. The sample's provenance and sampling design limit generalization.
- The reported confidence interval conditions on the selected specification. The validation folds helped select the model.
- Some internal notebook links use Colab-specific cell anchors. The relevant sections remain available by their headings on GitHub and in JupyterLab.

## Credits

Prepared for ECON6113 by Alex Griffa, Preet Khimasia, Shakthi Kannan, and Yusuf Mirasyedi. Dataset credit belongs to its Kaggle publisher. This repository does not assign a new license to the dataset or the coauthored project.

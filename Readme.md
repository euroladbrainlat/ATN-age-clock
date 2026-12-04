# ATNAG: a plasma AT(N) aging clock

Code for the paper on **ATNAG**, a biological aging clock trained on plasma AT(N)
biomarkers (p-tau181, p-tau217, NfL and the Aβ42/40 ratio) in the ReDLat cohort
and externally validated in the GERO cohort.

The clock is a support vector regression (RBF kernel) that predicts chronological
age from plasma biomarkers.
---

## Repository structure

```
.
├── Code/
│   ├── main-atnag.ipynb        # main analysis 
│   └── supp-oov.ipynb          # external validation in GERO 
└── Data/
    └── databases.parquet       
```

All notebooks are run from inside `Code/` and read the data with the
relative path `../Data/databases.parquet`. Results are written to
`Code/Results/`, which is created automatically.

---

## Data

`Data/databases.parquet` holds one row per participant, with both cohorts stacked
and identified by the `Base` column. The notebooks expect these columns:

| Column | Description |
| --- | --- |
| `ID` | Unique participant identifier |
| `Base` | Cohort (`Redlat`, `Gero`) |
| `age` | Chronological age in years |
| `sex` | Sex |
| `education` | Years of formal education |
| `country` | Country of recruitment |
| `diagnosis` | `CN`, `AD`, `FTD` |
| `p-tau181`, `p-tau217`, `NfL`, `AB40`, `AB42`, `ratio AB42/40` | Plasma biomarkers |
| Cognitive and functional scores | Used in the clinical-association section |

---

## Requirements

Python 3.10 or later, with:

```
numpy
pandas
pyarrow
scikit-learn
statsmodels
scipy
matplotlib
seaborn
openpyxl
jupyterlab
```


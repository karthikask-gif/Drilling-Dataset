# Drilling Dataset

Real-world multivariate drilling sensor recording used in:

> V. Garg and Karthika S. K., "A Hierarchical Unsupervised Framework for Autonomous Event Detection and Spatial Validation in Multivariate Time-series." [JOURNAL, YEAR, DOI - add when available]

## Overview

| | |
|---|---|
| Source | [DATA OWNER / HOW THE DATA WAS OBTAINED] |
| Permission to publish | [WHO GRANTED IT] |
| Period | 28 December 2018 to mid-January 2019 (about 20 days) |
| Sampling interval | 1 second |
| Observations | 1,653,640 |
| Sensor channels | 17 |
| Missing-value code | `-999.25` |
| File | [FILENAME, SIZE] |
| Changes from the raw recording | [NONE / LIST ANY ANONYMISATION OR REMOVED COLUMNS] |

The first row holds the column names, the second row holds the units, and data starts on the third row.
Timestamps use the format `YYYY-MM-DD HH:MM:SS`. Time zone: [ADD].

## Columns

| Column | Description | Unit |
|---|---|---|
| [TIMESTAMP COLUMN NAME] | Time of observation | |
| BPOS | Block position | [UNIT] |
| HKLA | Hook load (average) | t |
| SPPA | Standpipe pressure (average) | psi |
| DMEA | Hole depth (measured) | m |
| DBTM | Bit depth (measured) | m |
| MFIA | Mud flow in (average) | L/min |
| RPMA | Rotary speed (average) | [UNIT] |
| TQA | Torque (average) | [UNIT] |
| ROPA | Rate of penetration (average) | [UNIT] |
| WOBA | Weight on bit (average) | [UNIT] |
| HKLX | Hook load (maximum) | [UNIT] |
| TQX | Torque (maximum) | [UNIT] |
| SPM1 | Pump 1 strokes per minute | strokes/min |
| SPM2 | Pump 2 strokes per minute | strokes/min |
| MFOP | Mud flow out | % |
| TVA | Active tank volume | [UNIT] |
| MDIA | Mud density in (average) | [UNIT] |

## Loading the data

```python
import pandas as pd

df = pd.read_csv("[FILENAME]", skiprows=[1], na_values=[-999.25],
                 parse_dates=["[TIMESTAMP COLUMN NAME]"],
                 index_col="[TIMESTAMP COLUMN NAME]").sort_index()
```

## Labels

The recording has no event labels. The Daily Drilling Report used for cross-checking in the paper is [INCLUDED / NOT INCLUDED BECAUSE ...].

## License and citation

Released under [LICENSE, e.g. CC BY 4.0]. Please cite the paper above and the archived dataset: [ZENODO DOI].

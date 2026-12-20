# CodeAlpha_DataVisualization
Wine Dataset Analysis and Visualization using Python, Pandas, Matplotlib and Seaborn
# CodeAlpha Task 3: Data Visualization

## Project: The Chemistry of Wine

**Objective:** Turn real chemical measurement data into a clear, decision-oriented visual story, using Python, pandas, Matplotlib and Seaborn.

## Dataset
The **UCI Wine recognition dataset**, distributed with scikit-learn (`load_wine`). It contains **178 samples**, **13 numeric chemical measurements**, and **3 coded wine classes**. Each CSV row is a sample. These classes are dataset categories, not quality ratings or wine brand names. No synthetic observations have been used.

Original source: https://archive.ics.uci.edu/dataset/109/wine
Documentation: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html

## Questions and visualizations
| File | Question addressed |
| --- | --- |
| `charts/00_wine_dashboard.png` | How do the classes and key chemical features compare at a glance? |
| `charts/01_class_distribution.png` | How many samples are in each class? |
| `charts/02_alcohol_by_class.png` | How does alcohol content vary across classes? |
| `charts/03_flavanoids_vs_color.png` | Can classes be distinguished by flavanoids and color intensity? |
| `charts/04_correlation_heatmap.png` | Which measured chemical features co-vary? |
| `charts/05_median_proline.png` | Which class has the highest median proline? |

## Findings grounded in this CSV
1. **Class balance:** `class_1 ` has 71 samples, followed by `class_0` (59) and `class_2` (48). Analysis should retain class labels to avoid overlooking smaller groups.
2. **Alcohol:** Class median values are 13.75 (`class_0`), 12.29 (`class_1`), and 13.16 (`class_2`). Alcohol alone does not perfectly discriminate among every sample.
3. **Proline:** Class medians are 1095 (`class_0`), 495 (`class_1`), and 627.5 (`class_2`). Class-level summaries highlight large contrasts.
4. **Chemical relationships:** Total phenols and flavanoids are strongly positively associated (Pearson r = 0.865), but correlation does not imply causation.
5. **Scatterplot:** Class-specific clusters appear using flavanoids and color intensity, with some overlap. These features may be useful for further supervised classification; this project does **not** train or assess a classifier.

## Interpretation / suggested next action
For exploratory decisions about measurement selection, compare multiple chemical features instead of relying on only alcohol. Validate any future prediction approach with a train/test split; do not treat the plots as proof of predictive accuracy.

## How to run on Windows, macOS, or Linux
Place `visualize_wine.py` beside `wine_dataset.csv`, keeping the `charts` directory optional (the script creates it).

```bash
python -m pip install -r requirements.txt
python visualize_wine.py
```

All six PNG files will be regenerated inside `charts/`.

## Important notes
- Missing values in the dataset: **0**.
- The data have numeric *measurements*. 
- No causal conclusions are drawn from correlations.
- The dashboard is a downloadable static PNG; no live interactive dashboard is claimed.
- Files are ready for a repository named `CodeAlpha_DataVisualization`; 

# Story Telling with Data

Jupyter notebooks from a data-storytelling course: cleaning a dataset, then learning to visualise and narrate data with Matplotlib, Seaborn and Plotly. The labs are course material (notebook headers credit Prof. Dehghani; the Lab 01 dataset comes from the instructor's course repo, `mdehghani86/StorytellingData`) with my completed hands-on exercises and written interpretations. This is coursework, not an original framework or library.

## Notebooks

| Notebook | What it covers |
|---|---|
| `Lab 01_DataProcessing.ipynb` | Loading a student habits and performance CSV, missing values, duplicates, data types, outliers, feature scaling (Standard/MinMax/Robust) and selection (variance threshold, correlation), exporting the cleaned data |
| `Lab 02_Intro_Matplotlib!.ipynb` | Matplotlib basics: first plot, line charts, bar and horizontal bar charts, saving figures as PNG/PDF |
| `Lab_03_Grammar_Graphics.ipynb` | Visual encoding principles, multi-variable scatter plots, histograms with statistical overlays, subplots and a 4-panel dashboard, colour theory (Seaborn + Matplotlib) |
| `Lab_04_narrative_structures.ipynb` | Narrative structure in charts: three-act story, inverted pyramid, progressive disclosure, annotated before/after story |
| `Lab 07_Plotly_Basics.ipynb` | Interactive Plotly charts: line, animated bar, scatter with hover, time series with range slider, donut chart, correlation heatmap |

`Assignments/Lab 01_DataProcessing.ipynb` is a separate version of the Lab 01 notebook (it differs from the root copy). The repo also has an `assignments` branch.

## Data

- Lab 01 downloads `Lab 1_student_habits_performance.csv` from the instructor's GitHub repo at runtime, so it needs internet access.
- The other labs generate their example data inline (hard-coded lists or NumPy random data).

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn, Plotly, IPython, Jupyter.

## Running

There is no requirements file. Install the libraries and open the notebooks:

```bash
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn plotly
jupyter notebook
```

They should also run in Google Colab.

## Limitations

- No pinned dependencies and no exported chart images; GitHub renders the notebooks but each must be opened to see the charts.
- Labs 05 and 06 are not in the repo.

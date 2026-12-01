# Tumor measurements in the Pymaceuticals mouse study

The study follows the same animals over time. Before comparing drug regimens, I checked whether each mouse had one measurement per time point. One mouse, `g989`, had duplicate time points. Excluding its records left 248 of the original 249 mice.

The [notebook](pymaceuticals_starter.ipynb) compares tumor volume at each animal’s last recorded visit for Capomulin, Ramicane, Infubinol, and Ceftamin. The last visit can occur on a different day for each mouse. There is also a closer look at one Capomulin-treated mouse over time.

For mice that received Capomulin, the correlation between body weight and average tumor volume was about **0.84**. Each mouse contributes one point to that calculation.

To reproduce the analysis, open the notebook from the repository root in Jupyter with pandas, NumPy, SciPy, and Matplotlib. It reads the [mouse metadata](data/Mouse_metadata.csv) and [study measurements](data/Study_results.csv) from the included data folder.

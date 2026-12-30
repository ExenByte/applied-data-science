# Applied Data Science & AI Engineering

**2027 learning portfolio · Python · Statistics · Machine Learning · AI Engineering**

This repository documents my independent learning journey, one notebook at a time. Each completed phase contains practical exercises, implementations, visualizations, and my interpretation of the results. It is a record of what I am learning and applying, rather than a collection of lecture notes.

## Learning portfolio

| Phase | Focus | Notebook | Status |
| :--- | :--- | :--- | :--- |
| 00 | Applied Statistics | [View notebook](phase-00-applied-statistics/Applied%20Statistics.ipynb) | Completed |

Additional phases will be added as I complete them.

## Phase 00 — Applied Statistics

The first notebook brings together seven practical lessons:

| Lesson | Concept | Practical application |
| :---: | :--- | :--- |
| 01 | Mean, median & outliers | Compare location statistics before and after an extreme value |
| 02 | Variance & standard deviation | Compare samples with identical means but different spreads |
| 03 | Percentiles & boxplots | Identify and interpret potential outliers |
| 04 | Correlation & causation | Examine how an extreme salary affects Pearson correlation |
| 05 | Normal curves & z-scores | Compare empirical and normal-model tail probabilities |
| 06 | Sampling & the CLT | Compare repeated sample means for n = 5 and n = 50 |
| 07 | Exploratory data analysis | Analyze delivery times, visualize relationships, and discuss sampling limitations |

### Final exercise: Delivery-order analysis

The final lesson applies descriptive statistics and visualization to a **synthetic dataset of 60 delivery orders**. The scenario represents one Riyadh branch during weekday evening shifts; it is illustrative, not a real record of deliveries.

| Metric | Result |
| :--- | ---: |
| Mean delivery time | 28.80 min |
| Median delivery time | 26.50 min |
| Sample standard deviation | 14.41 min |
| Interquartile range | 20.00 min |

The notebook also examines how delivery distance relates to delivery time and why a narrow sample cannot represent all delivery orders across Riyadh.

## Explore or run locally

- [Applied Statistics.ipynb](phase-00-applied-statistics/Applied%20Statistics.ipynb) — original notebook with its saved outputs and figures.
- [delivery_orders.csv](phase-00-applied-statistics/delivery_orders.csv) — synthetic practice dataset used in Lesson 7.

The notebook was authored with Python 3.12.8. To run it locally, install Jupyter and the following packages in a virtual environment:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
```

Open the notebook from its phase directory so the relative CSV path resolves. The sampling exercises use random draws, so their numerical results and plots can vary between runs.

---

**Abdulaziz Alsalmah** · Data Science student  

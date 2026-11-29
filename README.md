# Patient Treatment in Emergency Department – Process Mining

## Project Overview

This project analyzes the **Patient Treatment in Emergency
Department** dataset using process mining techniques.

The main objective is to explore the event log, identify
bottlenecks in patient flow, investigate anomalous cases,
and discover process models describing how patients are
treated in the Emergency Department.

The analysis focuses on temporal performance indicators,
including case duration, activity duration and waiting
times, to investigate potential organizational delays,
clinically justified delays and critical points within
the process.

The methodology is organized into several phases:

- Data Cleaning and Preprocessing
- Case Segmentation
- Performance Measurement
- Bottleneck and Outlier Analysis
- Variant Analysis
- Process Discovery
- Process Model Evaluation

## Software Tools and Technologies

The analysis was conducted using *Python* as the main
programming language and *Jupyter Notebook* as the
development environment.

The following open-source libraries were used:

- *Pandas*: data manipulation, cleaning, filtering,
  event log preprocessing and performance measurement.

- *NumPy*: numerical computations, mathematical
  operations and statistical analysis.

- *PM4Py*: event log management, variant analysis,
  process discovery and process model evaluation
  through fitness, precision, generalization and
  simplicity metrics.

- *Matplotlib*: creation and customization of
  graphical representations of the analytical results.

- *Seaborn*: statistical data visualization,
  distribution analysis, boxplots and outlier analysis.

- *SciPy*: statistical hypothesis testing, including
  the Kruskal–Wallis test and the Mann–Whitney U test.


## Project Structure

| Notebook | Description |
|---|---|
| 1-Cleaning.ipynb | Data exploration, cleaning and preprocessing |
| 2-Segmentation.ipynb | Case segmentation and outlier analysis |
| 3-PerformanceMeasurment.ipynb | Temporal performance, diagnostic impact, bottlenecks and return analysis |
| 4-Variant-Analysis.ipynb | Process variants and pathway performance |
| 5-6-ProcessDiscovery.ipynb | Process discovery, conformance checking and model evaluation |



## Dataset Availability

Due to data access and confidentiality restrictions,
the original dataset cannot be publicly shared.

This repository is intended to illustrate the analytical
workflow, methodological approach and process mining
techniques that can be applied to healthcare event logs.

Although the original dataset is not included, the
provided notebooks serve as a methodological reference
for similar process mining analyses in healthcare.

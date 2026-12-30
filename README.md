# MSstats DIA Proteomics Practice

A learning project using the example DIA dataset (`DIARawData`) that comes with the MSstats package in R.

## Data

The example contains 2 proteins measured in two conditions (Strep 0% and Strep 10%), with 2 biological replicates in each.

## Steps

1. Loaded the example data
2. Processed and normalised it with `dataProcess`
3. Compared the two conditions with `groupComparison`
4. Filtered for significant proteins (adjusted p-value < 0.05)
5. Made a volcano plot

## Results

| Protein | log2 fold change (0% vs 10%) | Adjusted p-value |
|---|---|---|
| FabG | 1.27 | 0.15 |
| RNA helicase exp9 | -0.62 | 0.19 |

Neither protein was significantly different. With only 2 proteins and 2 replicates per condition, this is a practice of the workflow, not a biological finding.

## Tools

R, Bioconductor, MSstats, Google Colab

## File

`MSstats_DIA_analysis.ipynb`

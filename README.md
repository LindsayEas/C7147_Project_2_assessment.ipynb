## **TCGA Cancer Genomics Analysis - TOP2A & TP53 in PAAD**

This program analyses whether *TOP2A* expression (DNA topoisomerase II alpha) responds to loss/mutation of the tumour suppressor *TP53* in Pancreatic Adenocarcinoma (PAAD) using TCGA (The Cancer Genome Atlas) datasets.

### **How to run the program**

1. Open the project in Google Colab.
2. Run the setup code cells to download the necessary datasets ('expression_TOP2A_PAAD.csv', 'expression_example.csv').
3. Run the notebook cells in order to define the functions and perform the analysis.

### **Inputs & Outputs**

**Inputs**
 - 'expression_TOP2A_PAAD.csv', a cleaned expression profile dataset.
 - 'expression_example.csv', a reference dataset (CDKN1A in BRCA) for validation tests.

**Outputs**

A Landscape DataFrame: Expression-level rankings across 12 cancer types.
Statistical Comparisons: Mann-Whitney U test results analysing median differences between tumour vs normal, and TP53-MUT vs TP53-WT tumour.
Visualisation Figure: A combined Boxplot + Scatter (with Jitter) chart visualising distribution details across the cohorts.

### **Code Design Decisions**

1. Robust Statistics: A non-parametric Mann-Whitney U rank test was used instead of standard t-tests because tumour expression profiles are highly skewed and contain outliers that break normality assumptions.
2. Unified Codebase (compare_groups): A structured single polymorph-style comparison function was used to run tests for both tumour-vs-normal and mutant-vs-wildtype subsets. This decision was made to avoid redundant code duplication.
3. Clear Visualisations: The standard boxplots created were layered with semi-transparent jittered scatter points to expose sample density patterns that are otherwise masked by simple box summary geometries.

### **Testing Summary**

The functions were tested systematically against a reference dataset containing CDKN1A expression values in BRCA to ensure computational accuracy.
1. Landscape Generation Validation: The expression_landscape function successfully compiled and returned a sorted Pandas DataFrame containing exactly 12 unique cancer types, correctly identifying PAAD as having the highest median expression in the reference dataset while successfully excluding the non-tumour control samples.
2. Group Comparison Accuracy: The compare_groups function passed all quantitative verification assertions, verifying that the sample sizes, median differences, and Mann-Whitney U test significance indicators matched the expected results for both the control tissue comparisons and the TP53 mutant-vs-wildtype subsets.
3. Visualisation Quality Assessment: The plotting framework successfully output a single-axis Matplotlib figure with exactly three distinct category columns, applied correctly labelled log2-transformed scales, and appended the target gene name directly to the title.
4. Pipeline End-to-End Test: The overall execution wrapper (run_analysis) evaluated the reference dataset correctly, successfully outputting a standardised final verdict classification of "down" as expected for CDKN1A expression under TP53 functional loss.

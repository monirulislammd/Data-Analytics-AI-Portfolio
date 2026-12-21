# MAI101 - Assignment 4: Student Segmentation Using Clustering

**Seneca Polytechnic | Fall 2026**

## Assignment Overview

Apply unsupervised machine learning techniques to identify groups of students with similar characteristics at a private business college in California. The objective is to explore student profiles using clustering methods based on information available before students begin their programs.

## Dataset Description

The dataset contains student-level information covering program details, admission test results, student background, academic progress, and graduation outcomes.

The variables include:

- **Program and admission information:** `PROGRAM`, `DURATION`, `STATUS`, `GENDER`, and entrance language, math, and aptitude test percentiles.
- **Entry and student background:** `TRANSFER_IN` and `MATURE`.
- **Academic progress:** `TOTALSEMESTERS`, `PROBATIONTERMS`, `MAXGAP`, `BUS101 Grade`, and `MAT101 Grade`.
- **Academic outcomes:** `FINISHED`, `OVERALL AVERAGE Grade`, and `HASGRADUATED`.

**Clustering features:** Only characteristics known before students start their programs are used: variables from `PROGRAM` through `TRANSFER_IN`, inclusive, and `MATURE`.

## Assignment Requirements

### 1. Data Preparation
- Prepare the selected features appropriately for clustering.
- Use the same prepared dataset for all three clustering methods.

### 2. K-Means Clustering
- Test cluster numbers from 2 to 12.
- Evaluate cluster quality using silhouette scores and plot the results.
- Identify the best-performing value of k.
- Use four clusters to report cluster sizes and centroids, visualize feature profiles, and characterize each group.

### 3. Hierarchical Clustering
- Apply agglomerative clustering and generate a dendrogram.
- Using four clusters, report silhouette score and cluster sizes.
- Compare the results with K-means clustering using an appropriate agreement measure.

### 4. Gaussian Mixture Model (GMM)
- Test component numbers from 2 to 12 and evaluate model fit using an appropriate criterion.
- Plot the evaluation results.
- Using four components, report component sizes and examine membership probabilities.
- Explain the limitations of GMM for this dataset.

### 5. Evaluation and Comparison
- Compare the clustering methods and discuss their results, similarities, and differences.
- Characterize the main student groups based on their distinguishing features.

## Submission Requirements

- Jupyter Notebook (`.ipynb`) containing integrated explanations, code, and outputs.
- PDF version of the notebook.

## Skills Demonstrated

Data preparation, unsupervised learning, K-means clustering, hierarchical clustering, Gaussian mixture models, silhouette analysis, cluster evaluation, dimensionality reduction or visualization, and student segmentation.

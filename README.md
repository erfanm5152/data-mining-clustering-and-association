# Clustering and Association Rules

Data Mining coursework covering K-means, DBSCAN, PCA, and Apriori in Python. The original [Jupyter notebook](clustering-and-association.ipynb) keeps the analysis cells and their saved coursework output.

Open the notebook in JupyterLab or Colab. The first cells list the Python dependencies and load the exercise data. Supply those datasets in the notebook's working directory to rerun the corresponding experiments.

## Recorded results

The country-data exercise compares K-means and DBSCAN on the original features and on two principal components. The notebook includes the saved clustering plots and similarity matrices for both representations.

In the 20-transaction grocery example, Apriori found two rules with 20% support and 80% confidence.

| Rule | Support | Confidence | Lift |
| --- | ---: | ---: | ---: |
| Milk → bread | 20% | 80% | 1.23 |
| Maggi → tea | 20% | 80% | 2.29 |

In the separate 9,835-transaction example, the highest-support three-item set shown in the notebook contained whole milk, other vegetables, and root vegetables, with 2.32% support.

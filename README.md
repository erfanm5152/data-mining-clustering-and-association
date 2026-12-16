# Clustering and Association Rules

Data Mining coursework from Amirkabir University of Technology. The notebook implements and compares country clustering methods, then mines frequent grocery itemsets and association rules. The saved outputs include the clustering plots, similarity matrices and rule tables. [Coursework notebook](clustering-and-association.ipynb)

## Run the notebook

Open the notebook in JupyterLab or Colab and run the sections in order. Install the packages in its import cells and place the relevant CSV files in the notebook's working directory.

| Workflow | Input file | Output to inspect |
| --- | --- | --- |
| Country clustering | `Country-data.csv` | Elbow curves, sorted similarity matrices and DBSCAN plots |
| Small grocery exercise | `GroceryStoreDataSet.csv` | Association rules with support, confidence and lift |
| Larger grocery exercise | `Grocery Products Purchase.csv` | Frequent itemsets across 9,835 transactions |

## Dataset sources

| Notebook input | Dataset and access |
| --- | --- |
| `Country-data.csv` | The HELP International country-indicator table used for clustering. The course version contains 167 countries with nine numeric indicators. [Country-data distribution](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data) · [Dataset documentation](https://search.r-project.org/CRAN/refmans/FPDclustering/html/Country_data.html) |
| `GroceryStoreDataSet.csv` | The 20-basket teaching example. The linked copy has one column per common item position and spells `SUGAR` differently from the course file. To use it with the notebook, discard empty fields and write each basket as one quoted, comma-separated field without a header. [Public reference copy in wide CSV format](https://raw.githubusercontent.com/Prof-Rodrigo-Silva/ScriptR/master/R%20-%20Avan%C3%A7ado%20-%20Data%20Mining/GroceryStoreDataSet.csv) |
| `Grocery Products Purchase.csv` | The course CSV export of the Groceries dataset, with 9,835 transactions and 169 distinct product categories. The notebook reads one transaction per row, with products in separate columns. [Groceries source and citation in arules](https://michael.hahsler.net/arules/reference/Groceries.html) |

## Country clustering

The notebook constructs distance and similarity representations, runs K-means, and repeats the analysis on two PCA components. It compares sorted similarity matrices to see how strongly items within each assignment group resemble one another. The DBSCAN section explores density-based clustering and inspects how the parameters affect the assignments.

![Original elbow curves for the country feature space and its two-component PCA representation](docs/kmeans-elbow.png)

| K-means with Euclidean similarity | K-means with cosine similarity |
| --- | --- |
| ![Saved sorted Euclidean similarity matrices](docs/kmeans-euclidean.png) | ![Saved sorted cosine similarity matrices](docs/kmeans-cosine.png) |

### How to read the clustering figures

The custom K-means loop assigns each country to the nearest centroid in Euclidean distance, then updates each centroid to its assigned group mean. The same algorithm runs on the original indicators and on the two PCA coordinates. To make cluster structure visible, the notebook sorts both axes of each similarity matrix by the corresponding K-means labels. Bright blocks along the diagonal indicate high within-group similarity. A bright off-diagonal block indicates similarity between countries assigned to different groups. Euclidean similarity uses `1 / (1 + distance)`. Cosine similarity measures alignment between feature vectors. Both views display the same assignments for a given feature space.

Read the elbow plots as exploratory summaries. The notebook's archived calculation uses separate randomized K-means runs to get labels and centroids. For a consistent within-cluster SSE comparison, calculate the score from labels and centroids returned by the same fit.

The notebook also records a [DBSCAN projection in the PCA space](docs/dbscan-pca.png). Its illustrated run uses a neighborhood radius of 10,000 and a minimum of five samples. The radius is in the units of the supplied feature space.

## Grocery association rules

The notebook encodes transactions as item indicators, applies Apriori to find frequent sets, and filters the resulting rules by confidence. Support measures how often both sides appear together. Confidence measures how often the right-hand side appears given the left-hand side. Lift compares that confidence with the right-hand side's overall frequency.

![Two rule lift values. Milk to bread has lift 1.23, and Maggi to tea has lift 2.29.](docs/apriori-lift.png)

| Rule on the 20-transaction sample | Support | Confidence | Lift |
| --- | ---: | ---: | ---: |
| Milk → bread | 20% | 80% | 1.23 |
| Maggi → tea | 20% | 80% | 2.29 |

### Worked basket example

| Rule | Baskets with the left item | Baskets with the right item | Baskets with both |
| --- | ---: | ---: | ---: |
| Milk → bread | 5 | 13 | 4 |
| Maggi → tea | 5 | 7 | 4 |

These counts come from the saved support values for 20 baskets. For milk → bread, support is `4/20 = 0.20`, confidence is `4/5 = 0.80`, and lift is `0.80 / (13/20) = 1.23`. Maggi → tea also occurs in four baskets and has the same confidence. Tea appears in seven of 20 baskets, giving the higher lift of `0.80 / (7/20) = 2.29`. Treat these as sample associations.

In the separate 9,835-transaction sample, the highest-support three-item set in the recorded output contains whole milk, other vegetables and root vegetables, with 2.32% support.

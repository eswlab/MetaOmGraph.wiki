# 9 Dimensionality Reduction

Reducing the high dimensions of the features/genes into low dimensions is called dimensionality reduction. MOG reduces the high-dimensional data to 2-D (two-dimensional) data that still maintains most of the information in the original data.

Two types of dimensionality reduction can be performed using MOG:
  1. [Principal component analysis (PCA)](#91-principal-component-analysis-pca)
  2. [t-distributed stochastic neighbor embedding (t-SNE)](#92-t-distributed-stochastic-neighbor-embedding-t-sne)

## 9.1 Principal component analysis (PCA)

PCA is one of the most widely used dimensionality reduction techniques. The principal component analysis can be performed to reduce the dimensions of large data into a smaller one without losing much information. A scatter plot is generated, which visualizes the principal components.
All the [scatter plot](Visualizations#73-scatter-plot) operations can be performed on the PCA scatter plot.

PCA can be performed in MOG with the following steps:
1. ![](../wiki/Images/SampleListNewList1.png)</br> In the ["Sample Metadata Table pane"](Main-MOG-GUI#figure6), select the required rows (each row represents a sample) in a list.
2. ![](../wiki/Images/PCAAnalyzeMenu.png)</br> In the ["Sample Metadata Table pane"](Main-MOG-GUI#figure6) menubar, select the "Analyze" option and choose the "Compute PCA" option to open up the Compute PCA dialog.
3. ![](../wiki/Images/PCASelection.png)</br> The compute PCA dialog has the following options:
   1. **Gene List**: From the ["Gene/Feature list"](Sort_Subset_Transform_Analyze_Reorder#53-feature-lists), select the interested feature list to reduce its dimensions.
   2. **Normalize data (Mean center)**: Select the check box to normalize the data i.e., to adjust each feature to have zero mean.
4. Click Ok to perform and display the PCA scatter plot.

![Figure 19](../wiki/Images/PCA.png)<br></br>
An example PCA scatter plot generated using MOG.

## 9.2 t-distributed stochastic neighbor embedding (t-SNE)


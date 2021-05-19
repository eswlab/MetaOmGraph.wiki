# 7 Visualizations

All visualizations generated in MOG are interactive and the charts and graphs can be manipulated and customized in many ways.

## 7.1 Line Charts

Line charts allow multiple features to be plotted together across all the samples on an X-Y plane. They visualize trends in data across the samples, and make it easy to compare one feature to another. (For example, what are the expression patterns of multiple members of a gene family. Which ones are up-regulated in particular samples. What are their relative levels of expression across the samples.)

To create a line chart:


1. 
   ![](../wiki/Images/selectlinechart.png)
   Select rows to plot from the ["Feature metadata" pane.](). E.g., to get a set of desired genes do a statistical analysis so genes highly correlated to your gene of interest will be at the top of the chart, make a custom list, or filter based on a characteristic of interest.

    **Note**: Selecting too many rows will slow down the performance of MOG for big datasets. E.g., don't try to plot hundreds or thousands of genes at once.

2. 
   ![]()
   CLICK Plot-->Selected Rows-->Line Chart from the menubar at the top of the ["Feature metadata" pane.]() 

3. 
   ![](../wiki/Images/lineChartDisp.png)

A new window containing the line chart appears with:
-   A *display area* containing the line chart plot.
-   A *toolbar* to manipulate the line chart (top of window).
-   A *status bar* that displays status of selected points in the chart (bottom of window).

### 7.1.1 The Line Chart Display Area

![](../wiki/Images/lcdispArea.png)
*Figure 14 line Chart Display Area*

The X-axis represents the samples and the Y-axis represents the value of each feature. Each line is a *series* of connected points that represents an individual feature and its changes in value across all samples. At the bottom is a legend showing the color of line that represent each feature.
SELECT AN AREA holding left-CLICK to zoom the line chart to that area.
HOVER a mouse over data points to reveal the metadata associated with that sample.
CLICK the mouse on a data point to show the metadata for that sample in the ["Sample MetaData tree"]() ([Figure 14]()).
DOUBLE-CLICK the mouse on a line to open a window to change the color of that gene/feature.

### 7.1.2 Line Chart Toolbar
The line chart toolbar ([Figure 15]()) lets a user customize, interact with, and export the chart.
![](../wiki/Images/lctbarpng.png)
*Figure 14 line Chart Display Area*

Toolbar components are:
1. ![](../wiki/Images/document-properties.png) Set properties: Opens a new dialog box to change chart background color, fonts, and axis labels.
2. ![](../wiki/Images/document-save-as.png) Export: Exports the chart as a *.png* file. **Note** The user can enter dimensions of image to determine resolution (e.g. for publication)
3. ![](../wiki/Images/document-print.png) Print: Opens a dialog box to print chart.
4. ![](../wiki/Images/zoomin16.png) +Zoom: Zooms in both axes.
5. ![](../wiki/Images/zoomout16.png) -Zoom: Zooms out both axes.
6. ![](../wiki/Images/system-search.png) Reset Zoom: Fits the entire chart in the display area
7. ![](../wiki/Images/silkshapes.png) Data points: Toggles visible data points.
8. ![](../wiki/Images/legend16.png) Legend: Toggle visible legend.
9. ![](../wiki/Images/popup16.png) Clears any markers in the chart see [7.1.4](#714-Sort-and-Group-Line-Chart)    
10. ![](../wiki/Images/dialog-information.png) Metadata: Displays the metadata from the pane, for selected sample.
11. ![](../wiki/Images/sorticon16.png) Sort/group. Pull-down menu contains many options for sorting and grouping the chart.
12. ![](../wiki/Images/excel16.png) Interactively select and save chart data to .png file.
13. ![](../wiki/Images/slider.png) Adjust slider to change lengths of x-axis labels.
14. Change X-Axis labels: Lists metadata headers and replaces X-Axis label with user-selected header.
15. ![](../wiki/Images/palette16x16.png) Color: Choose a new color scheme for all series.
16. ![](../wiki/Images/spinner.png) Line thickness: Adjust this spinner to alter line thickness.
17. Annotation: Write a custom annotation on the chart.

### 7.1.3 Line Chart Status Bar

![](../wiki/Images/lcStbar.png)
*Figure 16: Line Chart Status Bar.*

The line chart status bar (bottom of chart) displays information about the selected data point in the chart:

1. Series: Shows which feature is currently selected and its key metadata.
2. External web apps: CLICK to search external websites using the name of a selected series.
3. Column: Shows the sample name for the selected point.
4. Y-value: Shows the y value of the selected point.
5. Mark: CLICK to annotated a selected data point with X and Y axis information.

### 7.1.4 Sort and Group Line Chart

Lets the user explore the data by quickly reordering it and grouping it in different ways (see [Figure 17]())

![](../wiki/Images/grpByMD.png)
*Figure 17: Group line chart by metadata.*

-   Default: Sorts the x-axis by the order of the samples in the .mog file.
-   Sample Name: Sorts the x-axis alphabetically by the unique identifiers of the samples.
-   X-axis labels: Sorts the x-axis by the current x-axis labels. X-axis labels can be changed through the [line chart toolbar](#712-line-chart-toolbar) of the line chart toolbar
-   Expression level: Sorts the x-axis by the decreasing order of the series selected from the pull-down menu.
-   Group by Metadata: Groups the chart by categories in the metadata. CLICK the Sort/group button in the [line chart toolbar (#712-line-chart-toolbar) to open the menu and choose \"Group by Metadata\". Different categories may be combined to get   multiple groupings by selecting the \"More\...\" option (see [Figure 17]()).
    **Note:** each time a grouping operation is performed, the groups in  the chart are displayed using markers. The markers remain in the chart unless cleared by the user using the  [line chart toolbar](#712-line-chart-toolbar) or another grouping is chosen. 
-   Group by Query: Groups the samples by selected metadata. CLICK to open the search panel and create a metadata query for grouping.
-   Custom: Groups samples according to user specifications. Custom sorts can be saved for future analyses of the dataset.

## 7.2 Line Chart with Averaged Replicates

A line chart with averaged replicates is a line chart in which the data of replicates is averaged the data before plotting. [Section 5.1]() describes how to specify a **factor** for replicates in the sample metadata.

To create a line chart with averaged replicates:

1. ![](../wiki/Images/rowSelection.png) In the ["Feature metadata" pane.](#The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane) , select rows to plot. **Note**: Selecting too many rows may slow down the performance of MOG.

2. ![](../wiki/Images/selectlinechartavg.png) In the menubar located at the top of the ["Feature metadata" pane.](#The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane), CLICK Plot -->Selected Rows -->Line Chart with Averaged Replicates. Choose \"default grouping\" to average the samples under the default metadata header. To choose a different grouping, CLICK \"Choose grouping\".

3. ![](../wiki/Images/lineChartAVGDisp.png) A line chart with means +- standard deviations of each value for each feature is displayed.

## 7.3 Scatter Plot

A scatter plot visualizes data as the values for one feature in a each of a set of samples v.s. the value for another feature across the same samples. It can reveal relationships between the features. MOG can plot multiple features (pairwise) in a scatter plot.

To create a scatter plot with selected features, perform the following steps:

1. ![](../wiki/Images/rowSelection.png) In the ["Feature metadata" pane.](#The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane), select rows to plot. **Note:** Selecting hundreds of rows will slow down the performance of MOG.

2. ![](../wiki/Images/selectscatter.png) In the menubar at the top of the ["Feature metadata" pane.](#The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane) , CLICK Plot -->Selected Rows --->Scatter Plot.

3. ![](../wiki/Images/splotDisp.png) A new frame containing the scatter plot is displayed. Each color in the scatter plot compares the values for a different pair of features. In this example, the features are genes. The red dots compare the expression values of gene ATMG00640 (X-axis) and gene ATMG00520 (Y-axis) in each sample. The blue dots compare the values of gene ATMG00640 (X-axis) and gene ATMG00650 (Y-axis). The toolbar of the scatter plot is similar to that of the thus a user can interact with the data and metadata in multiple ways.


Box Plot
--------

A box plot helps understand the distribution of the data. MOG can plot
multiple box plots side-by-side, for direct comparisons.

To create a box plot:

![row selection](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/rowSelection.png)

1.  In the ["Feature metadata" pane.](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane) , select rows to plot the in the chart. **Note** Selecting
    too many rows may slow down the performance of MOG.

2.  In the menubar located at the top in the ["Feature metadata" pane.](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane) , CLICK Plot -->Selected
    Rows -->Box Plot.

![selectboxplot](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/selectboxplot.png)

3.  A box plot is displayed in a new frame. The toolbar of box plots is
    similar to that of line chart.

![boxplot_display](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/boxplotDisp.png)

Histogram
---------

The histograms visualize the distribution of values in a dataset for
selected feature(s). MOG can plot histograms for multiple features
side-by-side, which facilitates a direct comparison.

To create a histogram:

![row selection](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/rowSelection.png)

1.  In the ["Feature metadata" pane.](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane), select the rows to the plot. **Note** Selecting too many rows
    may slow down the performance of MOG.

2.  In the menubar at the top in the ["Feature metadata" pane.](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane), CLICK Plot -->Selected Rows-->Histogram.

![selecthistogram](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/selecthist.png)

3.   A histogram is displayed in a new window. In the histogram shown,
    four genes were selected for plotting. Each color represents the
    distribution of a particular gene. Bin size was 100 samples. The
    green gene has a broader distribution and is more highly expressed.
    Although four genes are plotted, the values for one gene (pink) are
    obscured. CLICKing on that particular gene will bring its values to
    the forefront.

The toolbar of the histogram plot is similar to that of the . The number
of bins the data points are grouped in can be changed by CLICKing the
button at the bottom of the window.

![display histogram](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/histDisp.png)

Volcano Plot
------------

The volcano plot is a scatterplot that visualizes the statistical
significance (P-value) that two features are differentially expressed
(on the Y-axis) versus the fold-change between the two features (on the
X-axis) (see Figure 18). The user can select which sets of samples to
compare (e.g., all *leaf* samples versus all *root* samples). Section [Differential Expression Analysis](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis#differential-expression-analysis)
describes how to calculate differential expression (DEA) in MOG .

![An example volcano plot generated using MOG](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/LIHC_DEG_vplot.png)
*Figure 18: An example volcano plot generated using MOG*

Correlation Histogram
---------------------

A correlation histogram visualizes the distribution of correlation
values across a given set of samples(see ). MOG shows the number of
correlations of a given correlation value for pairwise comparisons of
user-selected features.

To plot a correlation histogram:

![ select correlation plot](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/selectcorrhist.png)

1.  In the menubar located at the top in the ["Feature metadata" pane.](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane), CLICK Plot --> Correlation Histogram and choose the column containing correlations to be plotted.

2.  A correlation histogram plot is displayed in a new window. This
    correlation histogram shows the distribution of pairwise Spearman
    correlation values for a user-selected gene compared to all other
    genes. Bin size is 10.
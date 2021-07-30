# 5 Sort, subset, transform, analyze, and reorder the Data

MOG's data-metadata linkage enables it to map each data point in the data file to a vector of metadata terms associated with the samples. Such mapping transforms a two-dimensional data file into a virtually
the multidimensional dataset that can be explored from different perspectives.

MOG links the two data components virtually upon parsing the data and metadata files. This means that manipulating the samples through the metadata table or metadata tree will also affect the feature data. E.g., if a user analyzes a subset of RNA-Seq samples, the Pearson correlation between two genes will change according to their values in that subset.

## 5.1 Choosing the Replicate Column

MOG keeps a variable called \"Replicate column\" which stores a chosen factor (or column), from the sample metadata, by the user. This column is then used in plotting average values (by averaging over the replicates) or for defining blocks for the permutation test. By default, the replicate column is chosen to be the one which is at the topmost level in the hierarchical structure defined by the user (see section [Metadata Table To Tree](Create-Own_Project#1023-the-metadata-table-to-tree-window)). A replicate column could be changed via the [properties panel](Change-Project-Properties-and-MOG-Properties#figure28) .

## 5.2 Transform Data

MOG has options to apply commonly-used transformations to the data.
Apply a data transformation by:
1.  ![](../wiki/Images/DataTransformMenu.png)<br></br>From the "Parent Window Menubar", CLICK "Edit --> Transform Data"
2.  Choose a data transform (e.g. log2). After the transformation is
    applied, all subsequent analysis/visualizations will use the
    transformed data.

## 5.3 Feature Lists

The features in the data file can be arranged into virtual subsets (lists). This allows for easy access to features of interest. For example, from a RNA-Seq dataset of human disease, the user can make a list of all the genes up-regulated in breast cancer.

### 5.3.1 Create a New List

1. ![](../wiki/Images/rowSelection.png)<br></br>From the ["Feature MetaData Table"](Main-MOG-GUI#figure4) select the rows to be included in the list.
(This is just one way to make a list. Lists can also be created from imported texts files, or after statistical analyses (e.g., see [Section 8.2](Differential-Expression-Analysis#82-differential-expression-results-window)))
2. ![](../wiki/Images/createList.png)<br></br>In the List Panel (to left of the ["Feature MetaData Table"](Main-MOG-GUI#figure4)), CLICK the **+** icon ("Create New List").
3. ![](../wiki/Images/CreateNewListPanel.png)<br></br>A "Create New List" panel will be displayed. The table on the right ("In List") displays the features of the new list; the table on the left ("Not In List") displays left-out features. This panel allows a user to add or remove features from the list. Users can search features by CLICKing the "Search" button at top of each table.
Once you're done, CLICK \"Create\".
4. ![](../wiki/Images/enterListName.png)<br></br>Enter a name and CLICK "OK" to save the list.
5. ![](../wiki/Images/listcreateRES.png)<br></br>The new list will be added to the List Panel.

### 5.3.2 Edit a List

1. ![](../wiki/Images/listcreateRES.png)<br></br>In the List Panel ( to left of the ["Feature MetaData Table"](Main-MOG-GUI#figure4)), select the list to be edited.
2. ![](../wiki/Images/editList.png)<br></br>CLICK the "Edit List" Button.
3. ![](../wiki/Images/createNewListPanel.png)<br></br>A "Create New List" panel will be displayed. Using this panel, the list can be edited as describe in Step 3 of creating a new list. After editing the list CLICK OK to save the changes.

### 5.3.3 Delete a List

1. ![](../wiki/Images/listcreateRES.png)<br></br>In the list panel (left of ["Feature MetaData Table"](Main-MOG-GUI#figure4)), select the list to be deleted.
2. ![](../wiki/Images/deleteList.png)<br></br>CLICK the **-** icon ("Delete List") and CLICK "OK" when asked for confirmation.

### 5.3.4 Renaming List

To rename an existing list perform the following steps:
1. ![](../wiki/Images/listcreateRES.png)<br></br>In the list panel located in the left of "[Feature Metadata](Main-MOG-GUI#figure4)" pane, select the list to be renamed (mylist in this example).
2. ![](../wiki/Images/renameList.png)<br></br>CLICK the "Rename List" icon and enter a new name.

## 5.4 Sample Lists

Similar to [feature lists](#53-feature-lists), sample lists can be created which allows to easily filter the sample data. For example, from a RNA-Seq human cancer dataset, the user can make a list of all TCGA/GTEX samples.

### 5.4.1 Create a New List

1. ![](../wiki/Images/SampleListNewList1.png)<br></br>From the ["Sample MetaData Table"](Main-MOG-GUI#figure6) select the rows to be included in the list. (This is just one way to make a list. Lists can also be created from the scatter plot, see [Section 7.3.1](Visualizations#731-Create-or-Export-Sample-Lists))
2. ![](../wiki/Images/SampleListNewList2.png)<br></br>In the List Panel (to left of the ["Sample MetaData Table"](Main-MOG-GUI#figure6)), CLICK the **+** icon ("Create New List").
3. ![](../wiki/Images/SampleListNewList3.png)<br></br>A "Create New List" panel will be displayed. The table on the right ("In List") displays the samples of the new list; the table on the left ("Not In List") displays left-out samples. This panel allows a user to add or remove samples from the list. Users can search samples by CLICKing the "Search" button at top of each table.
Once you're done, CLICK \"Create\".
4. ![](../wiki/Images/SampleListNewList4.png)<br></br>Enter a name and CLICK "OK" to save the list.
5. ![](../wiki/Images/SampleListNewList5.png)<br></br>The new list will be added to the List Panel.

### 5.4.2 Edit a List

1. ![](../wiki/Images/SampleListNewList5.png)<br></br>In the List Panel ( to left of the ["Sample MetaData Table"](Main-MOG-GUI#figure6)), select the list to be edited.
2. ![](../wiki/Images/SampleListEditList2.png)<br></br>CLICK the "Edit List" Button.
3. ![](../wiki/Images/SampleListNewList3.png)<br></br>A "Create New List" panel will be displayed. Using this panel, the list can be edited as describe in Step 3 of creating a new list. After editing the list CLICK OK to save the changes.

### 5.4.3 Delete a List

1. ![](../wiki/Images/SampleListNewList5.png)<br></br>In the list panel (left of ["Sample MetaData Table"](Main-MOG-GUI#figure6)), select the list to be deleted.
2. ![](../wiki/Images/SampleListDeleteList1.png)<br></br>CLICK the **-** icon ("Delete List") and CLICK "OK" when asked for confirmation.

### 5.4.4 Renaming List

To rename an existing list perform the following steps:
1. ![](../wiki/Images/SampleListNewList5.png)<br></br>In the list panel located in the left of "[Sample Metadata](Main-MOG-GUI#figure6)" pane, select the list to be renamed (mylist in this example).
2. ![](../wiki/Images/SampleListRenameList2.png)<br></br>CLICK the "Rename List" icon and enter a new name.

## 5.5 Search or Filter Sample Metadata

The search and filter operations allow the user to choose or exclude samples for analysis or visualization. For example, for a human RNA-Seq project, the user may want to analyze only the samples from liver tissue. The filtered-out samples will be excluded from any subsequent analyses done with MOG; they are not forever gone, a user can include them back in.

### 5.5.1 Search Sample Metadata

MOG allows a user to search the sample metadata using queries constructed via the "Metadata Search" panel [5.5.2](#552-Metadata-Search-Panel). This panel allows a user to interactively create complex search queries by combining simple queries.

To search metadata:
1. ![](../wiki/Images/metadataSearch.png)<br></br>From the ["Sample Metadata Table pane"](Main-MOG-GUI#figure6) or ["Sample Metadata Tree"](Main-MOG-GUI#figure5) pane select "Search" from the menubar.
2. ![](../wiki/Images/MetadataSearchPanel.png)<br></br>A ["Metadata Search"](#figure9) panel will be displayed. Create the search query in the "Metadata Search" panel (see Section [5.4.2](#552-Metadata-Search-Panel)). and press OK.
3. ![](../wiki/Images/MetadataSearchRes.png)<br></br>The search results will be highlighted in the Sample Metadata Table or the Sample Metadata Tree.

### 5.5.2 Metadata Search Panel

<a id = "figure9"></a>

![](../wiki/Images/MetadataSearchPanel.png)<br></br>
*Figure 9: Metadata Search Panel.*

The "Metadata Search" panel allows a user to enter search queries to
search the metadata. It is divided into a query component (left) and a
query construction component (right).

-  "Query" panel<br></br>
![](../wiki/Images/MetadatasearchQryPanel.png)<br></br>
   The "Query" panel shows the saved queries. A query can be saved or removed by CLICKing the icons at the top.
   DOUBLE CLICKing an existing query loads that query to the "Query Construction" panel.

-  "Query Construction" panel<br></br>
![](../wiki/Images/MetadatasearchMainPanel.png)<br></br>
    The "Query Construction" panel is where the query is constructed. Each row represents a single query. Multiple queries could be combined using the top radio buttons which can match all of the queries or match at least one of the query. CLICK the More button to add more search queries and Fewer to remove queries starting from the bottom.
    **TIPS**: Pay attention to whether the "match all", or "match any" button is selected. Don't forget to save the search terms if you wish to use them again or keep a record of them.

### 5.5.3 Filter Samples

Samples in a project can be filtered-out *temporarily*. After filtering,
the MOG Sample Metadata Tree and Sample Metadata Table will display only the included samples. All subsequent analysis will be limited to the included samples.

Sample Filtering can be done in two ways.

#### 5.5.3.1 From Edit Menu

1. ![](../wiki/Images/FilterSampleMenu.png)<br></br>In ["Sample Metadata Table pane"](Main-MOG-GUI#figure5) select "Edit->Filter->By Row" from the Menubar. There are four filter options:
    1. **Filter Selected Rows**: Filters selected rows (samples) in the metadata table. The user can specify to either keep or remove samples from the current filter.
    2. **Filter Last Searched**: The most recently selected samples (highlighted due to the search operation) are shown. The user can specify to either keep or remove samples.
    3. **Advance Filter**: This option will open the ["Advance Sample Filter"](#554-advance-sample-filter-window)" window (described below)from which users can interactively filter samples. **Note** the same ["Advance Sample Filter"](#554-advance-sample-filter-window) window can be accessed from the "Parent window's menubar" by CLICKing "Edit->Manage Samples".
    4. **Reset**: This will reset the filter applied on the metadata and re-include all samples in the project.
2.  Once a filter is applied to sample metadata the sample metadata table and sample metadata tree will reflect those changes.


#### 5.5.3.2 From Sample Lists

1. Select all the rows that needs to be included and [create a sample list](#541-create-a-new-list). Ignore this step if the list is already created.
2. Double CLICK on the sample list to include all the samples in that list and exclude other samples. 

### 5.5.4 Advance Sample Filter Window

The ["Advance Sample Filter Window"](#figure10) allows a user to flexibly manage the samples in the project ([Figure 10](#figure10))

<a id = "figure10"></a>

![](../wiki/Images/AdvanceFilterWindow.png)<br></br>
*Figure 10: Advance Sample Filter Window.*
-  This window contains a top button panel and two panels to display two tables.
-  The **left panel** contains table and a button panel for the currently **included samples** in the project. The buttons "Search Included" will open up a ["Metadata Search" panel](#552-metadata-search-panel) to search in the currently included samples only. The samples could be searched, selected and moved to the excluded table using the "Move selected button" at the top.
-  The **right panel** contains table and a button panel for the currently **excluded samples** in the project. The buttons "Search Excluded" will open up a ["Metadata Search" panel](#552-metadata-search-panel) to search in the currently excluded samples only. The samples could be searched, selected and moved to the excluded table using the "Move selected button" at the top.
-  Once all user-determined samples are moved to the included or excluded sides of the tables, press the "Filter" button at the top button panel to set the included samples.

### 5.5.5 Filter Sample Metadata Columns

Entire Metadata Columns can be filtered out. This doesn't alter the analysis but does pare down the number of metadata columns in the .mog project.

<a id = "figure11"></a>

![](../wiki/Images/FilterMetadataColumn.png)<br></br>
*Figure 11: Metadata Column Filter Window*
1. ![](../wiki/Images/selectlinechartavg.png)<br></br>In ["Sample Metadata Table pane"](Main-MOG-GUI#figure5) select "Edit --> --> By Column" from the menubar. There are
two options:
    1. **Select columns** will open a "Metadata Column Filter" window ([Figure 11](#figure11)). In this window select the columns to remove and press "Done".
        OR
    2. Press **Reset** to remove any the filter applied on the metadata, and include all metadata columns in the project.
2.  Once columns are filtered, the Sample Metadata Table will reflect those changes.
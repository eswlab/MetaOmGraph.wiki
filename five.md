Sort, subset, transform, analyze, and reorder the Data

ort, subset, transform, analyze, and reorder the Data
======================================================

MOG's data-metadata linkage enables it to map each data point in the
data file to a vector of metadata terms associated with the samples.
Such mapping transforms a two-dimensional data file into a virtually
the multidimensional dataset that can be explored from different
perspectives.

MOG links the two data components virtually upon parsing the data and
metadata files. This means that manipulating the samples through the
metadata table or metadata tree will also affect the feature data. E.g.,
if a user analyzes a subset of RNA-Seq samples, the Pearson correlation
between two genes will change according to their values in that subset.

Choosing the Replicate Column
-----------------------------

MOG keeps a variable called \"Replicate column\" which stores a chosen
factor (or column), from the sample metadata, by the user. This column
is then used in plotting average values (by averaging over the
replicates) or for defining blocks for the permutation test. By default,
the replicate column is chosen to be the one which is at the topmost
level in the hierarchical structure defined by the user (see section [Metadata Table To Tree](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Create-Your-Own-Projects#the-import-metadata-window)). A replicate column could be changed via the [properties panel](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Change-Project-Properties-and-MOG-Properties#project-properties) .

Transform Data
--------------

MOG has options to apply commonly-used transformations to the data.
Apply a data transformation by:
![Data TransformMenu](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DataTransformMenu.png)
1.  From the "Parent Window Menubar", CLICK "Edit --> Transform
    Data\"

2.  Choose a data transform (e.g.  log2). After the transformation is
    applied, all subsequent analysis/visualizations will use the
    transformed data.

Feature Lists
-------------

The features in the data file can be arranged into virtual subsets
(lists). This allows for easy access to features of interest. For
example, from a RNA-Seq dataset of human disease, the user can make a
list of all the genes up-regulated in breast cancer.

### Create a New List
![row selection](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/rowSelection.png)
1.  From the ["Feature MetaData Table"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-layout-of-the-feature-metadata-table) select the rows to be included in the list.

    (This is just one way to make a list. Lists can also be created from
    imported texts files, or after statistical analyses )


2.In the List Panel ( to left of the ["Feature MetaData Table"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-layout-of-the-feature-metadata-table)), CLICK the **+** icon (\"Create New List\").

![create list](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/createList.png)

3.  A \"Create New List\" panel will be displayed. The table on the
    right (\"In List\") displays the features of the new list; the table
    on the left (\"Not In List\") displays left-out features. This panel
    allows a user to add or remove features from the list. Users can
    search features by CLICKing the \"Search\" button at top of each
    table.

    Once you're done, CLICK \"Create\".

![create_list panel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/CreateNewListPanel.png)

4.  Enter a name and CLICK \"OK\" to save the list.

![enter new list](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/enterListName.png)

5.  The new list will be added to the List Panel.

![newly created list panel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/listcreateRES.png)

### Edit a List

1.  In the List Panel ( to left of the ["Feature MetaData Table"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-layout-of-the-feature-metadata-table) ), select the list to be edited.

![newly created list panel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/listcreateRES.png)


2.  CLICK the \"Edit List\" Button.

![edit_list](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/editList.png)

3.  A \"Create New List\" panel will be displayed. Using this panel, the
    list can be edited as describe in Step of creating a new list. After editing the list CLICK OK to save the changes.

### Delete a List

1.  In the list panel (left of ["Feature MetaData Table"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-layout-of-the-feature-metadata-table) ), select the list to be deleted.

![newly created list panel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/listcreateRES.png)

2.  CLICK the **-** icon (\"Delete List\") and CLICK \"OK\" when asked
    for confirmation.

![delete list](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/deleteList.png)

### Renaming List

To rename an existing list perform the following steps:


![list panel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/listcreateRES.png)
1.  In the list panel located in the left of , select the list to be
    renamed (mylist in this example).

2.  CLICK the \"Rename List\" icon and enter a new name.

![Rename List](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/renameList.png)

Search or Filter Sample Metadata 
--------------------------------

The search and filter operations allow the user to choose or exclude
samples for analysis or visualization. For example, for a human RNA-Seq
project, the user may want to analyze only the samples from liver
tissue. The filtered-out samples will be excluded from any subsequent
analyses done with MOG; they are not forever gone, a user can include
them back in.

### Search Sample Metadata

MOG allows a user to search the sample metadata using queries
constructed via the "Metadata Search"
panel[5.4.2](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort%2C-subset%2C-transform%2C-analyze%2C-and-reorder-the-Data/_edit#metadata-search-panel) . This panel allows a user to interactively
create complex search queries by combining simple queries.

To search metadata:


1.  From the ["Sample Metadata Table pane"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-table) or ["Sample Metadata Tree"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-tree-pane) pane select \"Search\" from the menubar.

![Metadata_Search](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/metadataSearch.png)



2.  A will be displayed. Create the search query in the \"Metadata
    Search\" panel (see Section
    [5.4.2](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort%2C-subset%2C-transform%2C-analyze%2C-and-reorder-the-Data/_edit#metadata-search-panel)). and press OK.

![metadataSearchPanel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/MetadataSearchPanel.png)

3.  The search results will be highlighted in the Sample Metadata Table
    or the Sample Metadata Tree.

![metadataSearchRes](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/MetadataSearchRes.png)

### Metadata Search Panel

![metadataSearchPanel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/MetadataSearchPanel.png)

*Figure 9: Metadata Search Panel.*

The \"Metadata Search\" panel allows a user to enter search queries to
search the metadata. It is divided into a query component (left) and a
query construction component (right).

-   "Query" panel

![metadataSearchQryPanel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/MetadatasearchQryPanel.png)

    The "Query" panel shows the saved queries. A query can be saved or
    removed by CLICKing the icons at the top. DOUBLE CLICKing an
    existing query loads that query to the "Query Construction" panel.

-   "Query Construction" panel

![MetadatasearchMainPanel](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/MetadatasearchMainPanel.png)

    The "Query Construction" panel is where the query is constructed.
    Each row represents a single query. Multiple queries could be
    combined using the top radio buttons which can match all of the
    queries or match at least one of the query. CLICK the More button to
    add more search queries and Fewer to remove queries starting from
    the bottom.

    **TIPS**: Pay attention to whether the \"match all\", or \"match
    any\" button is selected. Don't forget to save the search terms if
    you wish to use them again or keep a record of them.

### Filter Samples

Samples in a project can be filtered-out *temporarily*. After filtering,
the MOG Sample Metadata Tree and Sample Metadata Table will display only
the included samples. All subsequent analysis will be limited to the
included samples.

To filter samples:

![FilterSampleMenu](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/FilterSampleMenu.png)

1.  In ["Sample Metadata Table pane"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-table) select "Edit$->$ Filter $->$ By Row" from the Menubar. There
    are four filter options:

    1.  **Filter Selected Rows**: Filters selected rows (samples) in the
        metadata table. The user can specify to either keep or remove
        samples from the current filter.

    2.  **Filter Last Searched**: The most recently selected samples
        (highlighted due to the search operation) are shown. The user
        can specify to either keep or remove samples.

    3.  **Advance Filter**: This option will open the (described
        below)from which users can interactively filter samples.
        **Note** the same can be accessed from the "Parent window's
        menubar" by CLICKing "Edit $->$ Manage Samples".

    4.  **Reset**: This will reset the filter applied on the metadata
        and re-include all samples in the project.

2.  Once a filter is applied to sample metadata the sample metadata
    table and sample metadata tree will reflect those changes.

### Advance Sample Filter Window

The "Advance Sample Filter Window" allows a user to flexibly manage the samples in the project

![Advance Sample Filter Window.
](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/AdvanceFilterWindow.png)

*Figure 10: Advance Sample Filter Window.*

-   This window contains a top button panel and two panels to display
    two tables.

-   The **left panel** contains table and a button panel for the
    currently **included samples** in the project. The buttons "Search
    Included" will open up a ["Metadata Search" panel](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#metadata-search-panel) to search in the currently included
    samples only. The samples could be searched, selected and moved to
    the excluded table using the "Move selected button" at the top.

-   The **right panel** contains table and a button panel for the
    currently **excluded samples** in the project. The buttons "Search
    Excluded" will open up a ["Metadata Search" panel](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#metadata-search-panel) to search in the currently excluded
    samples only. The samples could be searched, selected and moved to
    the excluded table using the "Move selected button" at the top.

-   Once all user-determined samples are moved to the included or
    excluded sides of the tables, press the "Filter" button at the top
    button panel to set the included samples.

### Filter Sample Metadata Columns

Entire Metadata Columns can be filtered out. This doesn't alter the
analysis but does pare down the number of metadata columns in the .mog
project.

![Metadata Column Filter Window.
](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/FilterMetadataColumn.png)

*Figure 11: Metadata Column Filter Window*

![selectlinechartavg](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/selectlinechartavg.png)

1.  In ["Sample Metadata Table pane"](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI:-Window-to-Data-Analysis#the-sample-metadata-table) select "Edit --> By Column" from the menubar. There are
    two options:

    1.  **Select columns** will open a "Metadata Column Filter" window
        (Figure 11). In this window select the columns
        to remove and press "Done".

        OR

    2.  Press **Reset** to remove any the filter applied on the
        metadata, and include all metadata columns in the project.

2.  Once columns are filtered, the Sample Metadata Table will reflect
    those changes.
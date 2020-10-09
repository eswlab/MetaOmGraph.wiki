The Main MOG GUI: Window to Data Analysis
==========================================

![MOG main window. ](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/mainMOG2.png)

Click on an existing .**mog** project; MOG will import the data and
metadata and create a new **.mog** project. The will be visible [Main MetaOmGraph" window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/The-Main-MOG-GUI%3A-Window-to-Data-Analysis/_edit#the-layout-of-the-feature-metadata-table) that displays the
data and feature metadata. Above the main window is a menu bar. (In MAC,
this menu bar is at the top left, and not attached to the main window.)
The is the place to access all the data. From it, you can perform
analyses, and create visualizations. It contains three panes:

**Feature Metadata** :   Displays each [feature metadata columns](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Create-Your-Own-Projects#create-your-own-projects) from the data file. The user can select or search the features based on their metadata.

**Sample Metadata Tree**:  Displays the metadata describing each sample in a tree format. It
    allows a user to search or filter samples based on sample metadata.

**Sample Metadata Table**:   Displays the sample metadata in a table format. It allows a user to
    search or filter the samples based on their metadata. It includes options to analyze or plot metadata. The user can export the
    metadata in a text format or XML format.

### The layout of the \"Feature Metadata\" Table


The "feature Metadata" pane in the "Main MetaOmGraph" window lets a user search or select features (genes in this
example), and make feature lists (leaf DWN and leaf UP in this example).

**Feature Metadata Table** :  Displays the [unique ID for each feature ](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Create-Your-Own-Projects#input-format)(required) and [metadata about each feature](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Create-Your-Own-Projects#input-format) (optional). Users can use select or
    search features of interest in the table based on its metadata;
    these features can be analyzed or visualized.

![Feature Metadata pane. The first column, ProbeName, contains the
unique feature IDs.](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/FMD2.png)

*Figure 4: Feature Metadata pane. The ﬁrst column, ProbeName, contains the unique feature IDs*

**Menubar**:   The menubar directly above the \"Feature Metadata\" table provides options to screen features, analyze the data, visualize the data,
    save and search. Options are:

 ![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/chart_line.png) 1. Plot: Reveals options to visualize the feature data across the
        samples.

 ![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/accessories-calculator.png) 2. Statistical analysis: Reveals options to determine coexpression or cluster the features based on their numerical values across the samples.

![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/excel16.png) 3. Export: Exports the metadata displayed in the feature metadata table to a .txt file. *Note* if a sublist has been selected (see
        List Panel), then only the metadata of the features in that
        sub-list will be exported.

Filter: Type into the *textfield* to filter the Feature Metadata
        Table, retaining only those rows that match user-input text .

**List Panel** The List Panel (far left) contains user-created lists for the
        project. A list is a collection of features; in this example,
        one list contains those genes that are downregulated in leaf
        compared to pollen (leafDWN). Lists can be added, edited,
        merged, named and saved.

![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/list-add.png) 1. Opens the \"Create New List\" dialog, through which a new list
        can be created (see [feature List](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#feature-lists)).

 ![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/accessories-text-editor.png) 2.Opens a user-selected list within the \"Create New List\" dialog
        and enables the user to edit the list.

 ![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/textfield_rename.png) 3. Allows a user to rename a selected list (ends up far more useful
        than one might anticipate).

 ![](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/list-remove.png) 4. Deletes the list that the user has selected.

*The lists can be manipulated in more complex ways (see [feature List](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#feature-lists) )*.

### The "Sample MetaData Tree" pane

**Menubar** :   The upper bar is a menubar containing the options:

1. File: Exports the sample metadata as an XML file

2. Search: Opens a search dialog, from which the user can search
        the metadata using multiple queries. The matching results are
        highlighted.

3. Edit: Shows the search dialog. This allows the user to filter
        metadata based on queries. The filtered metadata could be
        reversed. See( [section 5.3](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#renaming-list)) for details.

![Sample Metadata Tree pane. ](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/SampMDTree2.png)
*Figure 5: Sample Metadata Tree pane*

**Tree panel**:   The left panel is a hierarchical representation of the sample
    metadata. Any node selected in the tree updates the content in the
    table at the right.

**Table panel**:   When a node is selected in the left panel, the table shows the
    metadata for the selected node and all its child nodes.

### The Sample MetaData Table

![Sample Metadata Table pane.](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/SampMDTab.png)
*Figure 6: Sample Metadata Table pane.*


**Menubar**:   The menubar contains the options:

  1.File: Export options for the metadata tables as .tsv file.

  2. Analyze: Analyze the data (sample-wise) in the .mog project. See [Sample Correlations](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Coexpression-Analysis#correlation-between-samples)
        .
  3. View: Plot the data (rows v columns). See [Visualizations](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Visualizations#visualizations) 

  4. Search: Opens the search dialog. The user can search the
        metadata using multiple queries; MOG highlights the matched
        results. See [metadata search](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#search-or-filter-sample-metadata).

  5. Edit: Contains options for filtering and removing metadata. This
        allows the user to filter metadata based on text queries. (The
        metadata filter can be reversed). See for [metadata search](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Sort,-subset,-transform,-analyze,-and-reorder-the-Data#search-or-filter-sample-metadata) details.

  6. Help: Opens the help page.

**Table panel**:   The sample metadata is displayed in a table in the "sample Metadata Table" image. This table
    shows the metadata for the samples currently included in the
    project. Individual rows from this table could be selected using the
    mouse. The table columns could be sorted by clicking the header of
    each column.

Save a current project
----------------------

At any point, the current project can be saved. Once a project is saved,
the user can directly open this project and can share it with others.
Saving a project saves all the lists and analysis done with the project.
MOG projects are saved with a *.mog* extension.

To save a project:

![Save Project](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/saveProj.png)

1.  CLICK \"File\" in the \"parent window\"

2.  CLICK \"Save\" to save the project. (If saving a new project or
    renaming an existing project, CLICK \"Save As\" and name the
    project.)

**Note:** MOG asks a user to save the project if s/he tries to exit MOG
with unsaved changes in the project. When a project is saved MOG
remembers the location of the data and metadata files, and other
configurations used when creating the project, and thus can re-open the
files exactly as created.

Open an existing project
------------------------

When starting MOG, any existing project can be opened from the "Welcome Dialog" shown down bellow &#8595; .
The right section in the shows a list of recently opened projects. Any
project can be clicked and opened. If the project you want is not
listed, CLICK on the \"Open another project\" option in the , browse for
the project, and open it.

![MOG welcome dialog with a list of recent
projects.](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/1welcome.png)

*MOG welcome dialog with a list of recent projects.*

When *already* using MOG, to close the current project and open another
existing project:

1.  CLICK \"File\" in the \"parent window\" (see Figure
    [8]).

2.  CLICK \"Open Project\". A file-chooser dialog will appear. Locate
    the required *.mog* and CLICK \"Open\". *OR*

3.  For recently-used projects, CLICK \"Recent Project\" (see Figure
    [8]). A
    file-list will appear. Select the *.mog* project you want.


[8]: (https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/openprojInMOG.png)  "Figure 8: Click on Open Project or Recent Project to open a new project."

![ Figure 8: Click on Open Project or Recent Project to open a new project.](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/openprojInMOG.png)

*Figure 8: Click on Open Project or Recent Project to open a new project*

### Troubleshooting opening projects

If MOG fails to open an existing ***.mog*** project, please check the
following:

-   Make sure that the **data** and **metadata** files used to create
    the project are the same folder (directory) as the ***.mog*** file.
    If the files have been moved, MOG will ask the user to locate the
    files.

-   Make sure that the **data** and **metadata** files have not changed 
    since the saving of the project. For example, changing the columns
    in the either of these files can cause parsing errors, and require
    making a new project.

-   Make sure the ***.mog*** project file hasn't been modified by any
    program other than MOG.

-   If sharing a MOG project with another user, make sure to share the
    **data**, **metadata** and *.**mog*** files in a single folder. To
    open a shared project, keep these three files in a common folder.

-   Make sure the ***.mog*** file is compatible with the version of MOG
    being used to open it. All MOG projects created using version 1.5.5
    or earlier are not compatible with MOG version 1.6.1 and later.

If this information doesn't resolve the issue then please contact the
developers of MOG for assistance.

This automatically opens the New Filter wizard with Region from the Volcanoes data table (table 1) listed as the Column.

![](img/caa880643b9b1d677e94baf955919bde_135_0.png)

![](img/caa880643b9b1d677e94baf955919bde_135_1.png)

Click the down-arrow next to the **Value** box to open a window where you can display all possible values for Region. Click **Get Values**.

![](img/caa880643b9b1d677e94baf955919bde_135_2.png)

![](img/caa880643b9b1d677e94baf955919bde_135_3.png)

The values for Region are coded, and the code for Europe is Eu. Click the value **Eu** in the list of column values.

![](img/caa880643b9b1d677e94baf955919bde_135_4.png)

![](img/caa880643b9b1d677e94baf955919bde_135_5.png)

After you select Eu from the list of values, the window will close and Eu will appear in the box next to Value in the New Filter wizard.

Click Next.

### Choosing an Operator

In this example, you want all the volcanoes whose region equals Eu, so you use the **Equal to** operator. The **Equal to** operator is the default operator, so you didn’t need to change it. But you can change it if you want. To choose a different operator, click the down-arrow in the **Operator** box, and choose from the list. For example, if you wanted all volcanoes in North and South America, you would use the **In a list** operator. The **In a list** operator selects all rows in a table whose values for the column are contained in the specified list.

The final window of the New Filter wizard shows a summary of the filter you just created.

![](img/caa880643b9b1d677e94baf955919bde_137_0.png)

![](img/caa880643b9b1d677e94baf955919bde_137_1.png)

Click Finish to complete the filter condition and return to the Query Builder.

Now the filter appears on the Filter Data tab of the Query Builder window.

![](img/caa880643b9b1d677e94baf955919bde_138_0.png)

![](img/caa880643b9b1d677e94baf955919bde_138_1.png)

Click Run to see the results of this change to the query.

## Tutorial D

![](img/caa880643b9b1d677e94baf955919bde_138_2.png)

When SAS Enterprise Guide asks if you would like to replace the results from the previous run, click Yes.

Look at the resulting data table and note that only the tours of volcanoes in Europe appear in the data table.

| Volcano | Country | Region | Height | Activity | Departs | Days | Price |
|---|---|---|---|---|---|---|---|
| Etna | Italy | Eu | 3350 | Active | Catania | 7 | $1,075 |
| Vesuvius | Italy | Eu | 1281 | Active | Rome | 6 | $985 |

### Selecting which rows to keep

Suppose the Fire and Ice Tours company wants to expand the number of tours that it offers in Europe. The company wants to include in the list all the volcanoes in Europe, not just volcanoes that currently have tours. In SAS Enterprise Guide, the default action of a join is to include only the rows that appear in both tables. To change this default action, you need to change the type of join.

To reopen the query, right-click the Query Builder icon in the Project Tree or Process Flow and select Modify Query Builder or simply click Modify Task on the workspace toolbar for the query result.

![](img/caa880643b9b1d677e94baf955919bde_139_0.png)

![](img/caa880643b9b1d677e94baf955919bde_139_1.png)

Click Join Tables to open the Tables and Joins window.

In the Tables and Joins window, notice the diagram icon with the equal sign (=) above it on the line connecting the two tables. Right-click this join indicator and select **Properties** from the pop-up list.

### Tables and Joins Window

- ✓ Right-click join indicator
- ✓ Select Properties

![](img/caa880643b9b1d677e94baf955919bde_140_0.png)

This opens the Join Properties window. There are several types of joins listed under Join type. Each type of join has its own diagram using overlapping circles. For the **Matching rows only given a condition (Inner Join)** type of join, only the intersection of the two circles is filled with black.

![](img/caa880643b9b1d677e94baf955919bde_141_0.png)

For this join, you want all the rows from each data table, even if there is no match. So, select **All rows from both tables given a condition (Full Outer Join)**.

![](img/caa880643b9b1d677e94baf955919bde_142_0.png)

![](img/caa880643b9b1d677e94baf955919bde_142_1.png)

![](img/caa880643b9b1d677e94baf955919bde_142_2.png)

Notice that the join symbol has changed so that now both circles are completely filled with black. Click **OK**.

The join indicator in the Tables and Joins window has changed to reflect the type of join you just selected.

### Tables and Joins Window

- ✓ Click Close

![](img/caa880643b9b1d677e94baf955919bde_143_0.png)

Click Close to return to the Query Builder window.

### Query Builder Window

- ✓ Click Run

In the Query Builder window, click Run to see the results.

### Replace Results?

- ✓ Click Yes

Click Yes when SAS Enterprise Guide asks if you would like to replace the previous results.

Look at the resulting data table in the workspace. Now the data include all the volcanoes in Europe, even if they don't have tours. Notice that all the columns from the Tours data table (Departs, Days, and Price) have missing values for the volcanoes for which there are no tours. Because all the volcanoes in the Tours data table also appear in the Volcanoes data table, all the columns from the Volcanoes data table have values.

![](img/caa880643b9b1d677e94baf955919bde_144_0.png)

### Completing the tutorial

To complete the tutorial, add a note describing the project. Click the words **Process Flow** in the Project Tree. Then select **File > New > Note** from the menu bar. Enter a brief *description* of the project in the Note window in the workspace.

- Project Tree
  - Click
  - Process Flow
- Menu Bar
  - Select
  - File > New > Note

![](img/caa880643b9b1d677e94baf955919bde_145_0.png)

- Note
  - Type
  - descriptive
  - text

Now save the project and exit SAS Enterprise Guide. Select **File > Save Project As** from the menu bar. Navigate to the location where you want to save the project, give the project the name *TutorialD*, and click **Save**. Then select **File > Exit** from the menu bar to close SAS Enterprise Guide.

- Menu Bar
  - Save project
  - Exit

## REFERENCE SECTION

- Chapter 1  SAS Enterprise Guide Basics  133
- Chapter 2  Bringing Data into a Project  167
- Chapter 3  Changing the Way Data Values Are Displayed  189
- Chapter 4  Modifying Data in the Query Builder  201
- Chapter 5  Sorting and Filtering Data  223
- Chapter 6  Combining Data Tables  239
- Chapter 7  Producing Simple List and Summary Reports  249
- Chapter 8  Producing Complex Reports in Summary Tables  269
- Chapter 9  Basic Statistical Analysis  283
- Chapter 10  Producing Graphs  297
- Chapter 11  Changing Result Styles and Formats  311
- Chapter 12  Adding Flexibility with Prompts and Conditions  325

## 1

> Every tradition begins as an innovation, and every innovation is built on the traditions before it.

Joe Craven

## SAS Enterprise Guide Basics

- 1.1 SAS Enterprise Guide Windows 134
- 1.2 Splitting the Resources Pane and Workspace 136
- 1.3 Projects 138
- 1.4 Managing Process Flows 140
- 1.5 Running and Rerunning Tasks 142
- 1.6 Creating and Exporting Task Templates 144
- 1.7 SAS Data Tables 146
- 1.8 Properties of Data Tables 148
- 1.9 Properties of Columns 150
- 1.10 Selected Informats 152
- 1.11 Selected Standard Formats 154
- 1.12 Scheduling Projects to Run at Specific Times 156
- 1.13 Editing SAS Programs Generated by a Task 158
- 1.14 Writing and Running Custom SAS Programs 160
- 1.15 Viewing Program and Project Logs 162
- 1.16 Using the Options Window 164

### 1.1 SAS Enterprise Guide Windows

SAS Enterprise Guide has many windows. You can customize the appearance of SAS Enterprise Guide—closing some windows, opening others, and resizing them all—until it looks just the way you want. Then SAS Enterprise Guide will remember those settings so the next time you open it, everything will be just where you left it.

Here is SAS Enterprise Guide with its windows in their default positions.

![](img/caa880643b9b1d677e94baf955919bde_150_0.png)

Some windows are open by default while some are closed or hidden behind other windows. You can open or unhide the major windows using the **View** menu.

**Docked windows** Some of the windows in SAS Enterprise Guide are docked. Most of the docked windows can appear on the left or right side of the application. To change a window from one side to the other, click the down arrow (▼) in the upper-right corner of the window and select **Dock Left** or **Dock Right** from the pop-up menu. From this menu, you can also select **Auto Hide**. If you hide a window, it will be reduced to a tab along the side. To view a hidden window, position your cursor over the window's tab. When you move the cursor out of the window, it will be reduced to a tab again. To unhide a window, click its tab or select it from the **View** menu. These windows are docked.

**Project Tree** The Project Tree window displays the items in a project in a hierarchical tree diagram. This window is open by default.

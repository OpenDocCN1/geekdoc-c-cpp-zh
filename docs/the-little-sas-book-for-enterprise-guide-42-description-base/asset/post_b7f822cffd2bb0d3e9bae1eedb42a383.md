
**Choosing statistics** If you click **Statistics** in the selection pane on the left, you will see options for this task. By default, the results will include frequencies and percentages, along with cumulative frequencies and percentages. You can choose among different combinations of statistics. By default, the results exclude any missing values. If you want to include missing values in the resulting table, then check the option **Include in calculations** in the **Missing values** section. When you are satisfied with the options, click **Run**.

![](img/caa880643b9b1d677e94baf955919bde_275_0.png)

**Results** Here are the one-way frequencies for Activity and Type. Notice that there are two separate tables (one for each analysis variable), and that frequencies for missing values are included.

One-Way Frequencies Results
The FREQ Procedure

**Activity**

| Activity | Frequency | Percent | Cumulative Frequency | Cumulative Percent |
|:---|---:|---:|---:|---:|
| | 2 | 6.25 | 2 | 6.25 |
| Active | 29 | 71.88 | 29 | 78.13 |
| Extinct | 7 | 21.88 | 32 | 100.00 |

**Type**

| Type | Frequency | Percent | Cumulative Frequency | Cumulative Percent |
|:---|---:|---:|---:|---:|
| | 2 | 6.25 | 2 | 6.25 |
| Caldera | 2 | 6.25 | 4 | 12.50 |
| Cinder Cone | 1 | 3.13 | 5 | 15.63 |
| Complex | 3 | 9.38 | 6 | 18.75 |
| Shield | 5 | 15.63 | 11 | 34.38 |
| Stratovolcano | 21 | 65.63 | 32 | 100.00 |

# 7.6 Creating Crosstabulations

When you have counts for one variable, they are called one-way frequencies. When you create counts by crossing two or more variables, they are called two-way, three-way, and so on, up to n-way frequencies, or simply crosstabulations. To produce crosstabulations, use the Table Analysis task.

As in the previous section, this example uses the Volcanoes data set, but, instead of having one table for Activity and one for Type, it produces a single table showing Activity crossed with Type. Open the task by clicking the data icon in the Project Tree or Process Flow and select **Tasks ▶ Describe ▶ Table Analysis** from the menu bar. The Table Analysis window will open, displaying the Data page.

| Volcano | Country | Region | Height | Activity | Type |
|---|---|---|---|---|---|
| Ahr | Ecuador | SA | 5321 | Extinct | Stratovolcano |
| Arthur's Seat | UK | Eu | 251 | Extinct | Stratovolcano |
| Barren Island | India | As | 354 | Active | Stratovolcano |
| Ebru | Russia | Eu | 5633 | Extinct | Stratovolcano |
| F... | An... |  | ??? | Active | Stratovolcano |

![](img/caa880643b9b1d677e94baf955919bde_276_0.png)

### Assigning task roles

In the Table Analysis task, you must assign at least two variables to serve as table variables. In this example, the variables Activity and Type have been dragged to the **Table variables** role.

### Arranging tables

Click **Tables** in the selection pane on the left to display the Tables page. In this page, you will see an area labeled **Variables permitted in table**, and an area labeled **Preview**. To arrange your table, click the name of a variable and drag it to the Preview area. The values of the first variable dragged over will be used for rows, the second for columns, and the third for pages, but you can switch them around by dragging them within the Preview area. In this window, the variable Type has been assigned to the rows, and Activity to the columns.

![](img/caa880643b9b1d677e94baf955919bde_276_1.png)

When you drag a variable to the Preview area, its name will disappear from the list of variables permitted in the table. (That way you can’t accidentally cross a variable with itself.) However, if you click the words <select to begin defining a new table> in the area labeled Tables to be generated, then the variable names will appear again. This allows you to define multiple tables in a single task.

## Choosing cell statistics

If you click **Cell Statistics** in the selection pane on the left, you will see options for the basic statistics. By default, the results include column percentages and cell frequencies. The Table Analysis task also offers more advanced statistics, such as the chi-square test. See section 9.3 for a discussion of other options. For this report, Cell frequencies and Cell percentages have been selected. When you are satisfied with the options, click **Run**.

![](img/caa880643b9b1d677e94baf955919bde_277_0.png)

**Results** Here is the two-way frequency table for Activity by Type. Because two volcanoes have missing values for Activity and two have missing values for Type, there is a note at the bottom saying that four observations are missing.

| Type | Activity | | |
|---|---|---|---|
| | Active | Extinct | Total |
| Caldera | | | |
| Frequency | 2 | 0 | 2 |
| Percent | 7.14 | 0.00 | 7.14 |
| Cinder Cone | | | |
| Frequency | 0 | 3 | 3 |
| Percent | 0.00 | 10.71 | 10.71 |
| Complex | | | |
| Frequency | 1 | 0 | 1 |
| Percent | 3.57 | 0.00 | 3.57 |
| Shield | | | |
| Frequency | 14 | 23 | 37 |
| Percent | 50.00 | 82.14 | 67.86 |
| Stratovolcano | | | |
| Frequency | 16 | 3 | 19 |
| Percent | 57.14 | 10.71 | 67.86 |
| Total | | | |
| Frequency | 33 | 26 | 59 |
| Percent | 82.14 | 17.86 | 100.00 |

Frequency Missing = 4

# 7.7 Creating Simple Summary Reports

Statistics like the mean, standard deviation, and minimum and maximum values not only give you a feel for your data, but can alert you to unexpected values or errors. You can compute summary statistics with the **Summary Statistics** task or wizard. This section describes the task.

Here is a sample of the **Volcanoes** data set. To open the task, click the data icon in the Project Tree or Process Flow and select **Tasks** ► **Describe** ► **Summary Statistics** from the menu bar. The **Summary Statistics** window will open, displaying the **Data** page.

| | Volcano | Country | Region | Height | Activity | Type |
|---|---|---|---|---|---|---|
| 1 | Ahr | Ecuador | SA | 5321 | Extinct | Stratovolcano |
| 2 | Arthur's Seat | UK | Eu | 251 | Extinct |  |
| 3 | Barren Island | India | As | 354 | Active | Stratovolcano |
| 4 | Blanca | Russia | Eu | 5633 | Extinct | Stratovolcano |
| 5 | Etna | Italy | An | 3794 | Active | Stratovolcano |
| 6 | Elusa | Japan | As | 3350 | Active |  |
| 7 | Fuji | Canada | NA | 3776 | Active |  |
| 8 | Garibaldi | Ireland | Fu | 2678 |  |  |
| 9 | Grimsvotn |  |  | 1775 | Active | Table |

**Assigning task roles** For the **Summary Statistics** task, you must assign at least one variable to the **Analysis variables** role, and all analysis variables must be numeric. Classification variables, on the other hand, are optional and may be numeric or character.

If you assign a variable to the **Classification variables** role, then SAS Enterprise Guide will produce separate summary statistics for each combination of the classification variables. When you drag a variable to the classification role, options will appear on the right. You can choose the sort order (Ascending or Descending) and whether to include missing values. The default is to exclude any observations with missing values for the classification variables. The **Group analysis by** role is similar to the classification role, but it produces a separate table for each combination of the grouping variables.

![](img/caa880643b9b1d677e94baf955919bde_278_0.png)

In this example, the variable **Height** has been designated as an analysis variable, and **Activity** as a classification variable. The option **Missing values** has been set to **Include**.

**Choosing statistics** Click **Basic** under the **Statistics** group of options in the selection pane on the left to display the Basic page. Here you can choose statistics and set the number of decimal places to be displayed in the report. The Summary Statistics task offers many other statistics, including the coefficient of variation and percentiles. See section 9.2 for a discussion of more advanced options. In this case, **Variance** has been selected along with the default statistics, and the number of decimal places has been set to four. When you are satisfied with the settings, click **Run**.

![](img/caa880643b9b1d677e94baf955919bde_279_0.png)

**Results** Here is the report showing summary statistics for Height by Activity. Notice that, because missing values were included, there is a separate line for volcanoes with a missing value for the variable Activity.

Summary Statistics

Results

The MEANS Procedure

**Analysis Variable : Height**

| Activity | N Obs | Mean | Std Dev | Variance | Minimum | Maximum | N |
|---|---:|---:|---:|---:|---:|---:|---:|
|  | 2 | 4296.5000 | 2274.7625 | 5174644.5000 | 2678.0000 | 5895.0000 | 2 |
| Active | 23 | 2852.6087 | 1508.0614 | 2274249.1581 | 354.0000 | 5976.0000 | 23 |
| Extinct | 7 | 3635.8571 | 2572.7682 | 6619136.1429 | 251.0000 | 5458.0000 | 7 |

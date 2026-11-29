
The values for HeightInFeet are correct, but they could use some formatting. It is not necessary to show fractions of feet, and it would be nice to have commas in the numbers to make them easier to read. To change the display format of the HeightInFeet column, open the Properties window for the column. Click HeightInFeet in the list of column names on the Select Data tab.

![](img/caa880643b9b1d677e94baf955919bde_103_0.png)

Then click the Properties icon located on the right side of the Query Builder window.

The **HeightInFeet** column currently has no format associated with it.

![](img/caa880643b9b1d677e94baf955919bde_104_0.png)

Tutorial C

Click **Change**. This opens a window where you can select a format for the column. Select the **COMMAw.d** format from the **Numeric** group. The default width of 6 is fine for this column because the heights of all the volcanoes are at most 6 digits including the comma. Make sure that the number of decimal places is set to **0**.

![](img/caa880643b9b1d677e94baf955919bde_104_1.png)

Click **OK** to return to the Properties window.

Now the format for the column, COMMA6., appears in the Format area of the Properties window.

- Properties Window
- ✓ Click OK

![](img/caa880643b9b1d677e94baf955919bde_105_0.png)

Click OK, then click the Refresh icon in the Preview window to see the result of setting the format for the HeightInFeet column.

- Preview Window
- ✓ Click Refresh icon

| Volcano | Country | Region | Height | Activity | HeightInFeet |
|---|---|---|---|---|---|
| Altar | Ecuador | SA | 5321 | Extinct | 17,293 |
| Arthur's Seat | UK | Eu | 251 | Extinct | 816 |
| Barren Island | India | As | 354 | Active | 1,151 |
| Elbrus | Russia | Eu | 5633 | Extinct | 18,307 |
| Erebus | An | An | 3794 | Active | 12,331 |
| Etna | Italy | Eu | 3350 | Active | 10,888 |

### Ordering and removing columns

Now that you have the HeightInFeet column, you no longer need the Height column. To remove it from the query, first select it by clicking **Height** in the list of columns on the Select Data tab.

- Query Builder Window
- On Select Data tab, click Height icon
- Click Delete icon

![](img/caa880643b9b1d677e94baf955919bde_106_0.png)

Then click the Delete icon (icon with X) located on the right side of the Query Builder window. It is important to note that deleting the column from the query result does not delete the column from the original data table.

In the results, the columns will be listed in the order that they appear in the Query Builder. You can change the order on the Select Data tab. Click the new column HeightInFeet and then click the up-arrow icon located on the right side of the Query Builder window until the column is listed just above the column Activity.

- Query Builder Window
- On Select Data tab, click HeightInFeet
- Click up-arrow Icon

![](img/caa880643b9b1d677e94baf955919bde_107_0.png)

Click the Refresh icon in the Preview window. Notice that HeightInFeet now appears before Activity and the Height column is no longer in the result.

- Preview Window
- Click Refresh icon

![](img/caa880643b9b1d677e94baf955919bde_107_1.png)

### Filtering data

To filter or create subsets of your data, use the Filter Data tab of the Query Builder. Click the **Filter Data** tab to bring it forward. To create a filter, drag the column that you want to use as the basis of your filter over to the Filter Data tab. For this example, use the HeightInFeet column to select only the volcanoes with heights over 12,000 feet.

- **Query Builder Window**
  - ✓ Click Filter Data tab
  - ✓ Drag HeightInFeet

![](img/caa880643b9b1d677e94baf955919bde_108_0.png)

Click the **HeightInFeet** column on the left side of the window and drag it over to the **Filter Data** tab.

### Other Ways to Filter Data

In addition to the Filter Data tab in the Query Builder, you can filter data using the Filter and Sort task accessible by clicking **Filter and Sort** on the workspace toolbar for Data Grids, or by selecting **Tasks ▶ Data ▶ Filter and Sort** from the menu bar. You can also filter data used for tasks by clicking the **Edit** button located near the top of the Data page for tasks. This opens the Edit Data and Filter window where you can define your filter.

## Tutorial C

As soon as you release the mouse button, the New Filter wizard will open. The column for the filter is automatically set to HeightInFeet, and the Operator is initially set to Equal to.

![](img/caa880643b9b1d677e94baf955919bde_109_0.png)

Because you want all volcanoes with a height over 12,000 feet, you need to select a different operator. Click the down-arrow to the right of **Operator** to display the drop-down list of operators. Select the **Greater than** operator. Next, type the value **12000** in the box labeled **Value**. When you enter numeric values, do not enter any commas or dollar signs.

![](img/caa880643b9b1d677e94baf955919bde_109_1.png)

![](img/caa880643b9b1d677e94baf955919bde_109_2.png)

Click **Next** to display a summary of the filter.

Tutorial C

![](img/caa880643b9b1d677e94baf955919bde_110_0.png)

![](img/caa880643b9b1d677e94baf955919bde_110_1.png)

Click Finish.

Now the Filter Data tab shows the filter you created.

![](img/caa880643b9b1d677e94baf955919bde_110_2.png)

## Tutorial C: Working with Data in the Query Builder

Click the Refresh icon in the Preview window and see that now all the volcanoes listed are over 12,000 feet.

![](img/caa880643b9b1d677e94baf955919bde_111_0.png)

You can create more complicated filters by adding more conditions to your filter. Add the Activity column to the filter to create a data table having only volcanoes that are over 12,000 feet and are active.

![](img/caa880643b9b1d677e94baf955919bde_111_1.png)

Click the column Activity and drag it over to the Filter Data tab.

When you release the mouse button, the New Filter wizard will open. This time, there is no need to change the operator because you want all volcanoes where the column Activity equals Active. At this point, you could type the value Active (paying attention to the casing of the letters) in the Value box to complete the filter. However, SAS Enterprise Guide gives you the option of choosing from a list of values for the column. Choosing the value from a list has the advantage that you can't accidentally misspell the value or use lowercase where it should be uppercase. But use caution if your data tables are very large, as it may take a long time to generate the list of values.

![](img/caa880643b9b1d677e94baf955919bde_112_0.png)

Click the down-arrow next to the Value box to open a new window where you can view the values for the Activity column.

- **Values Tab**
  - ✓ Click Get Values

![](img/caa880643b9b1d677e94baf955919bde_113_0.png)

Click Get Values to load all possible values for Activity.

- **Values Tab**
  - ✓ Click Active

![](img/caa880643b9b1d677e94baf955919bde_113_1.png)

The Activity column has three values: Active, Extinct, and a null or missing value. Click Active in the list of values. The window will close, and the value will appear in the Value box of the New Filter window.

- **New Filter Wizard**
  - ✓ Click Next

![](img/caa880643b9b1d677e94baf955919bde_113_2.png)

Click Next to display a summary of the filter.

![](img/caa880643b9b1d677e94baf955919bde_114_0.png)

Click Finish.

Notice that a new condition has been added to the filter on the Filter Data tab.

![](img/caa880643b9b1d677e94baf955919bde_114_1.png)

Tutorial C

If you wanted to change either filter condition, you could simply double-click the condition to reopen the Edit Filter window, or highlight the filter on the Filter Data tab and click the Edit Filter icon located on the right side of the window.

Now click the Refresh icon in the Preview window and notice that all the volcanoes listed are over 12,000 feet and are active.

![](img/caa880643b9b1d677e94baf955919bde_115_0.png)

## AND or OR?

In this example, you want all rows that meet two conditions: volcanoes over 12,000 feet and Active. Because the volcano must pass both conditions, you use the AND operator (the default). But suppose you are not such a thrill seeker, and you would rather just look at volcanoes that are either extinct or less than 8,000 feet. The volcano has to meet only one of the conditions to be included. For this type of filter, use the OR operator. To change the operator from AND to OR, click the AND operator and choose OR from the drop-down list that appears after you click AND.

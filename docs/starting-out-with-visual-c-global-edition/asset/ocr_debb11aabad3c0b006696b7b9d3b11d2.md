+   - Click Next >, and when asked if you want to copy the file to the project, click Yes.
+   - Click Next >.
+   - Select the Product table as the database object, and change the name of the dataset to ProductDataSet. Click Finish.

**NOTE:** This is the same procedure that you performed in Steps 3–11 in Tutorial 11-3. If you want more detailed guidance, go back to that tutorial to see the actual screens.

**Step 4:** Create a ListBox control named `productNumberListBox`. Just above the ListBox, place a Label control that displays “Select a Product Number”. The form should look similar to Figure 11-57.

# Figure 11-57 ListBox and Label created

![](bbox=[0.39, 0.38, 0.66, 0.58])

**Step 5:** Select the ListBox control. In the Properties window, select the DataSource property and then click the down arrow (▼) that appears next to it. In the list that pops up, expand Other Data Sources, then expand Project Data Sources, then expand ProductDataSet, and then select Product. This is shown in Figure 11-58.

# Figure 11-58 Product table selected in the DataSource property

![](bbox=[0.42, 0.73, 0.64, 0.92])
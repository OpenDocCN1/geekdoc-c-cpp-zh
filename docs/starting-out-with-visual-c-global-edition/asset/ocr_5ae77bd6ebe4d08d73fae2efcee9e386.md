At the bottom of the window, you can specify a name for the dataset. The default name ProductDBDataSet is already provided. Because you selected the Product table as the dataset object, change the dataset name to ProductDataSet. Click Finish.

Here is a summary of what you just did:

+   - You added the ProductDB.mdf database as a data source to the application.
+   - You created a dataset component that is connected to the Product table. The name of the dataset component is ProductDataSet.

**Step 12:** Next you display the Data Sources window. Click View on the Visual Studio menu bar, then select Other Windows, then click Data Sources. The Data Sources window should be displayed, as shown in Figure 11-45. Notice that the window shows the name of the dataset, which is ProductDataSet, and the name of the table that the dataset is connected to, which is Product.

# Figure 11-45 The Data Sources window

![](bbox=[0.46, 0.38, 0.66, 0.46])

**Step 13:** Now you select Details as the default data-bound control for the Product table. In the Data Sources window, click the entry for the Product table, as shown in the image on the left in Figure 11-46. Then, click the down arrow (v), and select Details, as shown in the image on the right.

# Figure 11-46 Selecting Details as the data-bound control for the Product table

![](bbox=[0.33, 0.61, 0.8, 0.77])

**Step 14:** Next you add a Details view onto the form. As shown in Figure 11-47, click and drag the Product table from the Data Sources window onto the form. As shown in Figure 11-48, this creates a set of Details view controls, complete with a navigation bar, on the form. (Adjust the size of the form and the size and position of the controls so they appear similar to Figure 11-48.)
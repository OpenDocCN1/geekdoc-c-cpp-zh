begins. For the LatLong data, the volcano name starts at 1, latitude starts at 15, and longitude starts at 24. You can also check the option **File contains field names on record number**, and type a number in the corresponding box to use values in that row as column names. You can check the option **Rename columns to comply with SAS naming conventions** to tell SAS Enterprise Guide to automatically rename columns according to traditional rules for SAS names. (See section 1.7 for a discussion of column names, and moving data between SAS Enterprise Guide and Base SAS.) For the LatLong data, use the first record as column names, and click **Next**.

![](bbox=[0.4, 0.136, 0.847, 0.373])

In the third window, you see the column properties that SAS Enterprise Guide suggests for your data. To make changes, highlight the column you wish to change, and then click **Modify**. The **Field Attributes** window will open allowing you to change any column attribute. No changes are needed for this example. Click **Next**.

![](bbox=[0.4, 0.445, 0.847, 0.682])

In the fourth window (not shown), you can specify options for embedding data and removing characters that may produce errors. When you are satisfied with the settings, click **Finish**.

# Results

The data set will appear in a Data Grid. The data set opens in read-only mode, but because the data are now in a SAS data set, you can change to update mode to edit the data. Any changes you make will not be applied to the original data file.

| | Volcano | Latitude | Longitude |
|---|---|---|---|
| 1 | Akar | -1.67 | 78.42 |
| 2 | Barren Island | 12.28 | 93.52 |
| 3 | Erebus | 43.33 | 42.45 |
| 4 | Erebus | -77.53 | 167.17 |
| 5 | Etna | 37.73 | 15 |
| 6 | Fuji | 35.35 | 138.73 |
| 7 | Galung | 49.05 | -123 |
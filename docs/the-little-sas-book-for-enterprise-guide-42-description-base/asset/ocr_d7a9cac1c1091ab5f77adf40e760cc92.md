Chapter 2

# ## 2.8 Importing Delimited Raw Data

Delimited raw data files have a special character separating the data values. That character is often a comma (as in CSV or comma-separated values files), but it can also be a tab, semicolon, space, or some other character.

**Input data** This example uses data from a file named *Eruptions.csv*. There are four variables: the volcano name, followed by the date an eruption started, the date that eruption ended, and the Volcanic Explosivity Index (VEI). Notice that this file has commas between the data values, and the first line contains the column names.

```
```
Volcano, StartDate, EndDate, VEI
Barren Island, 12/20/1795, 12/21/1795, 2
Barren Island, 12/13/1912, , 2
Erebus, 15/12/1912, , 1
Erebus, 01/03/1972, , 1
Etna, 02/06/1610, 08/15/1610, 2
Etna, 06/04/1787, 08/11/1787, 4
Etna, 01/30/1865, 06/28/1865, 2
```
```

**Opening a delimited data file** You can open a raw data file by selecting File ▶ Open ▶ Data from the menu bar. When you do this, SAS Enterprise Guide opens the file in a simple text editor. Using this editor, you can view the data, and you can edit the data, but you cannot use the data in any task when it is opened this way. In order to use raw data in a task, you must import it.

**Import Data wizard**

To import a raw data file, select File ▶ Import Data from the menu bar. The Open window will appear. Navigate to the file you wish to import, and click Open. The Import Data wizard will open.

![](bbox=[0.394, 0.391, 0.835, 0.645])

The Import Data wizard has four windows. In the first window under the heading **Output SAS data set**, appears the SAS server, SAS data library, and data set name for the data set you are creating. To change any of these, click **Browse**. When you are satisfied, click **Next**.
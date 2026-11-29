
## Sorting the data rows
There is one last change to make to this query. The data came sorted alphabetically by the name of the volcano. For this list, it would be better to sort the volcanoes by height, showing the tallest volcano at the top of the list. To sort the data, click the **Sort Data** tab.

![](img/caa880643b9b1d677e94baf955919bde_116_0.png)

Click and drag the **HeightInFeet** column over to the **Sort Data** tab.

Initially, the sort direction for the column is set to **Ascending**. To change the sort direction so that the tallest volcano will be first, click **Ascending** and select **Descending** from the drop-down list.

- **Sort Data Tab**
- In **Sort Direction** box, click **Ascending**
- Select **Descending**

![](img/caa880643b9b1d677e94baf955919bde_117_0.png)

Click the **Refresh** icon in the Preview window and notice how the volcanoes are now sorted according to height, with the tallest volcano listed first.

- **Preview Window**
- Click **Refresh** icon

![](img/caa880643b9b1d677e94baf955919bde_117_1.png)

![](img/caa880643b9b1d677e94baf955919bde_118_0.png)

You have no more changes to make to this query, so click **Run** in the Query Builder window to run the query and close the window.

When you run the query, SAS Enterprise Guide will create a SAS data table by default. The new data table is given a name starting with Query, and is stored in a default location. The data table is displayed in the workspace. This data table is now ready for any other tasks that you may want to perform.

Tutorial C

![](img/caa880643b9b1d677e94baf955919bde_118_1.png)

If you want to make any changes to the query, click **Modify Task** on the workspace toolbar for the query result to reopen the Query Builder.

# Specifying the Format, Name, and Location for the Results of a Query

In this example, you are creating a SAS data table as a result of the query. If you want, you can create a report instead. Also, you may want to specify a meaningful name for your results, or store the results in a different location. To change the name and/or storage location for the resulting data table, click the **Change** button located in the upper right corner of the Query Builder window next to the Output Name. To change the result type of the query from data table to report, select **Options** for this query from the Options drop-down menu in the Query Builder window. On the Results page of the Query Options window that opens, check **Override the corresponding default settings** in **Tools -> Options**. Then check **Report**.

**Project Tree**
Click Process Flow

# Completing the tutorial

To complete the tutorial, add a note documenting the project. Click the words **Process Flow** in the Project Tree, and then select **File ► New ► Note** from the menu bar. Type comments about the project into the Note window in the workspace.

**Menu Bar**
Select File ► New ► Note

![](img/caa880643b9b1d677e94baf955919bde_119_0.png)

**Note**
Type descriptive text

Now save the project and exit SAS Enterprise Guide. Select **File ► Save Project** as from the menu bar. Navigate to the location where you want to save the project, give the project the name **TutorialC**, and click **Save**. Then select **File ► Exit** from the menu bar to close SAS Enterprise Guide.

**Menu Bar**
Save project
Exit

Tutorial C

# Tutorial D

![](img/caa880643b9b1d677e94baf955919bde_120_0.png)

> “One must travel, to learn.”

MARK TWAIN

*From The Innocents Abroad; or, The New Pilgrim's Progress, 1869.*

# Joining Two Data Tables Together

Often the data you need for a particular analysis are in more than one table. To perform the analysis, you need to join tables together. In this tutorial, you will be joining together two data tables, and then manipulating the data after the join. Here are the topics covered in this tutorial:

- Joining two tables together
- Filtering data after the join
- Selecting which data rows to keep

**Before beginning this tutorial** This tutorial uses the Volcanoes SAS data table, which contains information about volcanoes around the world. This tutorial also uses the Tours data table, which contains information about the volcano tours offered by the Fire and Ice Tours company. The data and instructions for downloading the data tables can be found in Appendix A.

The Fire and Ice Tours company wants to produce a list of tours for all volcanoes in Europe. The problem is that the Tours data set does not contain information about the region of the volcano. The region of the volcano is contained in the Volcanoes file. So, for the company to produce the desired list, the Volcanoes data and the Tours data must be joined together.

**Starting SAS Enterprise Guide** Start SAS Enterprise Guide by either double-clicking the SAS Enterprise Guide 4.2 icon on your desktop, or selecting **SAS Enterprise Guide 4.2** from the Windows Start menu. Starting SAS Enterprise Guide brings up the SAS Enterprise Guide windows in the background, with the Welcome window in the foreground. The Welcome window allows you to choose between opening an existing project or starting a new project. Click **New Project**.

![](img/caa880643b9b1d677e94baf955919bde_121_0.png)

![](img/caa880643b9b1d677e94baf955919bde_121_1.png)

![](img/caa880643b9b1d677e94baf955919bde_121_2.png)

This opens an empty SAS Enterprise Guide window.

![](img/caa880643b9b1d677e94baf955919bde_122_0.png)

Tutorial D

- **Menu Bar**
- Select File ► Open ► Data
- Click Local Computer
- Open Volcanoes and Tours

**Opening the two data files to be joined** Open the Volcanoes and Tours data tables by selecting **File ► Open ► Data** from the menu bar, clicking **Local Computer**, and navigating to the location where you saved the data for this book. You can select both tables at once by clicking one table, holding the control (CTRL) key down and then clicking the other table. Click **Open**. (If you created the Tours data table in Tutorial A and saved it in the SASUSER library, you may prefer to open your version instead by selecting **File ► Open ► Data** from the menu bar, clicking **Servers**, and navigating to the SASUSER library.)

After opening both files, your SAS Enterprise Guide window should look like the following.

![](img/caa880643b9b1d677e94baf955919bde_123_0.png)

Here is what the Tours data table looks like. The Tours data contain information about the tour: the name of the volcano, the city where the tour departs, the number of days the tour lasts, the price, and a difficulty rating for the tour. The region of the volcano is not part of the Tours data table, so it would not be possible, using this data table alone, to produce a list of volcano tours in Europe.

**Tours**

| Volcano | Departs | Days | Price | Difficulty |
| --- | --- | --- | --- | --- |
| Etna | Catania | 7 | $1,075 | m |
| Fuji | Tokyo | 2 | $225 | c |
| Kenya | Nairobi | 6 | $830 | m |
| Kilauea | Hilo | 1 | $55 | e |
| Kilimanjaro | Nairobi | 9 | $1,310 | c |
| Krakatau | Jakarta | 7 | $895 | e |
| Poas | San Jose | 1 | $65 | e |
| Reventador | Quito | 4 | $575 | m |
| St. Helens | Portland | 2 | $167 | e |
| Vesuvius | Rome | 6 | $985 | e |

Here is a partial listing of the Volcanoes data table. This table includes the country and region of the volcano, as well as the height, activity, and type of volcano. While the two data tables contain different information, they do have one column in common, the name of the volcano. To join data tables together in a meaningful way, the tables must have at least one column that appears in both data tables. The common column does not have to have the same name in both data tables, but it must contain the same information and have the same possible values.

**Volcanoes**

| Volcano | Country | Region | Height | Activity | Type |
| --- | --- | --- | --- | --- | --- |
| Ata | Ecuador | SA | 5321 | Extinct | Stratovolcano |
| Arthur's Seat | UK | Eu | 251 | Extinct | Stratovolcano |
| Barren Island | India | As | 354 | Active | Stratovolcano |
| Erebus | Russia | Eu | 5633 | Extinct | Stratovolcano |
| Etna | Italy | Eu | 3350 | Active | Stratovolcano |
| Fuji | Japan | As | 3776 | Active | Stratovolcano |
| Garibaldi | Canada | NA | 2678 | | Stratovolcano |
| Grimsvotn | Iceland | Eu | 1725 | Active | Caldera |
| Illimani | Bolivia | SA | 6458 | Extinct | Stratovolcano |
| Kenya | Kenya | Af | 5199 | Extinct | Stratovolcano |

# 10.1 Bar Charts

Bar charts can be an effective way to present data when you want to show the frequency, percentage, sum, or mean of values in your data, broken into groups. Bar charts can be created using the Bar Chart task or wizard. This section describes the task. You must have SAS/GRAPH software installed on your SAS server to create any of the graphs shown in this chapter.

The Eruptions data set contains the volcano name and the Volcanic Explosivity Index (VEI) for selected eruptions. Here is a sample of the data. Notice that the column VEI ranges in value from 0 to 6. From these data, you can create a bar chart showing the number of eruptions for each value of VEI. In the Project Tree or Process Flow, click the data icon to make it active, and then select Tasks ➤ Graph ➤ Bar Chart. The Bar Chart window will open, displaying the Bar Chart page.

| Volcano | StartDate | EndDate | VEI |
|---|---|---|---|
| Grimsvotn | 12/18/1998 | 12/28/1998 | 3 |
| Kilauea | 05/30/1840 | 06/25/1840 | 0 |
| Kilauea | 05/24/1969 | 07/22/1974 | 0 |
| Kliuchevskoi | 08/25/1737 | 11/01/1737 | 2 |
| Kliuchevskoi | 03/25/1937 | 04/21/1937 | 4 |
| Kliuchevskoi | 01/20/2005 | 04/07/2005 | 2 |
| Kilauea | 05/20/1883 | 10/21/1883 | 6 |
| Kilauea | 07/04/1938 | 07/02/1940 | 3 |

![](bbox=[0.42, 0.34, 0.85, 0.56])

# Choosing the type of bar chart

There are many different types of bar charts you can create. Scroll down to see all the available types. For this example, select Simple Vertical Bar, then click Data in the selection pane on the left to assign columns to roles.

# Assigning task roles

For all kinds of bar charts, you must assign a column to the Column to chart role. For stacked or grouped bar charts, you also need to assign columns to stacking and grouping roles. In this example, the VEI column is the Column to chart. This will produce bars whose lengths are determined by the frequency of eruptions for each value of VEI. If you choose a Sum of column, then instead of getting frequencies, you will get the sum of whichever column you choose.

![](bbox=[0.42, 0.55, 0.85, 0.78])
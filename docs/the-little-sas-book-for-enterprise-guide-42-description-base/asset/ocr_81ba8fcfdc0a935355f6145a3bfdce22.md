# **7.9** Creating Grouped Reports with User-Defined Formats

Often you want to summarize your data by groups. For example, if you had a variable for age, you might want to see separate summary statistics for children and adults. If you did not have a variable for age group, you could compute it in a Data Grid, or use the Query Builder to recode your data. Both of these methods add a new variable to your data set. If you don't want to add a new variable, then you can group your data with a user-defined format.

Many tasks allow you to group data using a format. These include List Data, One-Way Frequencies, Table Analysis, Summary Statistics, and Summary Tables. This section groups the Volcanoes data set in a One-Way Frequencies task using the HeightGroup. format created in section 3.4. The HeightGroup. format assigns volcanoes with heights of 0-499 meters to the group Pip-squeak, 500-3999 meters to Middling, and 4000 meters and above to Stupendous.

Here is a sample of the Volcanoes data set. To open the task, click the data icon in the Project Tree or Process Flow and select **Tasks \ One-Way Frequencies** from the menu bar. The One-Way Frequencies window will open, displaying the Data page.

| | Volcano | Country | Region | Height | Activity | Type |
|---|---|---|---|---|---|---|
| 1 | Alar | Ecuador | SA | 5321 | Extinct | Stratovolcano |
| 2 | Arthur's Seat | UK | Eu | 251 | Extinct | |
| 3 | Barren Island | India | As | 354 | Active | Stratovolcano |
| 4 | Elbrus | Russia | Eu | 5633 | Extinct | Stratovolcano |
| 5 | Etna | Italy | Eu | 3323 | Active | Stratovolcano |
| 6 | Fagradalsfjall | Iceland | Eu | 174 | Active | Stratovolcano |

# **Opening the Properties window**

To apply a format in a task, right-click the name of the variable you want to be grouped in the Data page (in either the **Variables to assign** area, or the **Task roles** area), and select **Properties** from the pop-up menu. In this example, **Properties** is being selected for the variable Height.

![](bbox=[0.37, 0.43, 0.85, 0.74])
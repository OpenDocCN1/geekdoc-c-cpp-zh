# ## 9.3 Table Analysis

The Table Analysis task produces crosstabulations and statistics for categorical data. You can choose measures of association, including chi-square, and you can request additional tests such as trend tests and measures of agreement.

Here is the OnTimeStatus data set, which shows the number of flights between Seattle and Chicago in the winter months. The data are broken down by the time of day, and whether flights had a delayed departure of 15 minutes or more. The objective is to determine if there is an association between the flights' time of day and punctuality. In the Project Tree or Process Flow, click the data icon to make it active. Then select Tasks ▶ Describe ▶ Table Analysis from the menu bar. The Table Analysis window will open, displaying the Data page.

| Month | Departure | TimeOfDay | NumOfFlights |
|---|---|---|---|
| 1 | Dec | Late AfterNoon | 25 |
| 2 | Dec | Late AfterNoon | 33 |
| 3 | Dec | Late BeforeNoon | 80 |
| 4 | Dec | Late BeforeNoon | 13 |
| 5 | Jan | OnTime AfterNoon | 15 |
| 6 | Jan | Late AfterNoon | 12 |
| 7 | Jan | OnTime BeforeNoon | 30 |
| 8 | Jan | Late BeforeNoon | 13 |
| 9 | Feb | Late AfterNoon | 20 |
| 10 | Feb | Late AfterNoon | 8 |
| 11 | Feb | OnTime BeforeNoon | 43 |
| 12 | Feb | Late BeforeNoon | 1 |

![](bbox=[0.19, 0.41, 0.53, 0.63])

# ### Assigning task roles

For a two-way table, you must have two table variables. In this example, the variables TimeOfDay and Departure have been assigned to the Table variables role. Because each row in this table represents multiple flights, the variable NumOfFlights has been assigned to the Frequency count role. If each row in your data represents one count, then do not use the Frequency count role.

# ### Creating the table

To arrange your table, click the Tables option in the selection pane on the left. The first variable you drag to the Preview area will form the columns of the table. The second variable you drag will form the rows. In this example, Departure is on the top, and TimeOfDay on the side.

![](bbox=[0.19, 0.65, 0.53, 0.87])

![](bbox=[0.55, 0.75, 0.79, 0.87])
# Running the task

At this point, you can click **Run** and SAS Enterprise Guide will create the new table, store it in a default location, and give it the name **Append_Table**. (If you have more than one appended table stored in that location, SAS Enterprise Guide will add numbers to the name.) To choose a different name or location, click the **Results** option in the selection pane on the left. Then click **Browse** in the Results page (not shown) to open the Save File window.

![](bbox=[0.49, 0.13, 0.85, 0.36])

In the Save File window, type a name for the new data table in the **File name** box and choose a library. To see the available libraries, click the down arrow in the **Save in** box at the top of the window. In this example, the new data table will be named **Port_Sea** and will be saved in the **SASUSER** library. Once you have specified the library and filename, click **Save**.

![](bbox=[0.48, 0.4, 0.85, 0.61])

In the Append Table window, click **Run**. SAS Enterprise Guide will display the results in a Data Grid.

# Results

Here is the new data table. Notice that SAS Enterprise Guide concatenated the Portland and Seattle tables by matching the columns.

In this case, the two tables contained exactly the same columns. If there had been a column that existed in one table but not the other, then the data values for that column would be set to missing for rows from the other table.

|  | Origin | Destination | FlightNo | FlightPrice |
|---|---|---|---|---|
| 1 | Portland | Catalina | L493 | $773.00 |
| 2 | Portland | Hilo | HA25 | $703.00 |
| 3 | Portland | Nairobi | KLM604 | $1,833.00 |
| 4 | Portland | Rome | D1576 | $644.00 |
| 5 | Portland | San Jose | CA1210 | $494.00 |
| 6 | Portland | Tokyo | UA383 | $705.00 |
| 7 | Seattle | Catalina | BA48 | $802.00 |
| 8 | Seattle | Hilo | HA21 | $677.00 |
| 9 | Seattle | Jakarta | AA119 | $1,815.00 |
| 10 | Seattle | Nairobi | KLM6034 | $1,761.00 |
| 11 | Seattle | Quito | CA1086 | $833.00 |
| 12 | Seattle | Rome | US46 | $596.00 |
| 13 | Seattle | San Jose | CA1100 | $480.00 |
| 14 | Seattle | Tokyo | UA875 | $721.00 |
Before you can run the query, you must select the columns you want in the result. To select columns, click the column in the box on the left and drag it over to the Select Data tab. For this query, select the **Volcano**, **Country**, **Region**, **Height**, and **Activity** columns from the Volcanoes table. Then select the **Departs**, **Days**, and **Price** columns from the Tours table.

+   **Query Builder Window**
+   
+   - Drag columns to Select Data tab
+   - Click Preview

![](bbox=[0.265, 0.209, 0.829, 0.509])

To get an idea of what the results of the join will look like, click the **Preview** button near the top of the Query Builder window. Then click the **Results** tab in the Preview window.

+   **Preview Window**
+   
+   - Click Results tab

> **What If One Table Has Repeated Values of the Common Column?**
> 
> In this example, each table has only one entry for each volcano, so there is a one-to-one match between the tables. But suppose the Tours table had two tours for one volcano. Then the values for the columns in the Volcanoes data table will be repeated for these two tours for the same volcano.

Tutorial D
**Giving the query a name** Queries created in the Query Builder have names that are used to label the query icon in the Process Flow and Project Tree. By default, the first query in your project is named “Query Builder.” Any additional queries will be named “Query Builder 1,” “Query Builder 2,” and so forth. To change the name, enter the new name in the box labeled **Query name** located at the top left. In this example, the query name is “Add Price in Euros.”

![](bbox=[0.2, 0.22, 0.76, 0.54])

**Changing the output table name** Data tables produced by the Query Builder are stored in a default location and given a name starting with the letters QUERY. To change either the storage location or the table name, click the **Change** button located next to the Output name. This opens a Save File window where you can navigate to the desired storage location and give the table an appropriate name. In this example, the data table will be stored in the SASUSER library and will have the name ToursEuros.

**Results** The result of a query can be a data table (the default), a data view, or a report. Data views do not contain data. Instead, views contain the instructions needed to create a data table. Data tables and data views produced by the Query Builder can be used in tasks just like any other data table. Reports are for viewing or printing only and cannot be used in tasks. Changing the query result type is discussed in section 4.10.

In order to run the query, you must select the columns you want in your result (discussed in the next section), and you will probably want to perform some other data manipulations. After making the desired selections in the Query Builder and clicking **Run**, a new data table (view or report) will be added to your project. Here is what the Process Flow looks like after running the Query Builder.

![](bbox=[0.58, 0.76, 0.83, 0.83])

In this example, the Tours data table is the input to a query named “Add Price in Euros” and the result is a data table named ToursEuros.
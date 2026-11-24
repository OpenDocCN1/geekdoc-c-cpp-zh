![](bbox=[0.31, 0.07, 0.64, 0.34])

FIGURE 8.9: The Push Method Error Message

![](bbox=[0.31, 0.4, 0.64, 0.66])

FIGURE 8.10: The ErrorCategories Table after the Push

There is no automatic conflict resolution in RDA. You must examine the failed rows placed in the error table and decide what changes to make to the data on your device as a result of the failed server updates.

# 8.3.2.6 The SubmitSQL Method

The SubmitSQL method is pretty self-explanatory. It bypasses the SQL Server CE database completely and simply submits a SQL statement to the SQL Server for processing. This method is used for submitting updates to the server. (If you submit a SELECT statement, no exception will be thrown but you will not accomplish anything.) For example, Listing 8.5 shows the
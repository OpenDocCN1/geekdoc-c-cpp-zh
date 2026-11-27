![](bbox=[0.218, 0.128, 0.862, 0.402])

Figure 3-4: Creating a multi-table view by using JOINs.

Here's a rundown of the four CREATE VIEW statements:

+   - The first statement combines columns from the CUSTOMER table with a column of the INVOICE table to create the SKI_CUST1 view.
+   - The second statement combines SKI_CUST1 with a column from the INVOICE_LINE table to create the SKI_CUST2 view.
+   - The third statement combines SKI_CUST2 with a column from the PRODUCT table to create the SKI_CUST3 view.
+   - The fourth statement filters out all rows that don't have a category of Ski. The result is a view (SKI_CUST) that contains the names and addresses of all customers who bought at least one product in the Ski category.

The DISTINCT keyword in the fourth CREATE VIEW's SELECT clause ensures that you have only one entry for each customer, even if some customers made multiple purchases of ski items. (I cover JOINs in detail in Chapter 11.)

It's possible to create a multitable view with a single SQL statement. However, if you think that one or all of the preceding statements are complex, imagine how complex a single statement would be that performed all their functions. I tend to prefer simplicity over complexity, so whenever possible, I choose the simplest way to perform a function, even if it is not the most "efficient."
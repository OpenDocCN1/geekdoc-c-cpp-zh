# 10 SQL Server

> Note : This chapter is too small to cover SQL Server completely. I will suggest you to buy my SQL Server Interview Question book to gain full confidence during interview for this product.

# (B) What is normalization? What are different types of normalization?

> Note :-A regular .NET programmer working on projects often stumbles in this question, which is but obvious. Bad part is sometimes interviewer can take this as a very basic question to be answered and it can be a turning point for the interview. So let's cram it.

It is set of rules that have been established to aid in the design of tables that are meant to be connected through relationships. This set of rules is known as Normalization.

Benefits of normalizing your database will include :

+   - Avoiding repetitive entries
+   - Reducing required storage space
+   - Preventing the need to restructure existing tables to accommodate new data.
+   - Increased speed and flexibility of queries, sorts, and summaries.

> Note : During interview people are expect to answer maximum of three normal forms and that's what is expected practically. Actually you can normalize database to fifth normal form. But believe this book will answer three normal forms that will put you in decent shape during interview.

Following are the three normal forms :

# First Normal Form

For a table to be in first normal form, data must be broken up into the smallest units possible.In addition to breaking data up into the smallest meaningful values, tables in first normal form should not contain repetitions groups of fields.
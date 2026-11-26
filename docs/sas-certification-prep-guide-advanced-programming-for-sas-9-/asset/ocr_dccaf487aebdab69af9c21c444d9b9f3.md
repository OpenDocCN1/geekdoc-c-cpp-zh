# # Points to Remember

+   - Do not use a RUN statement with the SQL procedure.
+   - Do not end a clause with a semicolon unless it is the last clause in the statement.
+   - When you join multiple tables, be sure to specify columns that have matching data values in the WHERE clause.
+   - To end the SQL procedure, you can submit another PROC step, a DATA step, or a QUIT statement.

# # Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

+   1. Which of the clauses in the PROC SQL program below is written incorrectly?
+   
+   ```sql
+   proc sql;
+   select style sqfeet bedrooms
+   from choice.houses
+   where sqfeet ge 800;
+   ```
+   
+   a. SELECT
+   b. FROM
+   c. WHERE
+   d. both a and c

+   2. How many statements does the program below contain?
+   
+   ```sql
+   proc sql;
+   select grapes,oranges,
+   grapes + oranges as sumsales
+   from sales.produce
+   order by sumsales;
+   ```
+   
+   a. two
+   b. three
+   c. four
+   d. five

+   3. Complete the following PROC SQL query to select the columns Address and SqFeet from the table List.Size and to select Price from the table List.Price. (Only the Address column appears in both tables.)
+   
+   ```sql
+   proc sql;
+   ________________________________
+   where size.address = price.address;
+   from list.size,list.price;
+   ```
+   
+   a. select address,sqfeet,price
+   b. select size.address,sqfeet,price
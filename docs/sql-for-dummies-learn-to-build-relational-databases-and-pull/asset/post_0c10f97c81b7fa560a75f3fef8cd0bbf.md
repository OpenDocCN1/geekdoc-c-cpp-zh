
deleting the corresponding rows in the other table. Another potential problem is the possibility that the INSERT statement might generate duplicate primary keys. If even one pre-existing prospect has a primary key ProspectID that matches the corresponding primary key (CustomerID) of a customer you're trying to insert into the PROSPECT table, the insert operation will fail. If both tables have autoincrementing primary keys, you don't want them to start with the same number. Make sure the two blocks of numbers are far apart from each other.

## Updating Existing Data

You can count on one thing in this world — change. If you don't like the current state of affairs, just wait a while. Before long, things will be different. Because the world is constantly changing, the databases used to model aspects of the world also need to change. A customer may change her address. The quantity of a product in stock may change (because, you hope, someone buys an item now and then). A basketball player's season performance statistics change each time he plays in another game. If your database contains such items, you have to update it periodically.

SQL provides the UPDATE statement for changing data in a table. By using a single UPDATE statement, you can change one, some, or all rows in a table. The UPDATE statement uses the following syntax:

```
UPDATE table_name
SET column_1 = expression_1, column_2 = expression_2,
..., column_n = expression_n
[WHERE predicates] ;
```

![](img/53aa434bb0522d8a751315156b105fa3_166_0.png)

The WHERE clause is optional; this clause specifies the rows that you're updating. If you don't use a WHERE clause, all the rows in the table are updated. The SET clause specifies the new values for the columns that you're changing.

Consider the CUSTOMER table shown as Table 6-1.

| Name | City | Area Code | Telephone |
| :--- | :--- | :--- | :--- |
| Abe Abelson | Springfield | (714) | 555-1111 |
| Bill Bailey | Decatur | (714) | 555-2222 |
| Chuck Wood | Philo | (714) | 555-3333 |
| Don Stetson | Philo | (714) | 555-4444 |
| Dolph Stetson | Philo | (714) | 555-5555 |

Customer lists change occasionally — as people move, change their phone numbers, and so on. Suppose that Abe Abelson moves from Springfield to Kankakee. You can update his record in the table by using the following UPDATE statement:

```
UPDATE CUSTOMER
    SET City = 'Kankakee', Telephone = '666-6666'
    WHERE Name = 'Abe Abelson' ;
```

This statement causes the changes shown in Table 6-2.

**Table 6-2 CUSTOMER Table after UPDATE to One Row**

| Name | City | Area Code | Telephone |
|---|---|---|---|
| Abe Abelson | Kankakee | (714) | 666-6666 |
| Bill Bailey | Decatur | (714) | 555-2222 |
| Chuck Wood | Philo | (714) | 555-3333 |
| Don Stetson | Philo | (714) | 555-4444 |
| Dolph Stetson | Philo | (714) | 555-5555 |

You can use a similar statement to update multiple rows. Assume that Philo is experiencing explosive population growth and now requires its own area code. You can change all rows for customers who live in Philo by using a single UPDATE statement, as follows:

```
UPDATE CUSTOMER
    SET AreaCode = '(619)'
    WHERE City = 'Philo';
```

The table now looks like the one shown in Table 6-3.

**Table 6-3 CUSTOMER Table after UPDATE to Several Rows**

| Name | City | Area Code | Telephone |
|---|---|---|---|
| Abe Abelson | Kankakee | (714) | 666-6666 |
| Bill Bailey | Decatur | (714) | 555-2222 |
| Chuck Wood | Philo | (619) | 555-3333 |
| Don Stetson | Philo | (619) | 555-4444 |
| Dolph Stetson | Philo | (619) | 555-5555 |

Updating all the rows of a table is even easier than updating only some of the rows. You don't need to use a WHERE clause to restrict the statement. Imagine that the city of Rantoul has acquired major political clout and has now annexed not only Kankakee, Decatur, and Philo, but also all the cities and towns in the database. You can update all the rows by using a single statement, as follows:

```
UPDATE CUSTOMER
SET City = 'Rantoul' ;
```

Table 6-4 shows the result.

| Name | City | Area Code | Telephone |
|---|---|---|---|
| Abe Abelson | Rantoul | (714) | 666-6666 |
| Bill Bailey | Rantoul | (714) | 555-2222 |
| Chuck Wood | Rantoul | (619) | 555-3333 |
| Don Stetson | Rantoul | (619) | 555-4444 |
| Dolph Stetson | Rantoul | (619) | 555-5555 |

When you use the WHERE clause with the UPDATE statement to restrict which rows are updated, the contents of the WHERE clause can be a subselect—a SELECT statement, the result of which is used as input by another SELECT statement.

For example, suppose that you're a wholesaler and your database includes a VENDOR table containing the names of all the manufacturers from whom you buy products. You also have a PRODUCT table containing the names of all the products that you sell and the prices that you charge for them. The VENDOR table has columns VendorID, VendorName, Street, City, State, and Zip. The PRODUCT table has ProductID, ProductName, VendorID, and SalePrice.

Your vendor, Cumulonimbus Corporation, decides to raise the prices of all its products by 10 percent. To maintain your profit margin, you must raise all your prices on the products that you obtain from Cumulonimbus by 10 percent. You can do so by using the following UPDATE statement:

```
UPDATE PRODUCT
SET SalePrice = (SalePrice * 1.1)
WHERE VendorID IN
(SELECT VendorID FROM VENDOR
WHERE VendorName = 'Cumulonimbus Corporation') ;
```

The subselect finds the VendorID that corresponds to Cumulonimbus. You can then use the VendorID field in the PRODUCT table to find the rows that you want to update. The prices on all Cumulonimbus products increase by 10 percent; the prices on all other products stay the same. (I discuss subselects more extensively in Chapter 12.)

## Transferring Data

In addition to using the INSERT and UPDATE statements, you can add data to a table or view by using the MERGE statement. You can MERGE data from a source table or view into a destination table or view. The MERGE can either insert new rows into the destination table or update existing rows. MERGE is a convenient way to take data that already exists somewhere in a database and copy it to a new location.

For example, consider the VetLab database that I describe in Chapter 5. Suppose some people in the EMPLOYEE table are salespeople who have taken orders, whereas others are non-sales employees or salespeople who have not yet taken an order. The year just concluded has been profitable, and you want to share some of that success with the employees. You decide to give a bonus of $100 to everyone who has taken at least one order and a bonus of $50 to everyone else. First, you create a BONUS table and insert into it a record for each employee who appears at least once in the ORDERS table, assigning each record a default bonus value of $100.

Next, you want to use the MERGE statement to insert new records for those employees who have not taken orders, giving them $50 bonuses. Here's some code that builds and fills the BONUS table:

```
CREATE TABLE BONUS (
   EmployeeName CHARACTER (30) PRIMARY KEY ,
   Bonus        NUMERIC   DEFAULT 100 ) ;
INSERT INTO BONUS (EmployeeName)
   (SELECT EmployeeName FROM EMPLOYEE, ORDERS
   WHERE EMPLOYEE.EmployeeName = ORDERS.Salesperson
   GROUP BY EMPLOYEE.EmployeeName ) ;
```

You can now query the BONUS table to see what it holds:

```
SELECT * FROM BONUS ;
-----------------------
EmployeeName   Bonus
-------------- -------
Brynna Jones   100
Chris Bancroft 100
Greg Bosser    100
Kyle Weeks     100
```

Now, by executing a MERGE statement, you can give $50 bonuses to the rest of the employees:

```
MERGE INTO BONUS
USING EMPLOYEE
ON (BONUS.EmployeeName = EMPLOYEE.EmployeeName)
WHEN NOT MATCHED THEN INSERT
(BONUS.EmployeeName, BONUS.bonus)
VALUES (EMPLOYEE.EmployeeName, 50) ;
```

Records for people in the EMPLOYEE table that don't match records for people already in the BONUS table are now inserted into the BONUS table. Now a query of the BONUS table gives the following result:

```
SELECT * FROM BONUS ;

EmployeeName ---------- Bonus
Brynna Jones 100
Chris Bancroft 100
Greg Bosser 100
Kyle Weeks 100
Ned Doyle 50
Matt Zeller 50
Sam Sawyer 50
Nic Poster 50
```

The first four records were created in alphabetical order by employee name. The rest of the records, added by the MERGE statement, appear in whatever order they were listed in the EMPLOYEE table.

The MERGE statement is a relatively new addition to SQL and may not yet be supported in some DBMS products. Even newer is an additional capability of MERGE added in SQL:2011, paradoxically enabling you to delete records with a MERGE statement.

Suppose, after doing the INSERT, you decide that you do not want to give bonuses to people who have taken at least one order after all, but you do want to give a $50 bonus to everyone else. You can remove the sales bonuses and add the non-sales bonuses with the following MERGE statement:

```
MERGE INTO BONUS
USING EMPLOYEE
ON (BONUS.EmployeeName = EMPLOYEE.EmployeeName)
WHEN MATCHED THEN DELETE
WHEN NOT MATCHED THEN INSERT
(BONUS.EmployeeName, BONUS.bonus)
VALUES (EMPLOYEE.EmployeeName, 50) ;
```

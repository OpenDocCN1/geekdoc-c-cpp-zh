
## Components of a relational database

Relational databases gain their flexibility because their data resides in tables that are largely independent of each other. You can add, delete, or change data in a table without affecting the data in the other tables, provided that the affected table is not a parent of any of the other tables. (Parent-child table relationships are explained in Chapter 5, and no, they don't involve discussing allowances over dinner.) In this section, I show what these tables consist of and how they relate to the other parts of a relational database.

## Dealing with your relations

At holiday time, many of my relatives come to my house and sit down at my table. Databases have relations, too, but each of their relations has its own table. A relational database is made up of one or more relations.

A relation is a two-dimensional array of rows and columns, containing single-valued entries and no duplicate rows. Each cell in the array can have only one value, and no two rows can be identical. If that's a little hard to picture, here's an example that will put you in the right ballpark. . . .

Most people are familiar with two-dimensional arrays of rows and columns, in the form of electronic spreadsheets such as Microsoft Excel. A major-league baseball player's offensive statistics, as listed on the back of a baseball card, are an example of such an array. On the baseball card are columns for year, team, games played, at-bats, hits, runs scored, runs batted in, doubles, triples, home runs, bases on balls, steals, and batting average. A row covers each year that the player has played in the Major Leagues. You can also store this data in a relation (a table), which has the same basic structure. Figure 1-2 shows a relational database table holding the offensive statistics for a single major-league player. In practice, such a table would hold the statistics for an entire team — or perhaps the whole league.

Columns in the array are self-consistent. A column has the same meaning in every row. If a column contains a player's last name in one row, the column must contain a player's last name in all rows. The order in which the rows and columns appear in the array has no significance. As far as the DBMS is concerned, it doesn't matter which column is first, which is next, and which is last. The same is true of rows. The DBMS processes the table the same way regardless of the organization.

**Figure 1-2: A table showing a baseball player's offensive statistics.**

| Player | Year | Team | Games | At Bats | Hits | Runs | RBI | 2B | 3B | HR | Walks | Steals | Bat. Avg. |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Roberts | 1988 | Padres | 5 | 9 | 3 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | .333 |
| Roberts | 1989 | Padres | 117 | 329 | 99 | 81 | 25 | 15 | 8 | 3 | 49 | 21 | .301 |
| Roberts | 1990 | Padres | 149 | 556 | 172 | 104 | 44 | 36 | 3 | 9 | 55 | 46 | .309 |

Every column in a database table embodies a single attribute of the table, just like that baseball card. The column's meaning is the same for every row of the table. A table may, for example, contain the names, addresses, and telephone numbers of all an organization's customers. Each address in the table (also called a record, or a tuple) holds the data for a single customer. Each column holds a single attribute — such as customer number, customer name, customer street, customer city, customer state, customer postal code, or customer telephone number. Figure 1-3 shows some of the rows and columns of such a table.

The relations in this database model correspond to tables in any database based on the model. Try to say that ten times fast.

**Figure 1-3: Each database row contains a record; each database column holds a single attribute.**

| | CUSTNO | Company | Addr1 |
| :--- | :--- | :--- | :--- |
| 1 | 1,221.00 | Kauai Dive Shoppe | 4,975 SugarLoaf Hwy |
| 2 | 1,231.00 | Unisco | PO Box Z547 |
| 3 | 1,351.00 | Sight Diver | 1 Neptune Lane |
| 4 | 1,364.00 | Cayman Divers World Unlimited | PO Box 541 |
| 5 | 1,368.00 | Tom Sawyer Diving Center | 5321 Third Frydenhoj |
| 6 | 1,390.00 | Water Sports Activity Center | 234 Diddlington Lane |
| 7 | 1,304.00 | VIP Divers Club | 32 Main St |
| 8 | 1,510.00 | Ocean Paradise | PO Box 8745 |
| 9 | 1,513.00 | Fantastique Aquatica | 232 999 #2A-77 A.A. |
| 10 | 1,551.00 | Marmot Divers Club | 872 Queen St. |
| 11 | 1,551.00 | Dive Shoppe Charge | 50100 Southwater Fwy. |
| 12 | 1,553.00 | Blue Sports | 203 12th Ave. Box 746 |
| 13 | 1,524.00 | Maka SCUBA Club | PO Box 8534 |
| 14 | 1,645.00 | Action Club | PO Box 5451-F |

## Enjoy the view

One of my favorite views is of the Yosemite Valley from the mouth of the Wawona Tunnel, late on a spring afternoon. Golden light bathes the sheer face of El Capitan. Half Dome glistens in the distance, and Bridal Veil Falls forms a silver cascade of sparkling water, while wispy clouds weave a tapestry across the sky. Databases have views as well — even if they’re not quite that picturesque. The beauty of database views is their sheer usefulness when you’re working with your data.

Tables can contain many columns and rows. Sometimes all that data interests you, and sometimes it doesn’t. Only some columns of a table may interest you, or perhaps you want to see only rows that satisfy a certain condition. Some columns of one table and some other columns of a related table may interest you. To eliminate data that isn’t relevant to your current needs, you can create a *view* — a subset of a database that an application can process. It may contain parts of one or more tables.

![](img/53aa434bb0522d8a751315156b105fa3_29_0.png)

Views are sometimes called *virtual tables*. To the application or the user, views behave the same as tables. Views, however, have no independent existence. Views allow you to look at data, but views are not part of the data.

Say, for example, that you’re working with a database that has a CUSTOMER table and an INVOICE table. The CUSTOMER table has the columns CustomerID, FirstName, LastName, Street, City, State, Zipcode, and Phone. The INVOICE table has the columns InvoiceNumber, CustomerID, Date, TotalSale, TotalRemitted, and FormOfPayment.

A national sales manager wants to look at a screen that contains only the customer’s first name, last name, and telephone number. Creating from the CUSTOMER table a view that contains only the FirstName, LastName, and Phone columns enables the manager to view what he or she needs without having to see all the unwanted data in the other columns. Figure 1-4 shows the derivation of the national sales manager’s view.

A branch manager may want to look at the names and phone numbers of all customers whose zip codes fall between 90000 and 93999 (southern and central California). A view that places a restriction on the rows it retrieves, as well as the columns it displays, does the job. Figure 1-5 shows the sources for the columns in the branch manager’s view.

![](img/53aa434bb0522d8a751315156b105fa3_30_0.png)

Figure 1-4:
The sales manager's view derives from the CUSTOMER table.

| Field |
|---|
| InvoiceNumber |
| CustomerID |
| Date |
| TotalSale |
| TotalRemitted |
| FormOfPayment |

![](img/53aa434bb0522d8a751315156b105fa3_30_1.png)

Figure 1-5:
The branch manager's view includes only certain rows from the CUSTOMER table.

Zipcode >= 90000 AND Zipcode <= 93999

| Field |
|---|
| InvoiceNumber |
| CustomerID |
| Date |
| TotalSale |
| TotalRemitted |
| FormOfPayment |

The accounts-payable manager may want to look at customer names from the CUSTOMER table and Date, TotalSale, TotalRemitted, and FormOfPayment from the INVOICE table, where TotalRemitted is less than TotalSale. The latter would be the case if full payment hasn't yet been made. This need requires a view that draws from both tables. Figure 1-6 shows data flowing into the accounts-payable manager's view from both CUSTOMER and INVOICE tables.

Views are useful because they enable you to extract and format database data without physically altering the stored data. They also protect the data that you don't want to show, because they don't contain it. Chapter 6 illustrates how to create a view by using SQL.

![](img/53aa434bb0522d8a751315156b105fa3_31_0.png)

## Schemas, domains, and constraints

A database is more than a collection of tables. Additional structures, on several levels, help to maintain the data's integrity. A database's schema provides an overall organization to the tables. The domain of a table column tells you what values you may store in the column. You can apply constraints to a database table to prevent anyone (including yourself) from storing invalid data in the table.

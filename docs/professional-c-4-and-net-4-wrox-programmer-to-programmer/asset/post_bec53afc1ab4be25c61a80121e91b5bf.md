
## Key Generation with SQL Server

The RegionInsert stored procedure presented earlier in this chapter is one example of generating a primary key value on insertion into the database. The method for generating the key in this particular example is fairly crude and wouldn't scale well, so for a real application you should use some other strategy for generating keys.

Your first instinct might be to define an identity column and return the @@IDENTITY value from the stored procedure. The following stored procedure shows how this might be defined for the Categories table in the Northwind database. Type this stored procedure into the SQL Query Analyzer or run the

```sql
CREATE PROCEDURE CategoryInsert (@CategoryName NVARCHAR(15),
                                 @Description NTEXT,
                                 @CategoryID INTEGER OUTPUT) AS
SET NOCOUNT OFF
INSERT INTO Categories (CategoryName, Description)
VALUES (@CategoryName, @Description)
SELECT @CategoryID = @@IDENTITY
GO
```

code download StoredProcs.sql

This inserts a new row into the Category table and returns the generated primary key to the caller (the value of the CategoryID column). You can test the procedure by typing the following in the SQL Query Analyzer:

```sql
DECLARE @CatID int;
EXECUTE CategoryInsert 'Pasties', 'Heaven Sent Food', @CatID OUTPUT;
PRINT @CatID;
```

When executed as a batch of commands, this inserts a new row into the Categories table and returns the identity of the new record, which is then displayed to the user.

Suppose that some months down the line, someone decides to add a simple audit trail, which will record all insertions and modifications made to the category name. In that case, you define a table similar to the one shown in Figure 30-10, which will record the old and new value of the category.

![](img/70ec1e507fa16a933b9a183760a019c9_918_0.png)

FIGURE 30-10

The script for this table is included in the StoredProcs.sql file. The AuditID column is defined as an IDENTITY column. You then construct a couple of database triggers that will record changes to the CategoryName field:

```sql
CREATE TRIGGER CategoryInsertTrigger
ON Categories
AFTER UPDATE
AS
INSERT INTO CategoryAudit(CategoryID, OldName, NewName )
SELECT old.CategoryID, old.CategoryName, new.CategoryName
FROM Deleted AS old,
Categories AS new
WHERE old.CategoryID = new.CategoryID;
GO
```

code download StoredProcs.sql

If you are used to Oracle stored procedures, SQL Server doesn't exactly have the concept of OLD and NEW rows; instead, for an insert trigger there is an in-memory table called inserted, and for deletes and updates the old rows are available within the Deleted table.

This trigger retrieves the CategoryID of the record(s) affected and stores this together with the old and new value of the CategoryName column.

Now, when you call your original stored procedure to insert a new CategoryID, you receive an identity value; however, this is no longer the identity value from the inserted into the Categories table — it is now the new value generated for the row in the CategoryAudit table. Ouch!

To view the problem first-hand, open a copy of SQL Server Enterprise Manager, and view the contents of the Categories table (see Figure 30-11).

| CategoryID | CategoryName | Description | Picture |
|---|---|---|---|
| 1 | Beverages | Soft drinks, coffees, teas, beers, and ales | Binary data... |
| 2 | Condiments | Sweet and savory sauces, relishes, spreads, and seasonings | Binary data... |
| 3 | Confections | Desserts, candies, and sweet breads | Binary data... |
| 4 | Dairy Products | Cheeses | Binary data... |
| 5 | Grains/Cereals | Breads, crackers, pasta, and cereal | Binary data... |
| 6 | Meat/Poultry | Prepared meats | Binary data... |
| 7 | Produce | Dried fruit and bean curd | Binary data... |
| 8 | Seafood | Seaweed and fish | Binary data... |
| ALL | N/A | N/A | N/A |

FIGURE 30-11 This lists all the categories in the Northwind database.

The next identity value for the Categories table should be 9, so a new row can be inserted by executing the following code, to see what ID is returned:

```sql
DECLARE @CatID int;
EXECUTE CategoryInsert
@CategoryName = 'Pastries', 'Heaven Sent Food', @CatID OUTPUT;
PRINT @CatID;
```

The output value of this on a test PC was 1. If you look at the CategoryAudit table shown in Figure 30-12, you will find that this is the identity of the newly inserted audit record, not the identity of the category record created.

![](img/70ec1e507fa16a933b9a183760a019c9_919_0.png)

FIGURE 30-12

Two other identity functions can be used instead of @@IDENTITY, but neither is free from possible problems. The first, SCOPE_IDENTITY(), returns the last identity value created within the current scope. SQL Server defines scope as a stored procedure, trigger, or function. This may work most of the time, but if for some reason someone adds another INSERT statement to the stored procedure, you can receive this value rather than the one you expected.

The other identity function, IDENT_CURRENT(), returns the last identity value generated for a given table in any scope. For example, if two users were accessing SQL Server at exactly the same time, it might be possible to receive the other user's generated identity value.

As you might imagine, tracking down a problem of this nature is not easy. The moral of the story is to beware when using IDENTITY columns in SQL Server.

## Naming Conventions

The following tips and conventions are not directly .NET-related. However, they are worth sharing and following, especially when naming constraints. Feel free to skip this section if you already have your own views on this subject.

### Conventions for Database Tables

- Always use singular names — For example, Product rather than Products. This one is largely due to having to explain a database schema to customers; it is much better grammatically to say, “The Product table contains products” than “The Products table contains products.” Check out the Northwind database to see an example of how not to do this.

- Adopt some form of naming convention for the fields that go into a table — Ours is <Table>_Id for the primary key of a table (assuming that the primary key is a single column, Name for the field considered to be the user-friendly name of the record, and Description for any textual information about the record itself. Having a good table convention means that you can look at virtually any table in the database and instinctively know what the fields are used for.

### Conventions for Database Columns

- Use singular rather than plural names,

- Any columns that link to another table should be given the same name as the primary key of that table. For example, a link to the Product table would be Product_Id, and one to the Sample table Sample_Id. This is not always possible, especially if one table has multiple references to another. In that case, use your own judgment.

- Date fields should have a suffix of _On_, as in Modified_On and Created_On. That makes it easy to read some SQL output and infer what a column means just by its name.

- Fields that record activities from the user should be suffixed with _By_, as in Modified_By and Created_By. Again, this aids comprehension.

### Conventions for Constraints

- If possible, include in the name of the constraint the table and column name, as in CK_<Table>_<Field>. For example, use CK_Person_Sex for a check constraint on the Sex column of the Person table. A foreign key example would be FK_Product_Supplier_Id, for the foreign key relationship between product and supplier.

- Show the type of constraint with a prefix, such as CK for a check constraint or FK for a foreign key constraint. Feel free to be more specific, as in CK_Person_Age>=0 for a constraint on the age column indicating that the age should be greater than zero.

- If you have to trim the length of the constraint, do this on the table name part rather than the column name. When you get a constraint violation, it is usually easy to infer which table was in error, but sometimes not so easy to check which column caused the problem. Oracle has a 30-character limit on names, which is easy to surpass.

### Stored Procedures

Just like the obsession many have developed over the past few years with putting a c in front of each and every class they declare (you know you have!), many SQL Server developers feel compelled to prefix every stored procedure with sp_ or something similar. This is not a good idea.

SQL Server uses the sp_ prefix for all (well, most) system stored procedures. So, you risk confusing your users into thinking that sp_widgit is something that comes as standard with SQL Server. In addition, when looking for a stored procedure, SQL Server treats procedures with the sp_ prefix differently from those without it.

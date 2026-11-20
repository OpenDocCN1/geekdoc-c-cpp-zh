![](bbox=[0.21, 0.05, 0.69, 0.4])

FIGURE 5-9 New database role

When you use the CREATE ROLE statement with the AUTHORIZATION option, you grant ownership of the role to the principal specified by using the AUTHORIZATION clause. If you do not use the AUTHORIZATION clause, the role will be owned by the security principal who executed the CREATE ROLE statement. For example, to create a flexible database role named TableCreator in the AdventureWorks2012 database that is owned by the contoso\kim_akers database user, execute the following Transact-SQL statement:

```
USE [AdventureWorks2012];
GO
CREATE ROLE TableCreator AUTHORIZATION "contoso\\kim_akers";
GO
```

To grant permissions to a role by using SQL Server Management Studio, edit the role's properties and, on the Securables page, choose the specific securables for which you want to configure permissions and then choose the explicit permissions that you want to grant, as shown in Figure 5-10.

You can use the GRANT statement to grant permissions to a flexible database role. For example, to grant the CREATE TABLE permission to the TableCreator role in the AdventureWorks2012 database, execute the following Transact-SQL statement:

```
USE [AdventureWorks2012];
GO
GRANT CREATE TABLE TO TableCreator;
GO
```
# A CREATE PROCEDURE statement
for a procedure named spCustomersByState

```
```sql
CREATE PROCEDURE uspCustomersByState @State char AS
SELECT LastName, FirstName, State, Email
FROM Customers
WHERE State = @State
ORDER BY LastName, FirstName
```
```

# The result set that's created when the stored procedure is executed
with the @State variable set to 'CA'

| | LastName | FirstName | State | Email |
|---|---|---|---|---|
| 1 | Armalie | Dennis | CA | DArmalie@ShwildOHrad.com |
| 2 | Arutla | Jerry I. | CA | JerryI.@progwildbioY.com |
| 3 | Blake | John | CA | John@netEw.edu |
| 4 | Bommana | Ilya | CA | lIBommana@radassoc.net |
| 5 | Brown | Srikanth | CA | Srikanth@XyRbdoucare.gov |
| 6 | Carroll | Sam | CA | Sam91@OSZqIKnxmlE.gov |
| 7 | Condron | Michael | CA | Michael@zmasterftRW.com |
| 8 | Curless | Darald | CA | Darald@DDHiYzmaste.net |
| 9 | Diop | John | CA | JoDiop@netcaremaste.edu |

# Concepts

+   - A stored procedure consists of one or more SQL statements that have been compiled and stored with the database. A stored procedure can be started by application code on the client.
+   - Stored procedures can improve database performance because the SQL statements in each procedure are only compiled and optimized the first time they're executed. In contrast, SQL statements that are sent from a client to the server have to be compiled and optimized every time they're executed.
+   - In addition to SELECT statements, a stored procedure can contain other SQL statements such as INSERT, UPDATE, and DELETE statements. It can also contain control-of-flow language, which lets you perform conditional processing within the stored procedure.
+   - Like views, stored procedures can be used to restrict the data that a user is allowed to access.
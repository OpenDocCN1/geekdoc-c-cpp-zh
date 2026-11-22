# Pass-by-Value Functions That Wrap Java Libraries

It's possible to write the programming logic for your stored functions and procedures in Java libraries. Then, you write a PL/SQL wrapper that accesses the library.

The following TwoSignersJava library checks whether there are two authorized signers on a group account. You would use it to return a 0 (or false flag) when it’s false when it’s fine to add a second authorized signer, or return a 1 (or true flag) when there are already two authorized signers. You can create this library from the SQL*Plus command line:

```
SQL> CREATE OR REPLACE AND COMPILE JAVA SOURCE NAMED "TwoSignersJava" AS
/
// Required class libraries.
import java.sql.*;
import oracle.jdbc.driver.*;

// Define class.
public class TwoSignersJava {
public static int contactTrigger(Integer memberID)
throws SQLException {
Boolean duplicateFound = false; // Control default value.

// Create a Java 5 and Oracle 11g connection forward.
Connection conn =
DriverManager.getConnection("jdbc:default:connection:");

// Create a prepared statement that accepts binding a number.
PreparedStatement ps =
conn.prepareStatement("SELECT " +
"null * + " +
"FROM " +
"ON c.member_id = m.member_id " +
"WHERE " +
"HAVING COUNT(*) > 1");

// Bind the local variable to the statement placeholder.
ps.setInt(1, memberID);

// Execute query and check if there is a second value.
ResultSet rs = ps.executeQuery();
if (rs.next()) {
duplicateFound = true; // Control override value.

// Clean up resources.
rs.close();
ps.close();
conn.close();

/* Return 1 (true) when two signers and 0 when they don’t. */
if (duplicateFound) return 1;
else return 0; }}
/
```
When a USING clause that references a database is encountered within a CREATE VIEW statement, a connection with the database is made using the database connection parameters specified in the clause. The library reference is de-assigned and the connection terminated after the view is processed.

**SAS/ACCESS users:** Appendix C, “Information for Database Users,” contains details on the connection parameters used in a LIBNAME statement or USING clause.

In the next example a view is created from the order-related tables stored in both an Oracle database and a SAS native library. The USING clause assigns a libref to both the database and disk locations using forms of the LIBNAME statement suitable to each. The SAS/ACCESS form of the LIBNAME statement assigning a libref of ORALIB to the Oracle database includes the parameters needed to establish a connection to the database. By contrast, the LIBNAME statement for the BLUESKY library includes only the libref and pathname.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE view bluesky.allorders AS
       (SELECT *
        FROM   oralib.orders, bluesky.orders
        USING  libname oralib oracle
               user = scott password = tiger path= master,
               libname bluesky "C:\mydata\bluesky bookstore\");
```

**SAS log:**

```
NOTE: SQL view BLUESKY.allorders has been defined.
NOTE: PROCEDURE SQL used (Total process time):
      real time           12.32 seconds
      cpu time             0.77 seconds
```

In the next example, the user treats the view created in the previous example as any other with no additional keywords, clauses, or statements required to access the database. However, the CREATE VIEW statement included an embedded LIBNAME statement that connects to an Oracle database. If problems are encountered when establishing a connection to the database, it can generate error messages confusing to the user. Notice that the error message indicates that an Oracle connection could not be made; however, it does not indicate that the connection parameters are part of an embedded LIBNAME statement in a CREATE VIEW statement. In fact, the error message does not include anything that would suggest the user is accessing a view rather than a table.
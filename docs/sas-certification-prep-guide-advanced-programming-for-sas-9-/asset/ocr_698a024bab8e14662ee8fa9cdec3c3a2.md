General form, USING clause:
USING libname-clause-1<..., libname-clause-n>;
where
libname-clause
is one of the following:
• a valid LIBNAME statement
• a valid SAS/ACCESS LIBNAME statement.

CAUTION:
The USING clause must be the last clause in the CREATE VIEW statement.

# Example

In the following example, while the view Sasuser.Payroll is executing in the PROC PRINT step, the libref Airline is dynamically assigned in the USING clause.

```
proc sql;
create view sasuser.payroll as
select*
from airline.payrollmaster
using libname airline 'SAS-library-one';
quit;
proc print data=sasuser.payroll;
run;
```

If an earlier assignment of the libref AIRLINE exists, the EMBEDDED LIBNAME statement overrides the assignment for the duration of the view's execution. After the view executes, the original libref assignment is reestablished and the embedded assignment is cleared.

# Creating a View to Enhance Table Security

One advantage of PROC SQL views is that they can bring data together from separate sources. This enables views to be used to shield sensitive or confidential columns from some users while enabling the same users to view other columns in the same table.

CAUTION:
Although PROC SQL views can be used to enhance table security, it is strongly recommended that you use the security features that are available in your operating environment to maintain table security.

# Example

The following PROC SQL step creates the view Manager.InfoView. The view accesses data about flight attendants that is stored in three SAS libraries: Fa1, Fa2, and Fa3. The Fa1, Fa2, and Fa3 libraries can be assigned access privileges at the operating system level to prevent

+   • Level 1 flight attendants from reading the data stored in the Fa2 and Fa3 libraries
+   • Level 2 flight attendants from reading the data stored in the Fa1 and Fa3 libraries
+   • Level 3 flight attendants from reading the data stored in the Fa1 and Fa2 libraries.
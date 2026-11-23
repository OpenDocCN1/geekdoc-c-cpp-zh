# TABLE 12-4: SqlFunctionAttribute Optional Parameters

| PARAMETER | VALUE | DESCRIPTION |
|---|---|---|
| DataAccess | Either DataAccessKind.None or DataAccessKind.Read | Set to DataAccessKind.Read if the function will access data stored in the database. |
| SystemDataAccess | Either SystemDataAccessKind.None or SystemDataAccessKind.Read | Set to SystemDataAccessKind.Read if the function will access data in the system tables of the database. |
| FillRowMethodName | String | The name of the method that will return each row of data. This is used only if the function returns tabular data. |
| IsDeterministic | Boolean | Set to true if the function is deterministic — that is, if it will always produce the same result, given the same input and database output. (A random function would obviously not be deterministic). The default is false. |
| IsPrecise | Boolean | Set to true if the function does not use any floating-point calculations. The default is false. |
| TableDefinition | String | Provides the table definition of the return value. Only needed if the function returns tabular data. |

By default, SQL Server loads Visual Basic objects into a safe environment. This means that they cannot call external code or resources. In addition, Code Access Security (CAS) limits the access of SQL Server to some aspects of the .NET Framework. You can change this behavior by explicitly setting the permission level under which the code will run. Table 12-5 outlines the available permission levels.

# TABLE 12-5: CAS Permission Levels

| PERMISSIONS | SAFE | EXTERNAL | UNSAFE |
|---|---|---|---|
| Code access | Limited to code running within the SQL Server context | Ability to access external resources | Unlimited |
| Framework access | Limited | Limited | Unlimited |
| Native code | No | No | Yes |

You should use the minimum permission level needed to get your code to run. Typically, this means only the Safe level, which enables access to the libraries providing data access, XML handling, mathematic calculations, and other commonly needed capabilities.

If you need access to other network resources, such as the capability to call out to external Web services or SMTP servers, then you should enable the External permission level. This also provides all the capabilities provided by the Safe permission level.

Only enable the Unsafe permission level in the rarest of circumstances, when you need access to native code. Code running within this permission level has full access to any code available to it, so it may represent a potential security hole for your application.

If you attempt to deploy a Visual Basic DLL that requires external access, you will receive this lengthy — but not entirely helpful — error message:

```
CREATE ASSEMBLY for assembly 'FooStore' failed because assembly 'FooStore' is not authorized for PERMISSION_SET = EXTERNAL_ACCESS. The assembly is authorized when either of the following is true: the database owner (DBO) has EXTERNAL ACCESS ASSEMBLY permission and the database has the TRUSTWORTHY database property on; or the assembly is signed with a certificate or an asymmetric key that has a corresponding login with EXTERNAL ACCESS ASSEMBLY permission.
```
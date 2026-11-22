
The SQL prototype to create a user allows you to identify the user with a password, an external SSL-authenticated certificate name, or a globally identified user name based on a Lightweight Directory Access Protocol (LDAP) entry. The following syntax (similar to that in Appendix A) lets you create a PDB student user that is identified by a local database password:

```
CREATE USER student IDENTIFIED BY student;
```

Or, you can create a user-defined common user with this syntax:

```
CREATE USER c##plsql IDENTIFIED BY Working2 CONTAINER=ALL;
```

Common users can also be restricted to a pluggable database by specifying it in the CONTAINER clause, like

```
CREATE USER c##plsql IDENTIFIED BY Working2 CONTAINER=HR;
```

One alternative to a local user is an SSL-authenticated certificate name, which would look like this:

```
CREATE USER student IDENTIFIED EXTERNALLY AS 'certificate_name';
```

The LDAP alternative for a local user would look the same but use a different source:

```
CREATE USER student IDENTIFIED EXTERNALLY AS 'CN=miles,O=apple,C=us';
```

## Oracle Password Rules and Recommendations

Oracle recommends that you comply with these rules when specifying a password:

- Contains at least one lowercase letter.
- Contains at least one uppercase letter.
- Contains at least one digit.
- Is at least eight characters in length.
- Uses the database character set, which can include the underscore (_), dollar sign ($), and pound sign (#) characters.
- Is enclosed with double-quotation marks if it contains special characters, including a number or symbol beginning the password.
- Should not be an actual word.

Likewise, you can't use the old educational passwords:

- The sys account password cannot be change_on_install (case insensitive).
- The system account password cannot be manager (case insensitive).
- The sysman account password cannot be sysman (case insensitive).
- The dbsnmp account password cannot be dbsnmp (case insensitive).
- If you choose to use the same password for all the accounts, then that password cannot be change_on_install, manager, sysman, or dbsnmp (case insensitive).

The certificate is an SSL (Secure Sockets Layer) file. It lets you encrypt your database credentials to support secure data communication.

Any of the three syntax methods can be used to create a private student work area, which is a schema. A number of other options are available for the default and temporary tablespaces of the work area, and quota syntax is available to limit the space authorized for a schema.

Another clause allows you to assign a profile to users when you create them. That clause generally follows any tablespace assignments and quota limits. An example that assumes default assignment of tablespaces and quota limits would look like this with a local password:

```
CREATE USER student IDENTIFIED BY student
PROFILE profile_name;
```

Profiles allow you to restrict the number of concurrent user sessions, amount of CPU per call, and so forth. Profiles also let you impose restrictions or overriding password functions. The latter allows you to enhance the base security provided by the Oracle database, like surrounding the castle gate with a moat.

You can also set a password as expired. With this setting, when the user signs on with a provided password, he or she will be prompted to change it immediately. This is the best practice for issuing user accounts. Accounts are unlocked by default, but sometimes an account should be locked. For example, you might need to create the schema as a reference for development purposes in another schema before sampled use of the schema. These clauses generally follow all of those previously discussed. A sample CREATE statement with these clauses would look like this:

```
CREATE USER student IDENTIFIED BY student
PROFILE profile_name
PASSWORD EXPIRE
ACCOUNT LOCK;
```

You can use an ALTER statement to unlock the user account when the time comes to activate it. More details on that are provided in the “User” subsection of the “ALTER Statement” section.

Restricting access through the Oracle Transparent Network Substrate (TNS) is accomplished by configuring the Oracle networking stack. For example, you can configure the sqlnet.ora file to be used to restrict connections within a domain.

The following shows how to enable or exclude client machine access. The parameter lines go in the sqlnet.ora file on the server.

```
tcp.validnode_checking = yes
tcp.invited_nodes = (192.168.0.91)
tcp.excluded_nodes = (192.168.0.129)
```

The first parameter allows you to check whether the IP address is authorized or not. The second line shows how to authorize a client, and the third line shows you how to prohibit a client from connecting to the Oracle database server.

After the user connects to the database, you can provide fine-grain access control through SQL configuration. For example, you can restrict a user’s access down to the column level by using the new invisible columns and dbms_redact package.

NOTE You can find full documentation on Oracle networking in the Oracle Database Net Services Reference 12c Release.

This concludes the basics of setting up a new user account. You can explore more on the topic online in the Oracle Database SQL Language Reference 12c Release.

## Granting Oracle Privileges

There are two types of security privileges. One type contains system privileges and the other contains object privileges. System privileges don't relate to a specific object or schema/database. Object privileges provide specific permissions to work with individual objects or schemas/databases.

System privileges allow wide-ranging actions and should be restricted to specific administrative user accounts. These administrative accounts are common user accounts in Oracle Database 12c, like sys, system, and any user-defined common account that starts with a c## prefix.

System privileges allow a common user to administer a system, create new privileges, change the behavior of existing privileges, change the behavior of system resources, or manipulate any type of object, such as tables, views, indexes, and so forth. DBAs have system privileges, and these privileges are often frequently provided to developers in small test systems. When developers package their code for integration testing and deployment, DBA system privileges run their code.

Object privileges grant specific access to a single user or set of users. These privileges often allow the user to manipulate data objects such as tables or views: a user can select, insert, update, or delete data. They also grant privileges to run or execute stored programs, such as stored functions, procedures, and, in object-relational databases, instantiable objects. Object privileges also are granted to the DBA during implementation, but they're key components of application architectures. They allow the application designer to segment sets of tables and programs into separate schemas. These schemas act like packages in object-oriented programming languages.

Both system and object privileges can be revoked by the grantor or other superuser. Any work the user does to the data while he or she had access to the system remains unaltered when privileges are revoked. Therefore, privileges should be granted only where appropriate and their use should be monitored.

The Oracle Database 12c database supports statements that let you grant and revoke privileges. These commands are colloquially called Data Control Language (DCL) statements. DCL statements can grant privileges to container users, like DBA or user-defined common users. This is just the basic set of commands; you can find more in the Oracle Database SQL Language Reference 12c Release.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_742_0.png)

**NOTE** ANY is an optional keyword and provides wide-ranging permissions in Oracle. This privilege shouldn't be granted to anyone except a DBA or container user.

The current section shows you how to grant and the subsequent section shows you how to revoke a system privilege in the Oracle Database 12c database.

Creating an account in an Oracle database doesn't automatically enable it for use. First you must grant basic permissions to use a local account (one reserved for a pluggable database). The system user or any common administrator account created with the CREATE ANY USER privilege should run these commands.

You should only extend those basic privileges that users require, as a rule. You also must manage the limits on access to physical space. You should note that privileges don't work when

In this statement, `privilege-list` is defined as follows:

```
privilege [, privilege] ...
```

or

```
ALL PRIVILEGES
```

Here `privilege` is defined as follows:

```
SELECT
| DELETE
| INSERT [(column-name [, column-name]...)]
| UPDATE [(column-name [, column-name]...)]
| REFERENCES [(column-name [, column-name]...)]
| USAGE
| INSERT
| TRIGGER
| EXECUTE
```

In the original statement, `object` is defined as follows:

```
| TABLE <table name>
| DOMAIN <domain name>
| COLLATION <collation name>
| CHARACTER SET <character set name>
| TRANSLATION <transliteration name>
| TYPE <schema-resolved user-defined type name>
| SEQUENCE <sequence generator name>
| <specific routine designator>
```

And `user-list` in the statement is defined as follows:

```
| login-ID [, login-ID]...
| PUBLIC
```

The `grantor` is either the CURRENT_USER or the CURRENT_ROLE.

The preceding syntax considers a view to be a table. The SELECT, DELETE, INSERT, UPDATE, TRIGGER, and REFERENCES privileges apply to tables and views only. The USAGE privilege applies to domains, character sets, collations, and translations. The UNDER privilege applies only to types, and the EXECUTE privilege applies only to routines. The following sections give examples of the various ways you can use the GRANT statement — and the results of those uses.

# Roles

A user name is one type of authorization identifier, but it's not the only one. It identifies a person (or a program) authorized to perform one or more
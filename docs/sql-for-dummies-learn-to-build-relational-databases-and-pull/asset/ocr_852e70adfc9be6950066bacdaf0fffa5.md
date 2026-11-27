A trigger specifies a trigger event, a trigger action time, and one or more triggered actions:

+   - The **trigger event** causes the trigger to execute, or fire.
+   - The **trigger action time** determines when the triggered action occurs, either just before or just after the trigger event.
+   - The **triggered action** is the execution of one or more SQL statements.

If more than one SQL statement is triggered, the statements must all be contained within a BEGIN ATOMIC ... END structure. The trigger action can be an INSERT, UPDATE, or DELETE statement.

For example, you can use a trigger to execute a statement that checks the validity of a new value before an UPDATE is allowed. If the new value is found to be invalid, the update can be aborted.

A user or role must have the TRIGGER privilege in order to create a trigger. Here's an example:

```
CREATE TRIGGER CUSTOMER_DELETE BEFORE DELETE
ON CUSTOMER FOR EACH ROW
WHEN State = 'NY'
INSERT INTO CUSTLOG VALUES ('deleted a NY customer');
```

Whenever a New York customer is deleted from the CUSTOMER table, an entry in the log table CUSTLOG records the deletion.

# Granting Privileges across Levels

In Chapter 2, I described structured types as one kind of user-defined type (UDT). Much of the architecture of structured types is derived from the ideas of object-oriented programming. One of the ideas that comes out of that is the idea of a hierarchy, in which a type can have subtypes that derive some of their attributes from the type they come from (their supertype). In addition to those inherited attributes, they can also have attributes that are exclusively their own. There can be multiple levels of such a hierarchy, with the type at the bottom being called a leaf type.

A typed table is a table in which each row stored in the table is an instance of the associated structured type. A typed table has one column for each attribute of its associated structured type. The name and data type of the column are the same as the name and data type of the attribute.

As an example, suppose you are a creator of paintings that you sell through galleries. In addition to original works of art, you also sell signed, numbered,
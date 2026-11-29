```
prodcode=&{&prodcode},
price=&{&price}
{/sql}

/*---------------------------------------*/
/* set up an error section which executes if the INSERT
/* statement fails
/*---------------------------------------*/

{error}
<b>Add failed.
</b>
{/error}

/*---------------------------------------*/
/* set up a success section which executes if the INSERT statement
/* succeeds
/*---------------------------------------*/

{success}
<b>Entry added for "{$title}"
</b>
{/success}

{/update}
/*---------------------------------------*/
/* end the update section
/*---------------------------------------*/

</body>
</html>
```

# **SQL section**

SQL data manipulation statements including ALTER, CREATE, DELETE, DROP, INSERT, and UPDATE statements can be issued in the UPDATE section. INSERT and UPDATE statements may include either specific values or they may include variable references. In addition, all statements may include variable references substituting for column and table names.

**Tip:** It is possible to disable update actions by specifying a READONLY option in the htmSQL configuration file.

# **ERROR section**

An ERROR section includes one or more steps to be processed when an UPDATE section SQL statement fails. Failure is indicated by a nonzero return code.
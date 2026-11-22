through this section. Surprisingly, there is no PHP code at all in this particular part of the page. An HTML form sends the user to the editTable.php program.

```
<form action = "editTable.php"
method = "post">
<fieldset>
<h2>Edit / Delete table data</h2>
<label>Password</label>
<input type = "password"
name = "pwd"
value = "absolute" />
<select name = "tableName"
size = "5">
<option value = "agent">agents</option>
<option value = "specialty">specialties</option>
<option value = "operation">operations</option>
<option value = "agent_specialty">agent_specialty</option>
<option value = "storedQuery">storedQuery</option>
</select>
<button type = "submit">
edit table
</button>
</fieldset>
</form>
</body>
</html>
```

![](bbox=[0.08, 0.77, 0.2, 0.83])

To make debugging easier, I preloaded the password field with the appropriate password. In a production environment, you should, of course, leave the password field blank so the user cannot get into the system without the password.

# Building the viewQuery.php Program

When the user chooses a query, program control is sent to the viewQuery.php program. This program does surprisingly little on its own:
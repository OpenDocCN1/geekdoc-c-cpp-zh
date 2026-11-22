```
method = "post">
<fieldset class = "tiny">
<input type = "hidden"
       name = "tableName"
       value = "$tableName" />
<input type = "hidden"
       name = "keyName"
       value = "$keyName" />
<input type = "hidden"
       name = "keyVal"
       value = "$keyVal" />
<input type = "submit"
       value = "delete" />
</fieldset>
</form>
</td>
```

```
HERE;
```

```
//update: won't update yet, but set up edit form
$output .= <<< HERE
</td>
<form action = "editRecord.php"
     method = "post">
<fieldset class = "tiny">
<input type = "hidden"
       name = "tableName"
       value = "$tableName" />
<input type = "hidden"
       name = "keyName"
       value = "$keyName" />
<input type = "hidden"
       name = "keyVal"
       value = "$keyVal" />
<input type = "submit"
       value = "edit" />
</fieldset>
</form>
</td>
```
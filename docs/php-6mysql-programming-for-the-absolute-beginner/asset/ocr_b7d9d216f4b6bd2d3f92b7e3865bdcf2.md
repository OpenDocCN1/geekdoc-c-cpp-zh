```
HERE;
  } // end if
  $fieldNum++;
  ) // end while
  Output .= <<<HERE
  </dl>

  <input type = "hidden"
         name = "tableName"
         value = "$tableName">
  <button type = "submit">
  add record
  </button>
  </fieldset>
  </form>
```

```
HERE;

  return $output;
} // end tOAdd
```

The INSERT statement that this function creates uses NULL as the primary key value, because all tables in the system are set to AUTO_INCREMENT. I used the same regular expression trick as in smartRToEdit() to recognize foreign key references. If they exist, I built a drop-down list with fieldToList() to display all possible values for that field and send an appropriate key. Any field not recognized as a primary or foreign key will have an ordinary textbox.

# Processing an Added Record

The tOAdd() function sends its results to processAdd.php, which reorganizes the data much like updateRecord.php. The field names and values are converted to arrays, which are passed to the procAdd() function.

```
function procAdd($tableName, $fields, $vals){
  //generates INSERT query, applies to database
  global $dbConn;

  $output = "";
  $query = "INSERT into $tableName VALUES (";
```
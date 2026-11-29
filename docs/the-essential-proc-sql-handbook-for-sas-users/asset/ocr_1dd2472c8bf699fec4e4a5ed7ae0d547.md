into the *dsn* text entry box to the variable *newname* using dot notation. When the string is entered, it forms the value for the *text* attribute of the *dsn* text entry object.

Tip: Dot notation is used to access the attribute of an SCL object using the general form:

```
object_name.attribute_name
```

The EXIST function is used to check for the existence of a table in the bluesky library with the same name. If the table does not exist, the table is created in the bluesky library by the NEW function. The *Bluesky orders* table serves as the model for the structure of the new table and the variable *norec* controls the number of empty rows that are created in the table. Details on the NEW and EXIST functions are available in the *SAS Component Language: Reference*.

A message indicating whether the table exists or a new table has been created is displayed in the message text entry box. Dot notation is used to assign the text attribute of the message object to an appropriate message.

Tip: The MAIN section of an SCL program executes each time the CREATE button in the associated FRAME is selected. The *newname* variable is initialized here instead of in the INIT section so that the *newname* variable is updated with the current table name in the *dsn* text box each time the MAIN section executes.

# TERM section

The final stage of an SCL program is the TERM section. In this phase of processing, SAS data sets and external files are updated and closed and created SCL lists and objects are deleted. In addition, SCL variable values can be exported to macro variables for use in other programs.

In our FRAME SCL example, the TERM section does not contain any statements. In this situation, the TERM section is optional.

# SQL statements in an SCL program

SQL statements can be used within a SUBMIT block in an SCL program. The statements contained in the block can be passed directly to the SQL procedure, eliminating the need for a PROC SQL or a QUIT statement.

Several options are available in the opening SUBMIT statement including CONTINUE and STATUS. The CONTINUE option causes processing to pass back to the SCL program after the statements within the block have been executed. Processing restarts at the first SCL statement after the endsubmit statement. The STATUS option gives a message showing the status of the submit block.
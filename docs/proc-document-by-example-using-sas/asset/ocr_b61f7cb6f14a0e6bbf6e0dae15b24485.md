# Replaying Output with Temporary Formats

As long as templates and styles have not been altered, the replayed output will look exactly like the output that was produced from the original code. However, if the output needs specific formats to be displayed correctly, some care is necessary. Consider the following example, which saves and replays a document with a temporary format.

When temporary formats are used to create output, they are saved along with the data into the document itself. However, they are saved *invisibly*, and the user does not have access to them explicitly in the document tree.

Program 5.11 demonstrates how formats are managed during document replay.

```
Program 5.11: Saving a Document with a Temporary Format work.dummy
proc format;
value $dummmy 'F'='I'
M='O';
run;
ods document name=mylib.smaller(write);
proc sql;
select sex format=$dummmy.,name,age,height
from sashelp.class
order by name;
quit;
ods document close;
```

Output 5.9: A Partial Listing

# The SAS System

| Sex | Name | Age | Height |
|---|---|---|---|
| 0 | Alfred | 14 | 69 |
| 1 | Alice | 13 | 56.5 |
| 1 | Barbara | 13 | 65.3 |
| 1 | Carol | 14 | 62.8 |
| 0 | Henry | 14 | 63.5 |
| 0 | James | 12 | 57.3 |

For this example, Write mode is used to ensure that there is only one object in the document.

Close SAS and reopen it so that the temporary format $dummmy. is no longer defined. Then run the replay code in Program 5.12. Alternatively, if you know how, just delete the temporary format from the format catalog.

```
Program 5.12: Replaying a Document with a Temporary Format
proc document name=mylib.smaller;
replay;
run;
quit;
```
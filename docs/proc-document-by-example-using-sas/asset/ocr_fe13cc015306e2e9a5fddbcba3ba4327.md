| dt | open | close |
|---|---|---|
| 05/04/2012 | 18.447 | 18.07 |
| 04/27/2012 | 18.187 | 18.46 |
| 04/20/2012 | 17.472 | 17.615 |
| 04/13/2012 | 17.329 | 17.199 |
| 04/06/2012 | 18.083 | 17.42 |
| 03/30/2012 | 17.992 | 18.044 |
| 03/23/2012 | 17.888 | 17.654 |
| 03/16/2012 | 18.005 | 18.148 |

If you want to further enhance your template, you can do so, and the replay will automatically reflect your changes, because the template resides in the template store, not in the document itself. When using the template in conjunction with an ODS document, it’s not necessary to re-run the ODS in the DATA step. It’s simply a matter of changing the template and replaying the output.

If you plan a more elaborate redesign of the table, it may be easier to export the table to a data set using the OUTPUT destination, and then reshape and reformat the table using DATA step code, new templates, new formats, or all of the above.

# Program 11.22: Outputs the weekly_prices Object to a Data Set

```
ods output weekly_prices=tmp_prices; ①
proc dataset name=import_test;
   dir dataset;
   replay / dest=output;
   run;
   quit;
ods output close;
```

+   ① Recall from Chapter 8, “Exporting to Data Sets” that the OUTPUT destination requires an ODS object name and a SAS data set name. Since the object FILEPRINT1#1 was renamed to WEEKLY_PRICES#1, the ODS OUTPUT statement must specify the NAME= option as WEEKLY_PRICES.

For details about other template attributes, see one of the many references to templates in this chapter. The document facility and templates make a powerful pair because the document facility lets you store or defer your style decisions until a later time. Conversely, with the document, it’s easy to test changes to a template without having to re-run any of the original analysis that produced the output.
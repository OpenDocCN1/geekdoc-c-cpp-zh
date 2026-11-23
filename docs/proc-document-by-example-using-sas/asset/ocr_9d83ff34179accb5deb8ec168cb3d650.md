# The SASEDOC Engine and Sequence Numbers

The SASEDOC engine creates views of the data sets in a document path, but includes only the most recent sequence number. If you need to see an earlier sequence number, use the DOC_SEQNO= option. Examples of the DOC_SEQNO will be covered shortly.

It is a bit tricky to create a situation where you would require DOC_SEQNO. Typically, if you rely exclusively on folders that were created by SAS procedures, you would rarely encounter a situation where you would be required to use DOC_SEQNO.

Program 8.7 showed an example of how a folder can contain several output objects with the same name, necessitating multiple sequence numbers. The path new_exhibits\sgpanel contains three graphs named sgpanel. The DOC_SEQNO option is necessary to see all of them.

Output 8.18: The Graph Example from SASHELP.CARS

| Listing of: \\Mylib.Quickstart\\new_exhibits\\#1\\Sgpanel#1 |
| Order by: Insertion |
| Number of levels: 1 |
| Obs | Path | Type |
| 1 | SGPanel#1 | Graph |
| 2 | SGPanel#2 | Graph |
| 3 | SGPanel#3 | Graph |

Program 8.21 creates the SASEDOC library corresponding to this directory.

Program 8.21: Viewing a Directory with Only One ODS Name

```
libname graphme sasdoc 'mylib.quickstart\\new_exhibits\\sgpanel';
proc datasets lib=graphme;
quit;
ods html close;
```

In Output 8.19 there is only one data set named SGPANEL, even though there are three objects in the directory. The label for the data set SGPANEL shows that this is the graph for VEHICLE_TYPE=WAGON.

Output 8.19: SASEDOC View of GRAPHME Library
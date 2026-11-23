following output shows the performance improvements offered by an index). The general rule that the SQL processor adheres to is that when a table is relatively small (usually fewer than three pages), there is no real advantage to using an index. In fact, using an index with a small table can actually degrade performance levels because in these situations sequential processing would be just as fast as using an index.

# Results

| Data Set Name | WORK.INVENTORY | Observations | 7 |
| Member Type | DATA | Variables | 5 |
| Engine | V9 | Indexes | 0 |
| Created | Wed, Sep 04, 2013 08:43:16 AM | Observation Length | 20 |
| Last Modified | Wed, Sep 04, 2013 08:43:16 AM | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | wlatin1 Western (Windows) | | |

| Data Set Page Size | 4096 |
| Number of Data Set Pages | 1 |
| First Data Page | 1 |
| Max Obs per Page | 202 |
| Obs in First Data Page | 7 |
| Number of Data Set Repairs | 0 |
| Filename | C:\\Users\\KPL\\AppData\\Local\\Temp\\SAS Temporary Files\\_TD5444_KPLPC_Inventory.sas7bdat |
| Release Created | 9.0301M0 |
| Host Created | X32_V8PRO |

| # | Variable | Type | Len | Format | Informat | Label |
| 4 | invcat | Num | 6 | DOLLAR10.2 | | Inventory Cost |
| 2 | invqty | Num | 3 | | | Inventory Quantity |
| 5 | manum | Num | 3 | | | Manufacturer Number |
| 3 | orddate | Num | 4 | MMDDYY10. | MMDDYY10. | Date Inventory Last Ordered |
| 1 | prodnum | Num | 3 | | | Product Number |
| Function | Returns |
|---|---|
| INTNX('WEEK','01JAN1960'd,1) | 2 (Sunday, Jan 3, 1960) |
| INTNX('WEEK','01JAN1960'd,1,'MIDDLE') | 5 (Wednesday, Jan 6, 1960) |
| INTNX('WEEK.4','01JAN1960'd,1) | 5 (Wednesday, Jan 6, 1960) |
| INTNX('WEEK2','01JAN1960'd,1) | 9 (Sunday, Jan 10, 1960) |
| INTNX('QTR','01JAN2003'd,1) | 15796 (Tuesday, April 1, 2003) |
| INTNX('YEAR.3','01JAN2003'd,1) | 15765 (Saturday, March 1, 2003) |
| INTNX('YEAR.3','01JAN2003'd,2) | 16131 (Monday, March 1, 2004) |
| INTNX('YEAR','01JUN2003'd,1) | 16071 (Thursday, January 1, 2004) |
| INTNX('YEAR','01JUN2003'd,2) | 16437 (Saturday, January 1, 2005) |
| INTNX('YEAR4.11','01JAN2003'd,1) | 16376 (Monday, November 1, 2004) |
| INTNX('DTMONTH',DT1,3) | 7862400 (01APR06:00:00:00) |
| INTNX('HOUR','9:15:09'T,2) | 39600 (11:00:00) |
| INTNX('YEAR','15JAN1960'D,-1) | -365 (January 1, 1959) |

# Some examples demonstrating the SAMEDAY alignment

Date = '10May2005'd (Tuesday). Return values are formatted.

| Function | Returns |
|---|---|
| INTNX('week',Date,1,'sameday') | 17May2005 (Tuesday) |
| INTNX('month',Date,1,'sameday') | 10Jun2005 (Friday) |
| INTNX('year',Date1,1,'sameday') | 10May2006 (Wednesday) |
| INTNX('weekday','7May2005'd,1,'sameday'). Note: this is a Saturday | 09May2005 (Monday) |
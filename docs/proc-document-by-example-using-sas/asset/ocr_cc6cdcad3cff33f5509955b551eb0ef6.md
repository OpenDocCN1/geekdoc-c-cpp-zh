# Data Set Used

The data set used is YOGURT, a graph of weekly stock prices of a publically traded dairy products company. Each row in the data set is associated with one week of trading. The variables are DT, the start of the trading week, OPEN, the opening price for the week, and CLOSE, the closing price. The actual stock price values are fictitious.

To assign a template to a data set, you must use ODS in the DATA step while the document is open. Take care that the columns used for the PUT _ODS_ statement match the template declared in the FILE PRINT ODS statement, or you might find columns are missing from your output.

```
Program 11.21: Using ODS in the Data Set with a Custom Template
ods document name=import_test(write);
ods html file="ohno.html";
data _null_;
set yogurt;
file print ods=(template="user.tables.tricolor"
columns=[blue=dt (generic=on)
white=open (generic=on)
red=close (generic=on));
put _ods_;
run;
proc datasets;
ods document close;
proc document name=import_test;
dir datastep;
rename fileprint#1 to weekly_prices;
setlabel weekly_prices 'For first half of 2012 through May 4';
list / details;
list;
run;
replay;
quit;
ods html close;
```

In addition to importing the data, it is good practice to label your document, and rename the fileprint object. The actual pathname for DATASTEP procedure output might vary. It will always start with the word 'fileprint' but the number may vary depending on how many ODS in the DATA step programs you have already run in your session. So, it is important to review your listing. Yours might be named fileprint=>#1 if you have previously used ODS in the DATA step prior to running this program. It's usually wise to quickly rename the fileprint object to something that is easier to remember.

The listing is shown as output 11.8. The table has been imported along with the template user.tables.tricolor.

# Output 11.10: Listing and Replay of a Table with a User-Defined Template

| Path | Type | Size in Bytes | Created | Modified | Symbolic Link | Template | Label |
|---|---|---|---|---|---|---|---|
| \Datastep#1\weekly_prices#1 | Table | 541 | 06MAY2012:21:59:03 | 06MAY2012:21:59:03 | | user.tables.tricolor | For first half of 2012 through May 4 |
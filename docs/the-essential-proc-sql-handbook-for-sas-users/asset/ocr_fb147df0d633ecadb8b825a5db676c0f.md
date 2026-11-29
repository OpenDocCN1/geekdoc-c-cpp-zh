```
```sas
/* Execute the MAIN section of the program*/

MAIN:

  /* Open the table in read-only mode and check that it opens
     (return code > 0) */

  datasets = open('bluesky.DATLIST','I');
  if datasets >0 then

  do;

  /* Obtain attribute information from the table including the
     number of observations and the variable number for the Member
     Name column*/

     nv = attr(datasets,'NOBS');
     namenum=varnum(datasets,'MEMNAME');

  /* Create an empty list*/

     tablist=makelist();

  /* Loop through the observations in the table. Fetch the
     current
     observation, obtain the value of the Member Name column and
     insert
     it into the list*/

  do i = 1 to nv;

     var = fetchobs(datasets,i);
     tabname = getvarc(datasets,namenum);
     rc = insertc(tablist,tabname,1);

  end;

  /* Associate the displayed list with the items from the table*/

  tables.items=tablist;

  /* Close the table and delete the created list*/

  rc = close(datasets);
  rc = dellist(tablist);
end;
```
```
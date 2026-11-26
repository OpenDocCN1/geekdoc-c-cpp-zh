The DO statement creates the index variable x and assigns it the values of 8, 9, and 10. The assignment statement assigns the name of a raw data file to readfile using the current value of x and the PUT function, which concatenates the values of x with the text strings c:\data\month and .dat. The COMPRESS function removes blank spaces from the values of readfile.

4. If the current date is March 30, 2003, which table correctly shows the corresponding values of the variables y1, y2, y3, and nextfile?

```
data work.quarter (drop=monthnum midmon lastmon);
   y3=year(today());
   y2=y3-1;
   y1=y3-2;
   do i = y3, y2, y1;
      nextfile="c:\data\Y"||put(i,4.)||".dat";
      do until (lastobs);
         infile temp filevar=nextfile
            end=lastobs;
      end-lastobs;
      Input Flight $ Origin $ Dest $
         Date : date9.;
      output;
   end;
   stop;
run;
```

a.

| When i= | nextfile= |
|---|---|
| y1 | c:\data\Y2001.dat |
| y2 | c:\data\Y2002.dat |
| y3 | c:\data\Y2003.dat |

b.

| When i= | nextfile= |
|---|---|
| y1 | Y2001.dat |
| y2 | Y2002.dat |
| y3 | Y2003.dat |

c.

| When i= | nextfile= |
|---|---|
| y1 | c:\data\Y2003.dat |
| y2 | c:\data\Y2002.dat |
| y3 | c:\data\Y2001.dat |
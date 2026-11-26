| Year | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| 1998 | 108645734 | 147656369 | 202158055 | 41160707 | 264294440 | 267135485 |
| 1999 | 85730444 | 74168740 | 39955768 | 312654811 | 318149340 | 187270927 |
| | Jul | Aug | Sep | Oct | Nov | Dec |
| | 196728648 | 236996122 | 112413744 | 125401565 | 72551855 | 136042505 |
| | 208694865 | 83456868 | 286846554 | 275721406 | 230488351 | 24901752 |
| | 123394421 | 34273985 | 151565752 | 141528519 | 178043261 | 181668256 |

The IF-THEN statement specifies that the Targets array is loaded only once, during the first iteration of the DATA step. The DO loop executes three times, once for each observation in Sasuser.Ctargets.

The ARRAY statement within the DO loop creates the Mth array, which will be used to store the elements from Sasuser.Ctargets. The dimensions of the Mth array are specified using an asterisk, which enables SAS to automatically count the array elements.

> Note: If you use an asterisk to specify the dimensions of an array, you must list the array elements. You cannot use an asterisk to specify an array's dimensions if the elements of the array are specified with the _TEMPORARY_ keyword.

The array elements Jan through Dec are listed using a double hyphen ( - ). The double hyphen ( - ) is used to read the specified values based on their positions in the PDV instead of alphabetically.

```
data work.lookup1;
   array Targets{1997:1999,12} _temporary_;
   if n _1 then do i = 1 to 3;
      set sasuser.ctargets;
      array Mth{*} Jan--Dec;
      do j = 1 to dim(Jan);
         Targets{year,j}=mth{j};
      end;
   end;
   set sasuser.monthum(keep=salemon recargo montho);
   year=input(substr(salemon,4),4.);
   Ctarget-targets{year,montho};
   format ctarget dollar15.2;
   run;
```

The following table shows the values in the Mth array after the first iteration of the DO loop.

# Table 16.6 Table Representation of Mth Array (after the first iteration of the DO loop)

| Jan | Feb | Mar... | ...Oct | Nov | Dec |
|---|---|---|---|---|---|
| 192284420 | 86376721 | 260386468 | 125401565 | 72551855 | 136042505 |
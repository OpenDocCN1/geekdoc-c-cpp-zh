# Sample Programs

# Using a Multidimensional Array

```
data work.wndchill (drop = column row);
 array WC{4,2} _temporary_
 (-22,-16,-28,-22,-32,-26,-35,-29);
 set sasuser.flights;
 row = round(wspeed,5)/5;
 column = (round(temp,5)/5)+3;
 WindChill = wc{row,column};
 run;
```

# Using Stored Array Values

```
data work.lookkup1;
 array Targets{1997:1999,12} _temporary_;
 if _n_=1 then do i = 1 to 3;
 set sasuser.ctargets;
 array Mth{*} Jan--Dec;
 do j=1 to dim(mth);
 targets{year,j}=mth{j};
 end;
 end;
 set sasuser.monthsum(keep=salemon revcargo monthno);
 year=input(substr(salemon,4),4.);
 Ctarget=targets{year,monthno};
 format ctarget dollar15.2;
 run;
```

# Using PROC TRANSPOSE and a Merge

```
proc transpose data=sasuser.ctargets
 out=work.ctarget2
 name=Month
 prefix=Ctarget;
 by year;
 run;
```

```
proc sort data=work.ctarget2;
 by year month;
 run;
```

```
data work.mnthsum2;
 set sasuser.monthsum(keep=SaleMon RevCargo);
 length Month $ 8;
 Year=input(substr(SaleMon,4),4.);
 Monthsubstr(SaleMon,1,1)
 ||lowcase(substr(SaleMon,2,2));
 run;
```

```
proc sort data=work.mnthsum2;
 by year month;
 run;
```
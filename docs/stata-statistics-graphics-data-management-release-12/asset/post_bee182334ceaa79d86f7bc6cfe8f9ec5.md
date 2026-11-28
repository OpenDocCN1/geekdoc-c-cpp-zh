
## [M-5] cvpermute() — Obtain all permutations

### Syntax

```
info = cvpermutesetup(real colvector V [, real scalar unique])
```

```
real colvector cvpermute(info)
```

where info should be declared transpose.

### Description

cvpermute() returns all permutations of the values of column vector V, one at a time. If V = (1\2\3), there are six permutations and they are (1\2\3), (1\3\2), (2\1\3), (2\3\1), (3\1\2), and (3\2\1). If V = (1\2\1), there are three permutations and they are (1\1\2), (1\2\1), and (2\1\1).

Vector V is specified by calling cvpermutesetup().

```
info = cvpermutesetup(V)
```

info holds information that is needed by cvpermute() and it is info, not V, that is passed to cvpermute(). To obtain the permutations, repeated calls are made to cvpermute() until it returns J(0,1,.).

```
info = cvpermutesetup(V)
while ((cvpermute(info)) != J(0,1,.)) {
    ...
}
```

Column vector p will contain a permutation of V.

cvpermutesetup() may be specified with one or two arguments:

```
info = cvpermutesetup(V)
info = cvpermutesetup(V, unique)
```

unique is usually not specified. If unique is specified, it should be 0 or 1. Not specifying unique is equivalent to specifying unique = 0. Specifying unique = 1 states that the elements of V are unique or, at least, are to be treated that way.

When the arguments of V are unique—for instance, V = (1\2\3)—specifying unique = 1 will make cvpermute() run faster. The same permutations will be returned, although usually in a different order.

When the arguments of V are not unique—for instance, V = (1\2\1)—specifying unique = 1 will make cvpermute() treat them as if they were unique. With unique = 0, there are three permutations of (1\2\1). With unique = 1, there are six permutations, just as there are with (1\2\3).

### Remarks

### Example 1

You have the following data:

| v1 | v2 |
|---|---|
| 22 | 29 |
| 17 | 33 |
| 21 | 26 |
| 20 | 32 |
| 16 | 35 |

You wish to do an exact permutation test for the correlation between v1 and v2.

That is, you wish to (1) calculate the correlation between v1 and v2—call that value r—and then (2) calculate the correlation between v1 and v2 for all permutations of v1, and count how many times the result is more extreme than r.

For the first step,

```
: X = (22, 29 \
> 17, 33 \
> 21, 26 \
> 20, 32 \
> 16, 35)
:
: correlation(X)
[symmetric]
                 1        2
  +---------------------+
1 |  1                |
2 |  -.8468554653   1  |
  +---------------------+
```

The correlation is –.846855. For the second step,

```
: V1 = X[1]
: V2 = X[,2]
: num = den = 0
: info = cvpermutesetup(V1)
: while ((V1=cvpermute(info))' != J(0,1,.)) {
>   rho = correlation((V1,V2))[2,1]
>   if (rho<=-.8468 | rho>=.8468) num++
>   den++
> }
: (num, den, num/den)
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 13 | 120 | .108333333 |

Of the 120 permutations, 13 (10.8%) were outside .846855 or –.846855.

### Example 2

You now wish to do the same thing but using the Spearman rank-correlation coefficient. Mata has no function that will calculate that, but Stata has a command that does—see [R] spearman—so we will use the Stata command as our subroutine.

This time, we will assume that the data have been loaded into a Stata dataset:

```
. list

      var1   var2
 1.     22     29
 2.     17     33
 3.     21     26
 4.     20     32
 5.     16     35
```

For the first step,

```
. spearman var1 var2

Number of obs =       5
Spearman's rho =   -0.9000
Test of Ho: var1 and var2 are independent
    Prob > |t| =       0.0374
```

For the second step,

```
. mata
------------------------------------------------- mata (type end to exit) -----
: V1 = st_data(., "var1")
: info = cvpermutesetup(V1)
: num = den = 0
: while ((V1=cvpermute(info)) != J(0,1,.)) {
>     st_store(., "var1", V1)
>     rho = spearman("var1", "var2")
>     if (rho >= .9 | rho <= -.9) num++
>     den++
> }
: (num, den, num/den)
             1        2         3
   1     2      120  .0166666667
```

Only two of the permutations resulted in a rank correlation of at least .9 in magnitude.

In the code above, we obtained the rank correlation from r(rho) which, we learned from [R] spearman, is where spearman stores it.

Also note how we replaced the contents of var1 by st_store(). Our code leaves the dataset changed and so could be improved.

### Conformability

```
cvpermutesetup(V, unique):
    V:      n x 1
    unique: 1 x 1         (optional)
          1 x L
```

```
cvpermute(info):
    info:   1 x L
    result: n x 1 or 0 x 1
```

where

L = \begin{cases} 3 & \text{if } n = 0 \\ 4 & \text{if } n = 1 \\ (n+3)(n+2)/2 - 6 & \text{otherwise} \end{cases}

The value of L is not important except that the info vector returned by cvpermutesetup() and then passed to cvpermute() consumes memory. For instance, memory (8 * L)

| n | L | Total memory (8 * L) |
|---|---|---|
| 5 | 22 | 176 bytes |
| 10 | 72 | 576 |
| 50 | 1,372 | 10,560 |
| 100 | 5,247 | 41,976 |
| 1,000 | 502,497 | 4,019,976 |

### Diagnostics

cvpermute() returns J(0, 1, .) when there are no more permutations.

### Also see

[M-4] statistical — Statistical functions

## [M-5] date() — Date and time manipulation

### Syntax

```
tc = clock(strdatetime, pattern [, year])
tc = mdyms(month, day, year, hour, minute, second)
tc = hms(h, hour, minute, second)
tc = hms(hour, minute, second)
hour = hh(tc)
minute = mm(tc)
second = ss(tc)
td = dofc(tc)

rC = Cofc(tc)
rC = Clock(strdatetime, pattern [, year])
rC = Cmdyms(month, day, year, hour, minute, second)
rC = Cdhms(id, hour, minute, second)
rC = Chms(hour, minute, second)
hour = hhC(rC)
minute = mmC(rC)
second = ssC(rC)
td = dofC(rC)
rC = cofC(tc)

td = date(strdate, dpattern [, year])
td = mdy(month, day, year)
rv = yw(year, week)
m = ym(year, month)
tq = yq(year, quarter)
th = yh(year, half)
tc = cofd(id)
rC = Cofd(td)
```

```
td = dofb(tb, "calendar*")
tb = bofd("calendar", td)

month = month(td)
day = day(td)
year = year(td)
dow = dow(td)
week = week(td)
quarter = quarter(td)
half = halfyear(td)
doy = doy(td)

ty = yearly(strdate, ypattern [, year])
ty = yofd(td)
td = dofy(ty)

th = halfyearly(strhdate, hpattern [, year])
th = hofd(td)
td = dofh(th)

tq = quarterly(strqdate, qpattern [, year])
tq = qofd(td)
td = dofq(tq)

tm = monthly(strmdate, mpattern [, year])
tm = mofd(td)
td = dofm(tm)

tw = weekly(strwdate, wpattern [, year])
tw = wofd(td)
td = dofw(tw)
```

```
hours = hours(ms)
minutes = minutes(ms)
seconds = seconds(ms)
ms = msofhours(hours)
ms = msofminutes(minutes)
ms = msofseconds(seconds)
```

where

- **tc:** number of milliseconds from 01jan1960 00:00:00.000, unadjusted for leap seconds
- **tC:** number of milliseconds from 01jan1960 00:00:00.000, adjusted for leap seconds
- **strdatetime:** string-format date, time, or date/time, e.g., "15jan1992", "1/15/1992", "1*15*1992", "9:15", "13:42", "1*42 p.m.", "January 15, 1992", "15jan1992 9:15", "1/15/1992 13:42", "15-1-1992 1:42 p.m.", "January 15, 1992 1:42:15.002 pm"
- **pattern:** order of month, day, year, hour, minute, and seconds in strdatetime, plus optional default century, e.g., "MDYhms" (meaning day, month, year, hour, minute, second), "DMYhm", "MDYm", "hmDMY", "hmDY", "hms", "hm", "MDY", "MD19Y", "MDY20Yhm"
- **td:** number of days from 01jan1960
- **tb:** business date (days)
- **calendar:** string scalar containing calendar name or %tb format
- **strdate:** string-format date, e.g., "15jan1992", "1/15/1992", "1*15-1992", "January 15, 1992"
- **dpattern:** order of month, day, and year in strdate, plus optional default century, e.g., "DMY" (meaning day, month, year), "MDY", "MD19Y"
- **hour:** hour, 0–23
- **minute:** minute, 0–59
- **second:** second, 0.000–59.999 (maximum 60.999 in case of leap second)
- **month:** month number, 1–12
- **day:** day-of-month number, 1–31
- **year:** year, e.g., 1942, 1995, 2008
- **week:** week within year, 1–52
- **quarter:** quarter within year, 1–4
- **half:** half within year, 1–2
- **dow:** day of week, 0–6, 0 = Sunday
- **doy:** day within year, 1–366


| Case | a | b | c | Expected Output |
| --- | --- | --- | --- | --- |
| 109 | 200 | 2 | 199 | Scalene |
| 110 | 200 | 2 | 200 | Isosceles |
| 111 | 200 | 100 | 1 | Not a Triangle |
| 112 | 200 | 100 | 2 | Not a Triangle |
| 113 | 200 | 100 | 100 | Not a Triangle |
| 114 | 200 | 100 | 199 | Scalene |
| 115 | 200 | 100 | 200 | Isosceles |
| 116 | 200 | 199 | 1 | Not a Triangle |
| 117 | 200 | 199 | 2 | Scalene |
| 118 | 200 | 199 | 100 | Scalene |
| 119 | 200 | 199 | 199 | Isosceles |
| 120 | 200 | 199 | 200 | Isosceles |
| 121 | 200 | 200 | 1 | Isosceles |
| 122 | 200 | 200 | 2 | Isosceles |
| 123 | 200 | 200 | 100 | Isosceles |
| 124 | 200 | 200 | 199 | Isosceles |
| 125 | 200 | 200 | 200 | Equilateral |

## 5.5.2 Test Cases for the NextDate Function

| Case | Month | Day | Year | Expected Output |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1812 | January 2, 1812 |
| 2 | 1 | 1 | 1813 | January 2, 1813 |
| 3 | 1 | 1 | 1912 | January 2, 1912 |
| 4 | 1 | 1 | 2011 | January 2, 2011 |
| 5 | 1 | 1 | 2012 | January 2, 2012 |
| 6 | 1 | 2 | 1812 | January 3, 1812 |
| 7 | 1 | 2 | 1813 | January 3, 1813 |
| 8 | 1 | 2 | 1912 | January 3, 1912 |
| 9 | 1 | 2 | 2011 | January 3, 2011 |
| 10 | 1 | 2 | 2012 | January 3, 2012 |
| 11 | 1 | 15 | 1812 | January 16, 1812 |
| 12 | 1 | 15 | 1813 | January 16, 1813 |
| 13 | 1 | 15 | 1912 | January 16, 1912 |
| 14 | 1 | 15 | 2011 | January 16, 2011 |
| 15 | 1 | 15 | 2012 | January 16, 2012 |
| 16 | 1 | 30 | 1812 | January 31, 1812 |
| 17 | 1 | 30 | 1813 | January 31, 1813 |
| 18 | 1 | 30 | 1912 | January 31, 1912 |
| 19 | 1 | 30 | 2011 | January 31, 2011 |
| 20 | 1 | 30 | 2012 | January 31, 2012 |

## Table 5.3 Worst-Case Test Cases (Continued)

| Case | Month | Day | Year | Expected Output |
| --- | --- | --- | --- | --- |
| 21 | 1 | 31 | 1812 | February 1, 1812 |
| 22 | 1 | 31 | 1813 | February 1, 1813 |
| 23 | 1 | 31 | 1912 | February 1, 1912 |
| 24 | 1 | 31 | 2011 | February 1, 2011 |
| 25 | 1 | 31 | 2012 | February 1, 2012 |
| 26 | 2 | 1 | 1812 | February 2, 1812 |
| 27 | 2 | 1 | 1813 | February 2, 1813 |
| 28 | 2 | 1 | 1912 | February 2, 1912 |
| 29 | 2 | 1 | 2011 | February 2, 2011 |
| 30 | 2 | 1 | 2012 | February 2, 2012 |
| 31 | 2 | 2 | 1812 | February 3, 1812 |
| 32 | 2 | 2 | 1813 | February 3, 1813 |
| 33 | 2 | 2 | 1912 | February 3, 1912 |
| 34 | 2 | 2 | 2011 | February 3, 2011 |
| 35 | 2 | 2 | 2012 | February 3, 2012 |
| 36 | 2 | 15 | 1812 | February 16, 1812 |
| 37 | 2 | 15 | 1813 | February 16, 1813 |
| 38 | 2 | 15 | 1912 | February 16, 1912 |
| 39 | 2 | 15 | 2011 | February 16, 2011 |
| 40 | 2 | 15 | 2012 | February 16, 2012 |
| 41 | 2 | 30 | 1812 | error |
| 42 | 2 | 30 | 1813 | error |
| 43 | 2 | 30 | 1912 | error |
| 44 | 2 | 30 | 2011 | error |
| 45 | 2 | 30 | 2012 | error |
| 46 | 2 | 31 | 1812 | error |
| 47 | 2 | 31 | 1813 | error |
| 48 | 2 | 31 | 1912 | error |
| 49 | 2 | 31 | 2011 | error |
| 50 | 2 | 31 | 2012 | error |
| 51 | 6 | 1 | 1812 | June 1, 1812 |
| 52 | 6 | 1 | 1813 | June 1, 1813 |
| 53 | 6 | 1 | 1912 | June 2, 1912 |
| 54 | 6 | 1 | 2011 | June 2, 2011 |
| 55 | 6 | 1 | 2012 | June 2, 2012 |
| 56 | 6 | 2 | 1812 | June 3, 1812 |
| 57 | 6 | 2 | 1813 | June 3, 1813 |
| 58 | 6 | 2 | 1912 | June 3, 1912 |
| 59 | 6 | 2 | 2011 | June 3, 2011 |
| 60 | 6 | 2 | 2012 | June 3, 2012 |
| 61 | 6 | 15 | 1812 | June 16, 1812 |
| 62 | 6 | 15 | 1813 | June 16, 1813 |
| 63 | 6 | 15 | 1912 | June 16, 1912 |
| 64 | 6 | 15 | 2011 | June 16, 2011 |
| 65 | 6 | 15 | 2012 | June 16, 2012 |
| 66 | 6 | 30 | 1812 | July 1, 1812 |
| 67 | 6 | 30 | 1813 | July 1, 1813 |
| 68 | 6 | 30 | 1912 | July 1, 1912 |
| 69 | 6 | 30 | 2011 | July 1, 2011 |
| 70 | 6 | 30 | 2012 | July 1, 2012 |
| 71 | 6 | 31 | 1812 | error |
| 72 | 6 | 31 | 1813 | error |
| 73 | 6 | 31 | 1912 | error |
| 74 | 6 | 31 | 2011 | error |
| 75 | 6 | 31 | 2012 | error |
| 76 | 11 | 1 | 1812 | November 2, 1812 |
| 77 | 11 | 1 | 1813 | November 2, 1813 |
| 78 | 11 | 1 | 1912 | November 2, 1912 |
| 79 | 11 | 1 | 2011 | November 2, 2011 |
| 80 | 11 | 1 | 2012 | November 2, 2012 |
| 81 | 11 | 2 | 1812 | November 3, 1812 |
| 82 | 11 | 2 | 1813 | November 3, 1813 |
| 83 | 11 | 2 | 1912 | November 3, 1912 |
| 84 | 11 | 2 | 2011 | November 3, 2011 |
| 85 | 11 | 2 | 2012 | November 3, 2012 |
| 86 | 11 | 15 | 1812 | November 16, 1812 |
| 87 | 11 | 15 | 1813 | November 16, 1813 |
| 88 | 11 | 15 | 1912 | November 16, 1912 |
| 89 | 11 | 15 | 2011 | November 16, 2011 |
| 90 | 11 | 15 | 2012 | November 16, 2012 |
| 91 | 11 | 30 | 1812 | December 1, 1812 |
| 92 | 11 | 30 | 1813 | December 1, 1813 |
| 93 | 11 | 30 | 1912 | December 1, 1912 |
| 94 | 11 | 30 | 2011 | December 1, 2011 |
| 95 | 11 | 30 | 2012 | December 1, 2012 |
| 96 | 11 | 31 | 1812 | error |
| 97 | 11 | 31 | 1813 | error |
| 98 | 11 | 31 | 1912 | error |
| 99 | 11 | 31 | 2011 | error |
| 100 | 11 | 31 | 2012 | error |
| 101 | 12 | 1 | 1812 | December 2, 1812 |
| 102 | 12 | 1 | 1813 | December 2, 1813 |
| 103 | 12 | 1 | 1912 | December 2, 1912 |
| 104 | 12 | 1 | 2011 | December 2, 2011 |
| 105 | 12 | 1 | 2012 | December 2, 2012 |
| 106 | 12 | 2 | 1812 | December 3, 1812 |
| 107 | 12 | 2 | 1813 | December 3, 1813 |
| 108 | 12 | 2 | 1912 | December 3, 1912 |
| 109 | 12 | 2 | 2011 | December 3, 2011 |
| 110 | 12 | 2 | 2012 | December 3, 2012 |
| 111 | 12 | 15 | 1812 | December 16, 1812 |
| 112 | 12 | 15 | 1813 | December 16, 1813 |
| 113 | 12 | 15 | 1912 | December 16, 1912 |
| 114 | 12 | 15 | 2011 | December 16, 2011 |
| 115 | 12 | 15 | 2012 | December 16, 2012 |
| 116 | 12 | 30 | 1812 | December 31, 1812 |
| 117 | 12 | 30 | 1813 | December 31, 1813 |
| 118 | 12 | 30 | 1912 | December 31, 1912 |
| 119 | 12 | 30 | 2011 | December 31, 2011 |
| 120 | 12 | 30 | 2012 | December 31, 2012 |
| 121 | 12 | 31 | 1812 | January 1, 1813 |
| 122 | 12 | 31 | 1813 | January 1, 1814 |
| 123 | 12 | 31 | 1912 | January 1, 1913 |
| 124 | 12 | 31 | 2011 | January 1, 2012 |
| 125 | 12 | 31 | 2012 | January 1, 2013 |

## 5.5.3 Test Cases for the Commission Problem

Instead of going through 125 boring test cases again, we will look at some more interesting test cases for the commission problem. This time, we will look at boundary values for the output range, especially near the threshold points of $1000 and $1800. The output space of the commission is shown in Figure 5.6. The intercepts of these threshold planes with the axes are shown.

![](img/7c7320dd48da670d4f4cad64e5051f36_114_0.png)

Figure 5.6 Input space of the commission problem.

## Table 5.4 Output Boundary Value Analysis Test Cases

| Case | Locks | Stocks | Barrels | Sales | Comm | Comment |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | 100 | 10 | output minimum |
| 2 | 1 | 1 | 2 | 125 | 12.5 | output minimum + |
| 3 | 1 | 2 | 1 | 130 | 13 | output minimum + |
| 4 | 2 | 1 | 1 | 145 | 14.5 | output minimum + |
| 5 | 5 | 5 | 5 | 500 | 50 | midpoint |
| 6 | 10 | 10 | 9 | 975 | 97.5 | border point – |
| 7 | 10 | 9 | 10 | 970 | 97 | border point – |
| 8 | 9 | 10 | 10 | 955 | 95.5 | border point – |
| 9 | 10 | 10 | 10 | 1000 | 100 | border point |
| 10 | 10 | 10 | 11 | 1025 | 103.75 | border point + |
| 11 | 10 | 11 | 10 | 1030 | 104.5 | border point + |
| 12 | 11 | 10 | 10 | 1045 | 106.75 | border point + |
| 13 | 14 | 14 | 14 | 1400 | 160 | midpoint |
| 14 | 18 | 18 | 17 | 1775 | 216.25 | border point – |
| 15 | 18 | 17 | 18 | 1770 | 215.5 | border point – |
| 16 | 17 | 18 | 18 | 1755 | 213.25 | border point – |
| 17 | 18 | 18 | 18 | 1800 | 220 | border point |
| 18 | 18 | 18 | 19 | 1825 | 225 | border point + |
| 19 | 18 | 19 | 18 | 1830 | 226 | border point + |
| 20 | 19 | 18 | 18 | 1845 | 229 | border point + |
| 21 | 48 | 48 | 48 | 4800 | 820 | midpoint |
| 22 | 70 | 80 | 89 | 7775 | 1415 | output maximum – |
| 23 | 70 | 79 | 90 | 7770 | 1414 | output maximum – |
| 24 | 69 | 80 | 90 | 7755 | 1411 | output maximum – |
| 25 | 70 | 80 | 90 | 7800 | 1420 | output maximum |

The volume below the lower plane corresponds to sales below the $1000 threshold. The volume between the two planes is the 15% commission range. Part of the reason for using the output range to determine test cases is that cases from the input range are almost all in the 20% zone. We want to find input variable combinations that stress the boundary values: $100, $1000, $1800, and $7800. These test cases were developed with a spreadsheet, which saves a lot of calculation pecking. The minimum and maximum were easy, and the numbers happen to work out so that the border points are easy to generate. Here is where it gets interesting: test case 9 is the $1000 border point. If we tweak the input variables we get values just below and just above the border (cases 6–8 and 10–12). If we wanted to, we could pick values near the intercepts (such as (22, 1, 1) and (21,

## Table 5.5 Output Special Value Test Cases

| Case | Locks | Stocks | Barrels | Sales | Comm | Comment |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 10 | 11 | 9 | 1005 | 100.75 | border point + |
| 2 | 18 | 17 | 19 | 1795 | 219.25 | border point – |
| 3 | 18 | 19 | 17 | 1805 | 221 | border point + |

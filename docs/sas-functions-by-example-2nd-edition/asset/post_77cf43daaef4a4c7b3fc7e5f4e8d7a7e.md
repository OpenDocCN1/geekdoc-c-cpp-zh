
## Distance in Miles between Three Bridges NJ and Camp Verde TX

| Three Bridges_N | Three Bridges_W | Camp Verde_N | Camp Verde_W | Distance_Geo | Distance_Zip |
|---|---|---|---|---|---|
| 40.528 | -74.7995 | 29.9100 | -99.0707 | 1548.93 | 1542.1 |

The small differences in distance are due to the fact that SAS uses the centroid of the ZIP codes in its calculations, and the coordinates given are the actual coordinates at each of my two houses.

## Chapter 12

### Trigonometric Functions

- Introduction 351
- Three Basic Trigonometric Functions 351
  - COS 352
  - SIN 352
  - TAN 353
- Three Inverse Trigonometric Functions 355
  - ARCCOS 355
  - ARSIN 356
  - ATAN 357

### Introduction

Rather than cover all the trigonometric functions, I've decided to demonstrate just the three basic ones and their inverses. The remaining trigonometric functions work essentially the same way and their use is left as an “exercise for the reader.” The salient point to remember when dealing with the trigonometric functions is that the angles are always expressed in radians.

### Three Basic Trigonometric Functions

All three functions are demonstrated in the single program that follows the syntax and examples.

### Function: COS

Purpose: To compute the cosine of an angle (expressed in radians).

Syntax: COS (_angle_)

_angle_ is the angle in radians.

Note: Multiply the angle in degrees by π/180 to convert to radians. For example, the cosine of 60 degrees (1.0472 radians) is equal to .5.

### Examples

| Function | Returns |
|---|---|
| COS (0) | 1 |
| COS (.5236) | .8660 |

Note: .5236 radians = 30 degrees.

### Function: SIN

Purpose: To compute the sine of an angle (expressed in radians).

Syntax: SIN (_angle_)

_angle_ is the angle in radians.

Note: Multiply the angle in degrees by π/180 to convert to radians. For example, the sine of 30 degrees (.5236 radians) is equal to .5.

### Examples

| Function | Returns |
|---|---|
| SIN (0) | 0 |
| SIN (.5236) | .5 |

Note: .5236 radians = 30 degrees.

### Function: TAN

Purpose: To compute the tangent of an angle (expressed in radians).

Syntax: TAN (angle)

angle is the angle in radians.

Note: Multiply the angle in degrees by π/180 to convert to radians. For example, the tangent of 45 degrees (.7854 radians) is equal to 1.

### Examples

| Function | Returns |
|---|---|
| TAN(0) | 0 |
| TAN(.5236) | .5774 |

Note: .5236 radians = 30 degrees.

### Program 12.1: Creating a table of trigonometric functions

```
***Primary functions: COS, SIN, TAN
***Other function: CONSTANT;

data trig_table;
   if _n_ = 1 then Pi = constant('pi');
   retain Pi;

do Angle = 0 to 360 by 10;
   Radian = Pi*Angle/180;
   Sin = sin(Radian);
   Cos = cos(Radian);
   Tan = tan(Radian);
   output;
end;

drop Pi Radian;
run;

options ls=72 missing='- ';
title "Table of Basic Trig Functions";
proc report data=trig_table nowd panels=99;
   columns angle sin cos tan;
   define angle / display 'angle' width=5 format=4.;
   define sin / display 'Sin' width=6 format=6.4;
   define cos / display 'Cos' width=6 format=6.4;
   define tan / display 'Tan' width=6 format=6.2;
run;
```

### Explanation

The CONSTANT function is a convenient way to obtain an accurate value for π. With efficiency in the back (or front) of your mind, you realize you don't want to compute this value for each iteration of the DATA step. The IF-THEN statement (IF _N_ = 1) ensures that the calculation is performed only once and the RETAIN statement ensures that the value does not get replaced by a missing value as the DATA step iterates.

In this program, to make the output smaller, I set up the trigonometric table to show the values for every 10 degrees. To make the output look nicer than the standard PROC PRINT output and to print multiple columns on a single page, I used PROC REPORT. One of my main reasons for using PROC REPORT (since I do very little fancy reporting) is to use the PANELS option. If you set the value to a large number (such as 99), PROC REPORT will fit as many panels as it can on the page, provided that the number of lines of output is greater than the pagesize value (PAGESIZE was set to 22 for this program). Here is the nice-looking table produced by this report:

Table of Basic Trig Functions

| Angle | Sin | Cos | Tan | Angle | Sin | Cos | Tan |
|---|---|---|---|---|---|---|---|
| 0 | 0.0000 | 1.0000 | 0.00 | 190 | -.1736 | -.9848 | 0.18 |
| 10 | 0.1736 | 0.9848 | 0.18 | 200 | -.3420 | -.9397 | 0.36 |
| 20 | 0.3420 | 0.9397 | 0.36 | 210 | -.5000 | -.8660 | 0.58 |
| 30 | 0.5000 | 0.8660 | 0.58 | 220 | -.6428 | -.7660 | 0.84 |
| 40 | 0.6428 | 0.7660 | 0.84 | 230 | -.7660 | -.6428 | 1.19 |
| 50 | 0.7660 | 0.6428 | 1.19 | 240 | -.8660 | -.5000 | 1.73 |
| 60 | 0.8660 | 0.5000 | 1.73 | 250 | -.9397 | -.3420 | 2.75 |
| 70 | 0.9397 | 0.3420 | 2.75 | 260 | -.9848 | -.1736 | 5.67 |
| 80 | 0.9848 | 0.1736 | 5.67 | 270 | -1.0000 | .0000 | . |
| 90 | 1.0000 | 0.0000 | . | 280 | -.9848 | 0.1736 | -5.67 |
| 100 | 0.9848 | -.1736 | -5.67 | 290 | -.9397 | 0.3420 | -2.75 |
| 110 | 0.9397 | -.3420 | -2.75 | 300 | -.8660 | 0.5000 | -1.73 |
| 120 | 0.8660 | -.5000 | -1.73 | 310 | -.7660 | 0.6428 | -1.19 |
| 130 | 0.7660 | -.6428 | -1.19 | 320 | -.6428 | 0.7660 | -0.84 |
| 140 | 0.6428 | -.7660 | -0.84 | 330 | -.5000 | 0.8660 | -0.58 |
| 150 | 0.5000 | -.8660 | -0.58 | 340 | -.3420 | 0.9397 | -0.36 |
| 160 | 0.3420 | -.9397 | -0.36 | 350 | -.1736 | 0.9848 | -0.18 |
| 170 | 0.1736 | -.9848 | -0.18 | 360 | -.0000 | 1.0000 | -0.00 |
| 180 | 0.0000 | -1.0000 | -0.00 | | | | |

### Three Inverse Trigonometric Functions

These functions compute the inverse of the three basic trigonometric functions. Given a value, these functions compute an angle (expressed in radians).

### Function: ARCOS

Purpose: To compute the inverse cosine or arccosine. The resulting angle is in radians. To convert from radians to degrees, multiply by the fraction (180/π). For example, the arccosine of .5 is 1.0472, which is equal to 60 degrees.

Syntax: ARCOS ( value )

value is a numeric value between –1 and +1.

### Examples

| Function | Returns |
|---|---|
| ARCOS (.5) | 1.0472 (60 degrees) |
| ARCOS (1) | 0 |

See Program 12.2 for a sample program.

### Function: ARSIN

Purpose: To compute the inverse sine or arcsine. The resulting angle is in radians. To convert from radians to degrees, multiply by the fraction (180/pi). For example, the arcsine of .5 is 0.5236, which is equal to 30 degrees.

Syntax: ARSIN( value )

value is a numeric value between -1 and +1.

### Examples

| Function | Returns |
|---|---|
| ARSIN( .5) | .5236 (30 degrees) |
| ARSIN(1) | 1.5708 (90 degrees) |

### Program 12.2: Computing arccosines and arcsines

```
***Primary Functions: ARCOS and ARSIN
***Other function: CONSTANT;

data arc_d_triumph;
   if _n_ = 1 then Pi = constant('pi');
   retain Pi;
   drop Pi;

   do Value = 0 to 1 by .1;
      Cos_radian = arcos(Value);
      Cos_angle = Cos_radian * 180/Pi;
      Sin_radian = arsin(Value);
      Sin_angle = Sin_radian * 180/Pi;
      output;
   end;
run;

title "Listing of data set Arc_D_Triumph";
proc print data=arc_d_triumph noobs;
run;
```

### Explanation

For each of the values between 0 and 1, this program computes the angle in radians and degrees, corresponding to the arccosine and arcsine values. Here is the listing:

| Value | Cos_radian | Cos_angle | Sin_radian | Sin_angle |
|---|---|---|---|---|
| 0.0 | 1.57080 | 90.0000 | 0.00000 | 0.0000 |
| 0.1 | 1.47063 | 84.2608 | 0.10017 | 5.7392 |
| 0.2 | 1.36944 | 78.4630 | 0.20136 | 11.5370 |
| 0.3 | 1.26610 | 72.5424 | 0.30469 | 17.4576 |
| 0.4 | 1.15928 | 66.4218 | 0.41152 | 23.5782 |
| 0.5 | 1.04720 | 60.0000 | 0.52360 | 30.0000 |
| 0.6 | 0.92730 | 53.1301 | 0.64350 | 36.8699 |
| 0.7 | 0.79540 | 45.5730 | 0.77540 | 44.4270 |
| 0.8 | 0.64350 | 36.8699 | 0.92730 | 53.1301 |
| 0.9 | 0.45103 | 25.8419 | 1.11977 | 64.1581 |
| 1.0 | 0.00000 | 0.0000 | 1.57080 | 90.0000 |

### Function: ATAN

Purpose: To compute the inverse tangent or arctangent. The resulting angle is in radians. To convert from radians to degrees, multiply by the fraction (180/π). For example, the arctangent of .5 is .4646.

Syntax: ATAN (value)

value is a numeric value.

### Examples

| Function | Returns |
|---|---|
| ATAN(99999) | 1.5708 (89.9999 degrees) |
| ATAN(1) | .7854 (45 degrees) |
| ATAN(10) | 1.47113 (84.2842 degrees) |

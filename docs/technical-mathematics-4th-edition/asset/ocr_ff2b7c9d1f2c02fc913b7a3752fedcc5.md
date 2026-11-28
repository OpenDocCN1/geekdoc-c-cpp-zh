TI-83/84, press SIN .65 2ND APPS [ANGLE] 3 ENTER. The calculator should display sin .65° on one line, with the result, .6051864057, on the next line.

# SPREADSHEETS AND THE TRIGONOMETRIC FUNCTIONS

When performing calculations with trigonometric functions, it is important to know that the spreadsheet is always in radian “mode”, using the terminology of the graphing calculator. There is no way to switch modes but it is fairly easy to convert degrees to radians.

To find sin (π) enter the expression almost as it is written. Remember to enter π as either PI() or pi(). (See Figure 5.13a.) You can enter the expression in upper case letters as shown in Figure 5.13a or in lower case letters: sin (pi() / 3).

| A | B | C | D | E |
|---|---|---|---|---|
| =SIN(PI()/3) | | | | |
| 0.866025 | | | | |

# Figure 5.13a

To find the sin (60°), you must convert 60° to radians by entering RADIANS (60) either within the expression (see Figure 5.13b) or separately (see Figure 5.13c).

| A | B | C | D | E |
|---|---|---|---|---|
| =SIN(RADIANS(60)) | | | | |
| 0.866025 | | | | |

| A | B | C |
|---|---|---|
| | | The expression in Cell A2 |
| 1.047198 | =RADIANS(60) | |
| 0.866025 | | |

# Figure 5.13b

# Figure 5.13c

We will rework Examples 5.12 and 5.13 using a spreadsheet rather than a calculator.

# EXAMPLE 5.14

Use a spreadsheet to determine the trigonometric functions of 48.9°.

# SOLUTION

Remember that a spreadsheet is automatically in radian mode, so you must tell the program that you want answers for degrees. The input and the results are shown in Figure 5.14.

| | A | B | C |
|---|---|---|---|
| 1 | Function | Enter | Result |
| 2 | sin 48.9° | =SIN(RADIANS(48.9)) | 0.753563 |
| 3 | cos 48.9° | =COS(RADIANS(48.9)) | 0.657375 |
| 4 | tan 48.9° | =TAN(RADIANS(48.9)) | 1.146322 |
| 5 | csc 48.9° | =1/SIN(RADIANS(48.9)) | 1.327020 |
| 6 | sec 48.9° | =1/COS(RADIANS(48.9)) | 1.521201 |
| 7 | cot 48.9° | =1/TAN(RADIANS(48.9)) | 0.872336 |

# Figure 5.14
# Program 8 | A year approximately consists of 3.156 x 10^7 seconds. Write a C program that accepts your age in years and convert it into equivalent number of seconds

+   Algorithm:
+   Step 1: Start
+   Step 2: Enter age (age) in years
+   Step 3: Enter age in seconds (age_in_sec) = 3.156 x 10^7*age
+   Step 4: Print equivalent age in seconds (age_in_sec)
+   Step 5: Stop

| | PE 1-8.c | Output window |
|---|---|---|
| 1 //Equivalent age in seconds<br>2 #include<stdio.h><br>3 main()<br>4 {<br>5 int age;<br>6 float age_in_sec;<br>7 printf("How old are you (years)?\t");<br>8 scanf("%d",&age);<br>9 age_in_sec=3.156E7*age;<br>10 printf("Your age in seconds is %5.2f",age_in_sec);<br>11 } | | How old are you (years)? 18<br>Your age in seconds is 5.68E+08<br>Remark:<br>• %f specifier is used to print floating point value in exponent form |
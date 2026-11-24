# Program 4 | Simple Interest and the Maturity Amount

+   Step 1: Start
+   Step 2: Read principle (p), rate of interest (roi), time period (t)
+   Step 3: Interest i = p*roi*t/100
+   Step 4: Amount amt = p+i
+   Step 5: Print i, amt
+   Step 6: Stop

| PE 1-4.c | Flow chart depicting the flow of control in program | Output window |
|---|---|---|
| 1 //Simple Interest
2 #include<stdio.h>
3 #include<conio.h>
4 main()
5 {
6 float p, roi, t, i, amt;
7 printf("Enter principle, rate and time\\n");
8 scanf("%f %f %f", &p, &roi, &t);
9 i=p*roi*t/100;
10 amt=p+i;
11 printf("Interest is %6.2f\\n",i);
12 printf("Amount is %6.2f\\n",amt);
13 } | Start
Input p, roi & t
i=p*roi*t/100
amt=p+i
Print i, amt
Stop | Enter principle, rate and time 1000 7 2
Interest is 140.00
Amount is 1140.00 |

# Program 5 | Find area of a triangle whose sides are a, b and c

+   Step 1: Start
+   Step 2: Read sides a, b and c of triangle
+   Step 3: s = (a+b+c)/2
+   Step 4: area = sqrt(s*(s-a)*(s-b)*(s-c))
+   Step 5: Print area
+   Step 6: Stop

| PE 1-5.c | Flow chart depicting the flow of control in program | Output window |
|---|---|---|
| 1 //Area of a triangle
2 #include<stdio.h>
3 #include<math.h>
4 main()
5 {
6 float a, b, c, s, area;
7 printf("Enter the sides of a triangle\\n");
8 scanf("%f %f %f", &a, &b, &c);
9 s=(a+b+c)/2;
10 area=sqrt(s*(s-a)*(s-b)*(s-c));
11 printf("Area of triangle is %6.2f sq.units",area);
12 } | Start
Input sides a, b & c
area=sqrt(s*(s-a)*(s-b)*(s-c))
s=(a+b+c)/2
Print area
Stop | Enter the sides of a triangle 12 5 14
Area of triangle is 29.23 sq. units |
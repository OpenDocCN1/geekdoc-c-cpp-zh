```
26 cout << "Here is the gross pay for each employee: \n";
27 cout << fixed << showpoint << setprecision(2);
28 for (int index = 0; index < NUM_EMPLOYEES; index++)
29 {
30 double grossPay = hours[index] * payRate[index];
31 cout << "Employee #" << (index + 1);
32 cout << ": $ " << grossPay << endl;
33 }
34 return 0;
35 }
```

# Program Output with Example Input Shown in Bold

Enter the hours worked by 5 employees and their hourly pay rates.
Hours worked by employee #1: 10 [Enter]
Hourly pay rate for employee #1: 9.75 [Enter]
Hours worked by employee #2: 15 [Enter]
Hourly pay rate for employee #2: 8.62 [Enter]
Hours worked by employee #3: 20 [Enter]
Hourly pay rate for employee #3: 10.50 [Enter]
Hours worked by employee #4: 40 [Enter]
Hourly pay rate for employee #4: 18.75 [Enter]
Hours worked by employee #5: 40 [Enter]
Hourly pay rate for employee #5: 15.65 [Enter]
Here is the gross pay for each employee:
Employee #1: $97.50
Employee #2: $129.30
Employee #3: $210.00
Employee #4: $750.00
Employee #5: $626.00

Notice in the loops that the same subscript is used to access both arrays. That's because the data for one employee is stored in the same relative position in each array. For example, the hours worked by employee #1 are stored in hours[0], and the same employee's pay rate is stored in payRate[0]. The subscript relates the data in both arrays.

This concept is illustrated in Figure 7-13.

# Figure 7-13

| 10 | 15 | 20 | 40 | 40 |
|---|---|---|---|---|
| hours[0] | hours[1] | hours[2] | hours[3] | hours[4] |
| Employee #1 | Employee #2 | Employee #3 | Employee #4 | Employee #5 |
| 9.75 | 8.62 | 10.50 | 18.75 | 15.65 |
| payRate[0] | payRate[1] | payRate[2] | payRate[3] | payRate[4] |
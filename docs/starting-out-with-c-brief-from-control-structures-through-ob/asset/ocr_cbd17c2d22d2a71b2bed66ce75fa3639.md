# Program 7-22 (continued)

```
for (index = 0; index < NUM_EMPLOYEES; index++)
{
   double grossPay = hours[index] * payRate[index];
   cout << "Employee #" << (index + 1);
   cout << ": $" << grossPay << endl;
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the hours worked by 5 employees and their hourly rates.
Hours worked by employee #1: **10 [Enter]**
Hourly pay rate for employee #1: **9.75 [Enter]**
Hours worked by employee #2: **15 [Enter]**
Hourly pay rate for employee #2: **8.62 [Enter]**
Hours worked by employee #3: **20 [Enter]**
Hourly pay rate for employee #3: **10.50 [Enter]**
Hours worked by employee #4: **40 [Enter]**
Hourly pay rate for employee #4: **18.75 [Enter]**
Hours worked by employee #5: **40 [Enter]**
Hourly pay rate for employee #5: **15.65 [Enter]**

Here is the gross pay for each employee:
Employee #1: $97.50
Employee #2: $129.30
Employee #3: $210.00
Employee #4: $750.00
Employee #5: $626.00

Notice that Program 7-22 uses the following statements in lines 11 and 12 to define two vectors.

```
vector<int> hours(NUM_EMPLOYEES); // A vector of integers
vector<double> payRate(NUM_EMPLOYEES); // A vector of doubles
```

Both of the vectors are defined with the starting size 5, which is the value of the named constant NUM_EMPLOYEES. The program uses the following loop in lines 18 through 26 to store a value in each element of both vectors:

```
for (index = 0; index < NUM_EMPLOYEES; index++)
{
   cout << "Hours worked by employee #" << (index + 1);
   cout << ": ";
   cin >> hours[index];
   cout << "Hourly pay rate for employee #";
   cout << (index + 1) << ": ";
   cin >> payRate[index];
}
```
```
21 //
22 // Display the sales figures.
23 cout << "\nSales Figures\n";
24 cout << "----------------\n";
25 cout << setprecision(5);
26 cout << "Day 1: " << setw(8) << day1 << endl;
27 cout << "Day 2: " << setw(8) << day2 << endl;
28 cout << "Day 3: " << setw(8) << day3 << endl;
29 cout << "Total: " << setw(8) << total << endl;
30
31 return 0;
32 }
```

```
**Program Output with Example Input Shown in Bold**
Enter the sales for day 1: **321.57** [Enter]
Enter the sales for day 2: **269.62** [Enter]
Enter the sales for day 3: **307.77** [Enter]

Sales Figures
----------------
Day 1: 321.57
Day 2: 269.62
Day 3: 307.77
Total: 898.96
```

# The fixed Manipulator

The setprecision manipulator can sometimes surprise you in an undesirable way. When the precision of a number is set to a lower value, numbers tend to be printed in scientific notation. For example, here is the output of Program 3-20 with larger numbers being input:

# Program 3-20

```
**Program Output with Example Input Shown in Bold**
Enter the sales for day 1: **145678.99** [Enter]
Enter the sales for day 2: **205614.85** [Enter]
Enter the sales for day 3: **198645.22** [Enter]

Sales Figures
----------------
Day 1: 1.4568e+005
Day 2: 2.0561e+005
Day 3: 1.9865e+005
Total: 5.4994e+005
```

Another stream manipulator, fixed, forces cout to print the digits in fixed-point notation, or decimal. Program 3-21 shows how the fixed manipulator is used.
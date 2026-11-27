```
64 }
65
66 /************************************************************
67 * SingleStat::getAverage *
68 * *
69 * private member function *
70 ************************************************************/
71 double SingleStat::getAverage()
72 {
73 if (count > 0)
74 return static_cast<double>(sum) / count;
75
76 return 0;
77 }
78
79 // Client Program
80
81 /************************************************************
82 * main *
83 ************************************************************/
84 int main()
85 {
86 int num;
87
88 SingleStat statHolder;
89
89 cout << "Please enter the set of non-negative integers \"n";
90 cout << "values you want to average. Separate them with \"n";
91 cout << "spaces and enter -1 after the last value. \"n";
92 cin >> num;
93
94 while (num != -1)
95 {
96 statHolder.addNumber(num);
97
98 cin >> num;
99 }
100
101 cout << "Values entered: " << statHolder.getNumValues() << endl;
102 cout << "The largest value was " << statHolder.getLargest() << endl;
103 cout << "The average value was " << statHolder.getAverage() << endl;
104
105 return 0;
106 }
```

# Program Output with Example Input Shown in Bold

Please enter the set of non-negative integer values, separated by spaces, and enter -1 after the last value.

```
7 8 9 9 9 9 9 -1 [Enter]
You entered 10 values.
The largest value was 9.
The average value was 7.6
```

In Program 7.8, the average function `calcAverage` was written to create a more modular class with
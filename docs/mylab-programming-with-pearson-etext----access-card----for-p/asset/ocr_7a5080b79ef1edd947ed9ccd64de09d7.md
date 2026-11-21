# DISPLAY 5.2 void Functions (part 2 of 2)

```
47 using namespace std;
48 cout.setf(ios::fixed);
49 cout.setf(ios::showpoint);
50 cout.precision(1);
51 cout << f_degrees
52 << " degrees Fahrenheit is equivalent to\n"
53 << c_degrees << " degrees Celsius.\n";
54 return; // This return is optional.
55 }
```

# Sample Dialogue

I will convert a Fahrenheit temperature to Celsius.
Enter a temperature in Fahrenheit: 32.5
32.5 degrees Fahrenheit is equivalent to
0.3 degrees Celsius.

# DISPLAY 5.3 Use of return in a void Function

# Function Declaration

```
1 void ice_cream_division(int number, double total_weight);
2 //Outputs instructions for dividing total_weight ounces of
3 //ice cream among number customers.
4 //If number is 0, nothing is done.
```

# Function Definition

```
1 //Definition uses iostream:
2 void ice_cream_division(int number, double total_weight)
3 {
4 using namespace std;
5 double portion;
6 if (number == 0)
7 return; // If number is 0, then the
8 // function execution ends here.
9 portion = total_weight/number;
10 cout.setf(ios::fixed);
11 cout.setf(ios::showpoint);
12 cout.precision(2);
13 cout << "Each receives "
14 << portion << " ounces of ice cream." << endl;
15 }
```
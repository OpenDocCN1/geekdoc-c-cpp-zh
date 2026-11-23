# DISPLAY 3.10 The Increment Operator as an Expression (part 2 of 2)

```
19 {
20 cin >> calories_for_item;
21 total_calories = total_calories
22 + calories_for_item;
23 }
24
25 cout << "Total calories eaten today = "
26 << total_calories << endl;
27 return 0;
28 }
29
```

# Sample Dialogue

How many items did you eat today?
7
Enter the number of calories in each of the
7 items eaten:
300 60 1200 600 150 1 120
Total calories eaten today = 2431

Everything we said about the increment operator applies to the decrement operator as well, except that the value of the variable is decreased by 1 rather than increased by 1. For example, consider the following code:

```
int number = 8;
int value_produced = number--;
cout << value_produced << endl;
cout << number << endl;
```

This produces the output

8
7

On the other hand, the code

```
int number = 8;
int value_produced = --number;
cout << value_produced << endl;
cout << number << endl;
```

produces the output

7
7
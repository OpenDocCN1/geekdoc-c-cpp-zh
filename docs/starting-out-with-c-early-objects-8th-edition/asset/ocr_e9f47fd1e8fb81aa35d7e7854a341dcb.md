```
```cpp
B) double num1, num2, quotient;
cout << "Enter a number: ";
cin >> num1;
cout << "Enter another number: ";
cin >> num2;
if (num2 == 0)
    cout << "Division by zero is not possible.\n";
    cout << "Please run the program again ";
    cout << "and enter a number besides zero.\n";
else
    quotient = num1 / num2;
    cout << "The quotient of " << num1 <<
    cout << " divided by " << num2 << " is ";
    cout << quotient << endl;
```
```

```
```cpp
C) int testScore;
cout << "Enter your test score and I will tell you\n";
cout << "the letter grade you earned: ";
cin >> testScore;
if (testScore < 60)
    cout << "Your grade is F.\n";
else if (testScore < 70)
    cout << "Your grade is D.\n";
else if (testScore < 80)
    cout << "Your grade is C.\n";
else if (testScore < 90)
    cout << "Your grade is B.\n";
else
    cout << "That is not a valid score.\n";
else if (testScore <= 100)
    cout << "Your grade is A.\n";
```
```

```
```cpp
D) double testScore;
cout << "Enter your test score and I will tell you\n";
cout << "the letter grade you earned: ";
cin >> testScore;
switch (testScore)
{ case (testScore < 60.0):
    cout << "Your grade is F.\n";
    break;
case (testScore < 70.0):
    cout << "Your grade is D.\n";
    break;
case (testScore < 80.0):
    cout << "Your grade is C.\n";
    break;
case (testScore < 90.0):
    cout << "Your grade is B.\n";
    break;
case (testScore <= 100.0):
    cout << "Your grade is A.\n";
    break;
default: cout << "That score isn't valid\n"; }
```
```
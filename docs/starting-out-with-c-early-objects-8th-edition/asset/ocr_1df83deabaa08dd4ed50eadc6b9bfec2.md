# Predict the Output

What will each of the following program segments display?

```
```cpp
int x = 1;
while (x < 10);
x++;
cout << x;
```
```

```
```cpp
int x = 1;
while (x < 10)
x++;
cout << x;
```
```

```
```cpp
for (int count = 1; count <= 10; count++)
{   cout << ++count << " ";     // This is a bad thing to do!
}
```
```

```
```cpp
for (int row = 1; row <= 3; row++)
{   cout << "\\n$";
    for (int digit = 1; digit <= 4; digit++)
        cout << '9';
}
```
```

# Find the Errors

43. Each of the program segments in this section has errors. Find as many as you can.

```
```cpp
int num1 = 0, num2 = 10, result;

num1++;
result = ++(num1 + num2);
cout << num1 << " " << num2 << " " << result;
```
```

```
```cpp
// This code should add two user-entered numbers.
int num1, num2;
char again;

while ((again == 'y') || (again == 'Y'))
cout << "Enter two numbers: ";
cin >> num1 >> num2;
cout << "Their sum is << (num1 + num2) << endl;
cout << "Do you want to do this again? ";
cin >> again;
```
```

44. A) // This code should use a loop to raise a number to a power.

```
```cpp
int num, bigNum, power, count;

cout << "Enter an integer: ";
cin >> num;
cout << "What power do you want it raised to? ";
cin >> power;
bigNum = num;

while (count++ < power);
bigNum *= num;

cout << "The result is << bigNum << endl;
```
```
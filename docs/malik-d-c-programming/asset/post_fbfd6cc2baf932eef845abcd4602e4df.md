
{
    int x, y, w, z;

    z = 9;

    if (z > 10)
    {
        x = 12;
        y = 5;
        w = x + y + SECRET;
    }
    else
    {
        x = 12;
        y = 4;
        w = x + y + SECRET;
    }

    cout << "w = " << w << endl;

    return 0;
}

```
33. switch (classStanding)
{
    case 'f':
        dues = 150.00;
        break;
    case 's':
        if (gpa >= 3.75)
            dues = 75.00;
        else
        {
            dues = 120.00;
            break;
        }
    case 'j':
        if (gpa >= 3.75)
            dues = 50.00;
        else
            dues = 100.00;
        break;
    case 'n':
        if (gpa >= 3.75)
            dues = 25.00;
        else
            dues = 75.00;
        break;
    default:
        cout << "Invalid class standing code." << endl;
}
```

## Chapter 5

- 1. a. true; b. false; c. true; d. false; e. true; f. true; g. true; h. false
- 3. 13
- 5. if ch > 'Z' or ch < 'A'
- 7. Sum = 39
- 9. Sum = 37
- 11. a. 27
   b. 7
   c. 31 60 91 51
   d. 50 93 143 236 379 615 994 1609 2603 4212
- 13. Replace the while loop statement with the following:
  while (response == 'Y' || response == 'y')
  Replace the cout statement:
  cout << num1 << " + " << num2 << " = " << (num1 - num2)
  << endl;
  with the following:
  cout << num1 << " + " << num2 << " = " << (num1 + num2)
  << endl;
- 15. 5 4 3 2 1
- 17. 0 3 8 15 24
- 19. Loop control variable: j
  The initialization statement: j = 1;
  Loop condition: j <= 10;
  Update statement: j++
  The statement that updates the value of s: s = s + j * (j - 1);
- 21. -1 1 3 5 7 6
- 23. a. *
  b. infinite loop
  c. infinite loop
  d. ****
  e. *******
  f. ***
- 25. The relationship between x and y is: 3^y = x.
  Output: x = 19683, y = 10

- 27. 0 - 24
  25 - 49
  50 - 74
  75 - 99
  100 - 124
  125 - 149
  150 - 174
  175 - 200

- 29. a. both
  b. do ... while
  c. while
  d. while

- 31. In a pretest loop, the loop condition is evaluated before executing the body of the loop. In a posttest loop, the loop condition is evaluated after executing the body of the loop. A posttest loop executes at least once, whereas a pretest loop may not execute at all.

```cpp
int num;
do
    cout << "Enter a number less than 20 or greater than 75: ";
    cin >> num;
} while (20 <= num && num <= 75);
```

```cpp
int i = 0, value = 0;
do
{
    if (i % 2 == 0 && i < 10)
        value = value + i * i;
    else if (i % 2 == 0 && i > 10)
        value = value + i;
    else
    {
        value = value - i;
        i = i + 1;
    }
} while (i < 20);
cout << "value = " << value << endl;
```

```cpp
cin >> number;
while (number != -1)
{
    total = total + number;
    cin >> number;
}
cout << endl;
cout << total << endl;
```

- 39. a. number = 1;
   while (number <= 10)
   {
      cout << setw(3) << number;
      number++;
   }
   b. number = 1;
   do
   {
      cout << setw(3) << number;
      number++;
   }
   while (number <= 10);

- 41. a. 29
   b. 8
   c. 8 13 21 34
   d. 28 43 71 114

- 43. -1 0 3 8 15 24

- 45. 12 11 9 7 6 4 2 1

## Chapter 6

- 1. a. false; b. true; c. true; d. true; e. false; f. false; g. true; h. false; i. true; j. true;
   k. false; l. false; m. false; n. true

- 3. a. 25 b. 56.38 c. 13.00 d. 9.00 e. 15.44 f. 5.88
   g. 12.00 h. 504.00 i. 13.00 j. 7.00 k. 11.00 l. -8.00
   m. -85.00 n. -243.00 o. 0.00 p. 1.33

- 5. b and c

- 7. a, b, c, d, e are valid. In f, the second argument in the function call is missing.
   In g and h, the function call requires one more argument.

- 9. a. 2; int
   b. 3; double
   c. 4; char
   d. 2; string
   e. The function func1 requires 2 actual parameters. The type and the order of these parameters is: int, double
   f. cout << func1(3, 8.5) << endl;
   g. cout << join("John", "Project Manager") << endl;
   h. cout << static_cast<char>(static_cast<int>
      (func3(4, 3, 17.6, 'A')) + 1) << endl;

```
11. bool isUppercaseLetter(char ch)
{
    if (isupper(ch))
        return true;
    else
        return false;
}
```

- 13. a. (i) 16 (ii) 27
   b. The function computes m^(k-1), where m and n are arguments of the function and k = abs(n).

- 15. a. 385
   b. This function computes 1+4+9+16+25+36+49+64+81+100

```
17. double FuncEx17(double x, double y, double z)
{
    return x * pow(y, z);
}
```

- 19. a. In a void function, a return statement is used without any value such as return;
   b. In a void function, a return statement is used to exit the function early.

- 21. a. A variable declared in the heading of a function definition is called a formal parameter. A variable or expression used in a function call is called an actual parameter.
   b. A value parameter receives a copy of the actual parameter's data. A reference parameter receives the address of the actual parameter.
   c. A variable declared within a function or block is called a local variable. A variable declared outside of every function definition is called a global variable.

```
23. void funcThreeTimes(double x)
{
    cout << fixed << showpoint << setprecision(2);
    cout << 3 * x << endl;
}
```

```
25. void initialize(int& x, double& y, string& str)
{
    x = 0;
    y = 0;
    str = "";
}
```

- 27. 2, 8
   3, 7, 24
   1190, 7, 187
   245157, 1131, 187

```cpp
#include <iostream>
using namespace std;
int secret(int, int);
void func(int x, int& y);
int main()
{
    int num1, num2;
    num1 = 6;
    cout << "Enter a positive integer: ";
    cin >> num2;
    cout << endl;
    cout << secret(num1, num2) << endl;
    num2 = num2 - num1;
    cout << num1 << " " << num2 << endl;
    func(num2, num1);
    cout << num1 << " " << num2 << endl;
    return 0;
}
int secret(int a, int b)
{
    int d;
    d = a + b;
    b = a * d;
    return b;
}
void func (int x, int& y)
{
    int val1, val2;
    val1 = x + y;
    val2 = x * y;
    y = val1 + val2;
    cout << val1 << " " << val2 << endl;
}
```

If the input is 10, the output is:

```
96
6 4
10 24
34 4
```

```
31. void traceMe(double& x, double y, double& z)
{
    if (x != 0)
        z = sqrt(y) / x;
    else
    {
        cout << "Enter a nonzero number: ";
        cin >> x;
        cout << endl;
    }
    z = floor(pow(y, x));
}
```

- 33. 20 -100
   5 -100

- 35. 11, 3
   16, 2
   19, 3
   24, 2

- 37. a, b, c, and e are correct.

## Chapter 7

- 1. a: true; b: false; c: true; d: false; e. false; f: true; g: true; h. true; i: false; j: false; k: false

- 3. Only a and c are valid.

```
5. birdType readIn()
{
    string str;
    birdType bird = 0;
    cin >> str;
    if (str == "Peacock")
        bird = PEACOCK;
    else if (str == "Sparrow")
        bird = SPARROW;
    else if (str == "Canary")
        bird = CANARY;
    else if (str == "Parrot")
        bird = PARROT;
    else if (str == "Penguin")
        bird = PENGUIN;
    else if (str == "Ostrich")
        bird = OSTRICH;
    else if (str == "Eagle")
        bird = EAGLE;
    else if (str == "Cardinal")
        bird = CARDINAL;
    else if (str == "Hummingbird")
        bird = HUMMINGBIRD;
    else
        cout << "Invalid bird name." << endl;
        return bird;
}
```

- 7. Because there is no name for an anonymous type, you cannot pass an anonymous type as a parameter to a function and a function cannot return an anonymous type value. Also, values used in one anonymous type can be used in another anonymous type, but variables of those types are treated differently.

- 9. The statement in Line 2 should be:
   using namespace std; //Line 2

- 11. The statement in Line 2 should be:
   using namespace std; //Line 2

- 13. Either include the statement:
   using namespace aaa;
   before the function main or refer to the identifiers x and y in main as aaa::x and aaa::y, respectively.

- 15. a. Hello There
   b. Diamond Doll
   c. C++ Java

- 17. Regular exercise
   Regular exercise and low fat diet
   33
   8
   8
   health insurance
   insurance
   Regular exercise can reduce health insurance $$$$.
   Social Media!!
   14
   Social Media!!

## Chapter 8

- 1. a. true; b. true; c. true; d. false; e. false; f. false; g. false; h. false; i. true; j. false; k. false; l. false

- 3. a. This declaration is correct.
   b. Array size must be positive. A correct answer is: int testScores[10];
   c. This declaration is correct.
   d. Array size must be a positive integer not a range. A correct answer is:
   int list[100][100];

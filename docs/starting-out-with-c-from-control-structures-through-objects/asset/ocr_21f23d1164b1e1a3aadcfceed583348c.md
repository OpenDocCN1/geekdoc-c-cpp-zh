```
```cpp
int main()
{
    int num1 = 0, num2 = 10, result;
    num1++;
    result = ++(num1 + num2);
    cout << num1 << " " << num2 << " " << result;
    return 0;
}
```
```

```
```cpp
66. // This program adds two numbers entered by the user.
#include <iostream>
using namespace std;
int main()
{
    int num1, num2;
    char again;
    while (again == 'Y' || again == 'Y')
    {
        cout << " Enter a number: ";
        cin >> num1;
        cout << "Enter another number: ";
        cin >> num2;
        cout << "Their sum is << (num1 + num2) << endl;
        cout << "Do you want to do this again? ";
        cin >> again;
    }
    return 0;
}
```
```

```
```cpp
67. // This program uses a loop to raise a number to a power.
#include <iostream>
using namespace std;
int main()
{
    int num, bigNum, power, count;
    cout << "Enter an integer: ";
    cin >> num;
    cout << "What power do you want it raised to? ";
    cin >> power;
    bigNum = num;
    while (count++ < power);
    bigNum *= num;
    cout << "The result is << bigNum << endl;
    return 0;
}
```
```

```
```cpp
68. // This program averages a set of numbers.
#include <iostream>
using namespace std;
int main()
{
    int numCount, total;
    double average;
```
```
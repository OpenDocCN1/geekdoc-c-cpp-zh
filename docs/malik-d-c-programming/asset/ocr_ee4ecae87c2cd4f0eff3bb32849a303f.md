```
summer(intNum1, intNum2);
cout << intNum1 << " " << intNum2 << " " << x << endl;
fall(intNum1, intNum2);
cout << intNum1 << " " << intNum2 << " " << x << endl;
return 0;
}
```

```
void summer(int& a, int b)
{
    int intNum1;
    intNum1 = b + 12;
    a = 2 * b + 5;
    b = intNum1 + 4;
}
```

```
void fall(int u, int& v)
{
    int intNum2;
    intNum2= x;
    v = intNum2 * 4;
    x = u - v;
}
```

29. In the following program, number the marked statements to show the order in which they will execute (the logical order of execution). Also, what is the output if the input is 10? (6, 7, 8)

```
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
    cout << num1 << " " << num2 << " " << num2 << endl;
    func(num2, num1);
    cout << num1 << " " << num2 << endl;
    return 0;
}
```
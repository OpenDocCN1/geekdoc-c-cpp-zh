
定义——即 `SurfaceArea()` 的实现。如你所见，输入参数 `radius` 和 `height` 用于计算存储在局部变量 `area` 中的值，然后将其返回给调用者。

> **注意**
> 函数参数类似于局部变量：它们仅在函数作用域内有效。因此，在清单 7.2 中，函数 `SurfaceArea()` 内的参数 `radius` 和 `height` 是 `main()` 中同名变量的副本。

## 编写无参数或无返回值的函数

如果你将输出“Hello World”的任务委派给一个仅执行此操作且不做其他事情的函数，可以使用一个不需要任何参数的函数来完成（因为它除了输出“Hello World”之外不需要做任何其他事情），甚至可以使用一个不返回任何值的函数（因为你不期望从这样一个函数中获得任何在其他地方有用的东西）。清单 7.3 演示了这样一个函数。

### 输入

### 清单 7.3 无参数且无返回值的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: void SayHello();
4:
5: int main()
6: {
7:   SayHello();
8:   return 0;
9: }
10:
11: void SayHello()
12: {
13:   cout << "Hello World" << endl;
14: }
```

### 输出

Hello World

### 分析

请注意，第 3 行的函数原型将函数 `SayHello()` 声明为返回值类型为 void 的函数；也就是说，SayHello() 不返回值。因此，在第 11 至 14 行的函数定义中，没有 return 语句。一些程序员喜欢在末尾插入一个语法上的空 return 语句：

```
void SayHello()
{
    cout << "Hello World" << endl;
    return; // an empty return
}
```

## 带默认值的函数参数

在迄今所示的示例中，你一直假设 pi 的值，将其固定为常量，从未给用户更改它的机会。然而，用户可能希望获得精度较低或较高的读数。你如何编写一个函数，使其在未提供其他值时使用你选择的 pi 默认值？

解决此问题的一种方法是在函数 Area() 中为 pi 提供一个额外参数，并提供你选择的默认值。对清单 7.1 中函数 Area() 的此类调整如下所示：

```
double Area(double radius, double pi = 3.14);
```

请注意，第二个参数 pi 被赋予默认值 3.14。因此，这个第二个参数对调用者来说是可选参数。函数 Area() 可以像第二个参数不存在一样进行调用：

```
Area(radius);
```

在这种情况下，第二个参数默认为 3.14。但是，在需要时，同一个函数可以使用两个参数进行调用：

```
Area(radius, 3.14159); // more precise pi
```

清单 7.4 演示了如何编写包含参数默认值的函数，这些默认值可以在可用且需要时被用户提供的值覆盖。

### 输入

### 清单 7.4 计算圆面积的函数，将 pi 作为第二个参数，默认值为 3.14

```
0: #include <iostream>
1: using namespace std;
2:
3: // Function with default argument
4: double Area(double radius, double pi = 3.14);
5:
6: int main()
7: {
8:     cout << "Enter radius: ";
9:     double radius = 0;
10:    cin >> radius;
11:
12:    cout << "Pi is 3.14, do you wish to change this (y / n)? ";
13:    char changePi = 'n';
14:    cin >> changePi;
15:
16:    double circleArea = 0;
17:    if (changePi == 'y')
18:    {
19:        cout << "Enter new pi: ";
20:        double newPi = 3.14;
21:        cin >> newPi;
22:        circleArea = Area (radius, newPi);
23:    }
24:    else
25:        circleArea = Area(radius); // Ignore 2nd param, use default val
26:
27:    // Call function "Area"
28:    cout << "Area is: " << circleArea << endl;
29:
30:    return 0;
31: }
32:
33: // Function definitions (implementations)
34: double Area(double radius, double pi)
35: {
36:    return pi * radius * radius;
37: }
```

### 输出

First run:

Enter radius: 1
Pi is 3.14, do you wish to change this (y / n)? n
Area is: 3.14

Next run:

Enter radius: 1
Pi is 3.14, do you wish to change this (y / n)? y
Enter new Pi: 3.1416

### 分析

在两次运行中，用户输入的半径相同：1。然而，在第二次运行中，用户选择更改 pi 的精度，因此计算出的面积略有不同。请注意，在两种情况下，如第 22 行和第 25 行所示，你调用的是同一个函数。第 25 行在没有第二个参数 pi 的情况下调用 Area(1)。在这种情况下，Area() 中的参数 pi 包含值 3.14，该值作为第 4 行声明中的默认值提供。

> **注意**
> 
> 你可以有多个带默认值的参数；但是，它们都应该位于参数列表的末尾。

## 递归：自调用的函数

在某些情况下，函数可以实际调用自身。这样的函数称为递归函数。请注意，递归函数应有非常明确定义的退出条件，在该条件下它返回而不再调用自身。

> **警告**
> 
> 在没有退出条件或退出条件出现错误的情况下，你的程序执行将卡在不会停止自调用的递归函数上。这最终会在栈溢出时停止，导致应用程序崩溃。

递归函数在确定斐波那契数列中的一个数字时非常有用，如清单 7.5 所示。该数列以两个数字 0 和 1 开头：

```
F(0) = 0
F(1) = 1
```

数列中后续数字的值是前两个数字之和。因此，第 n 个值（n > 1）由（递归）公式确定：

```
Fibonacci(n) = Fibonacci(n - 1) + Fibonacci(n - 2)
```

因此，斐波那契数列扩展为

```
F(2) = 1
F(3) = 2
F(4) = 3
F(5) = 5
F(6) = 8, and so on.
```

### 输入

### 清单 7.5 使用递归函数计算斐波那契数列中的一个数字

```
0: #include <iostream>
1: using namespace std;
2:
3: int GetFibNumber(int fibIndex)
4: {
5:     if (fibIndex < 2)
6:         return fibIndex;
7:     else // recursion if fibIndex >= 2
8:         return GetFibNumber(fibIndex - 1) + GetFibNumber(fibIndex - 2);
9: }
10:
11: int main()
12: {
13:     cout << "Enter 0-based index of desired Fibonacci Number: ";
14:     int index = 0;
15:     cin >> index;
16:
17:     cout << "Fibonacci number is: " << GetFibNumber(index) << endl;
18:     return 0;
19: }
```

### 输出

Enter 0-based index of desired Fibonacci Number: 6
Fibonacci number is: 8

### 分析

在第 3 至 9 行定义的函数 GetFibNumber() 是递归的，因为它在第 8 行调用自身。第 5 和第 6 行中编程的退出条件确保，如果 fibIndex 小于 2，函数将在不递归的情况下返回。因此，GetFibNumber() 以不断减小的 fibIndex 值递归调用自身。它最终达到退出条件满足的状态，递归结束，确定一个斐波那契值并将其返回给 main()。

## 带有多个返回语句的函数

函数定义中不限于只有一个 return 语句。你可以从函数中的任何点返回——如果需要，可以返回多次，如清单 7.6 所示。视情况和函数目的而定，这可能是不良编程实践，也可能不是。

### 输入

### 清单 7.6 在一个函数中使用多个返回语句

```
0: #include <iostream>
1: using namespace std;
2: const double PI = 3.14159265;
3:
4: void QueryAndCalculate()
5: {
6:     cout << "Enter radius: ";
7:     double radius = 0;
8:     cin >> radius;
9:
10:    cout << "Area: " << PI * radius * radius << endl;
11:
12:    cout << "Do you wish to calculate circumference (y/n)? ";
13:    char calcCircum = 'n';
14:   cin >> calcCircum;
15:
16:   if (calcCircum == 'n')
17:       return;
18:
19:   cout << "Circumference: " << 2 * PI * radius << endl;
20:   return;
21: }
22:
23: int main()
24: {
25:     QueryAndCalculate ();
26:     return 0;
27: }
```

### 输出

First run:

Enter radius: 1
Area: 3.14159
Do you wish to calculate circumference (y/n)? y
Circumference: 6.28319

Next run:

Enter radius: 1
Area: 3.14159

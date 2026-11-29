

```cpp
ret = max(a, b);

cout <<"Max value is : "<< ret << endl;

return 0;
}

// function returning the max between two numbers
int max(int num1, int num2) {

    // local variable declaration
    int result;

    if (num1 > num2)
        result = num1;
    else
        result = num2;

    return result;
}
```

我将 `max()` 函数与 `main()` 函数一起保留，并编译了源代码。在运行最终的可执行文件时，它将产生以下结果：

Max value is : 200

## 函数参数

如果函数需要使用参数，它必须声明接受参数值的变量。这些变量被称为函数的 **形式参数**。形式参数在函数内部的行为与其他局部变量类似，它们在进入函数时创建，在退出函数时销毁。

在调用函数时，向函数传递参数有两种方式：

| 调用类型 | 描述 |
|---|---|
| 按值调用 (Call by value) | 此方法将参数的实际值复制到函数的形式参数中。在这种情况下，在函数内部对参数所做的更改不影响原参数。 |
| 按指针调用 (Call by pointer) | 此方法将参数的地址复制到形式参数中。在函数内部，使用该地址访问调用中使用的实际参数。这意味着对参数所做的更改会影响原参数。 |
| 按引用调用 (Call by reference) | 此方法将参数的引用复制到形式参数中。在函数内部，使用该引用访问调用中使用的实际参数。这意味着对参数所做的更改会影响原参数。 |

默认情况下，C++ 使用 **按值调用** 来传递参数。通常这意味着函数内的代码无法更改用于调用该函数的参数，上述调用 `max()` 函数的例子就使用了相同的方法。

## 参数的默认值

当您定义函数时，可以为最后几个参数中的每一个指定默认值。如果在调用函数时对应的参数留空，则使用该值。

这是通过使用赋值运算符在函数定义中为参数赋值来实现的。如果在调用函数时未传递该参数的值，则使用给定的默认值；但如果指定了值，则忽略此默认值，而是使用传递的值。考虑以下示例：

```cpp
#include <iostream>

using namespace std;

int sum(int a, int b=20) {

    int result;
    result = a + b;

    return (result);
}

int main () {
// local variable declaration:
int a = 100;
int b = 200;
int result;

// calling a function to add the values.
result = sum(a, b);
cout << "Total value is :" << result << endl;

// calling a function again as follows.
result = sum(a);
cout << "Total value is :" << result << endl;

return 0;
}
```

当上述代码被编译和执行时，它会生成以下结果：

```
Total value is :300
Total value is :120
```

## 函数参数

函数用于为程序提供模块化。使用函数创建应用程序使其更易于理解、编辑、检查错误等。

### 函数的语法

```
return-type function-name (parameters)
{
// function-body
}
```

- **返回类型 (return-type)** : 表示函数将返回什么。它可以是 int, char, 某个指针或甚至是一个类对象。可能存在不返回任何内容的函数，它们被标记为 **void**。
- **函数名 (Function Name)** : 是函数的名称，使用函数名来调用它。
- **参数 (Parameters)** : 是用于保存函数调用时传递的实参数值的变量。函数可以包含或不包含参数列表。

```cpp
void sum(int x, int y)
{
    int z;
    z = x + y;
    cout << z;
}

int main()
{
    int a = 10;
    int b = 20;
    sum (a, b);
}
```

这里，a 和 b 被作为实参发送，而 x 和 y 是形参，它们将保存 a 和 b 的值以在函数内部执行所需的运算。

- **函数体 (Function body)** : 是编写代码语句的部分。

## 声明、定义和调用函数

函数声明是为了告知编译器该函数的存在。提及函数的返回类型、其名称和参数列表。函数体在其定义中编写。让我们通过一个例子来理解这一点。

> 返回类型定义并约束从子程序或方法返回值的类型。

```cpp
#include <iostream>

using namespace std;

int sum (int x, int y); //declaring function

int main()
{
    int a = 10;
    int b = 20;
    int c = sum (a, b); //calling function
    cout << c;
}

int sum (int x, int y) //defining function
{
    return (x + y);
}
```

这里，最初函数被声明，没有函数体。然后在 `main()` 函数内部调用它，由于函数返回两个值的和，因此使用 c 来存储 sum 的值。最后，定义函数，其中提及了函数体。我们也可以一起声明和定义函数，但必须在调用之前完成。

## 调用函数

函数通过其名称被调用。如果函数没有参数，可以使用其名称直接调用。但对于有参数的函数，我们有两种调用方式，

1. 按值调用
2. 按引用调用

**参数 (Parameter)** 是一种特殊类型的变量，用于在子程序中引用作为输入提供到子程序的数据片段之一。

## 按值调用

在这种调用技术中，我们传递存储在或复制到函数形式 **参数 (parameters)** 中的实参数值。因此，原始值不变，只有函数内部的参数发生变化。

```cpp
void calc(int x);

int main()
{
    int x = 10;
    calc(x);
    printf("%d", x);
}

void calc(int x)
{
    x = x + 10;
}
```

输出 : 10

理论

在这种情况下，实际变量 x 没有改变，因为我们按值传递参数，因此传递的是 x 的副本，该副本被修改，并且当函数结束（超出作用域）时该复制的值被销毁。所以 `main()` 中的变量 x 仍然具有值 10。

但我们可以通过使函数 **calc()** 返回一个值并将该值存储在 x 中来修改此程序以改变原始的 x。

```cpp
int calc(int x);

int main()
{
    int x = 10;
    x = calc(x);
    printf("%d", x);
}

int calc(int x)
{
    x = x + 10;
    return x;
}
```

输出 : 20

## 按引用调用

在这里，我们传递变量的地址作为参数。在这种情况下，形式参数可以被视为引用或指针，在这两种情况下，它们都会改变原始变量的值。

```cpp
void calc(int *p);

int main()
{
    int x = 10;
    calc(&x);   // passing address of x as argument
    printf("%d", x);
}

void calc(int *p)
{
    *p = *p + 10;
}
```

输出: 20

## 按值传递

有许多方法可以让值进入和离开函数，其中一些仅适用于成员函数。通过仔细使用 **const**，你可以使代码更安全，确保不应该改变的变量受到保护，防止意外修改。

**const** 是一个类型限定符:[a] 应用于数据类型的关键字，表示数据是常数（不变化）。

## 简单函数

这里有一个简单的函数，给定一个整数，返回该整数的 3 倍。

*按值传递 (call by value)*

```cpp
int triple(int number) {
    number=number*3;
    return number;
}

int main() {
    int i = 7;
    int j = triple(i);
}
```

i 是“按值传递”的，这意味着 number 最初被赋予 i 的值，但在那之后变量之间没有连接。最后 i 将是 7，而 j 将是 21。

## 按引用传递 (call by reference)

有时你想通过将其传递给函数来改变一个变量。在这种情况下，你需要使用“按引用传递”。

```cpp
int triple(int& number) { // note the ampersand
    number=number*3;
    return number;
}

int main() {
    int i = 7;
    int j = triple(i);
}
```

这里 number 是 main 中 i 的某种别名。在对 triple 的调用之后，main 中的 i 将是 21，j 也将是 21。

## 使用 const

const 关键字可以以几种方式使用，以防止值被改变。例如，如果前一个例子的 triple 被改为以下形式，代码将无法编译，因为 number 不能被改变。

```cpp
int triple(const int& number) {
    number=number*3;
    return number;
}


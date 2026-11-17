

## 图2 pow函数作为黑盒

> 调用函数时提供参数。返回值是函数计算的结果。

当另一个函数调用pow函数时，它会提供“输入”，例如调用pow(2, 3)中的表达式2和3。这些表达式称为参数。这种术语避免了与其他输入（例如人类用户提供的输入）混淆。同样，pow函数计算的“输出”称为返回值。

函数可以有多个参数，但只有一个返回值。请注意，函数的返回值是返回给调用函数的，而不是显示在屏幕上。例如，假设你的程序包含语句double z = pow(2, 3);

当pow函数返回其结果时，返回值存储在变量z中。如果你想显示该值，需要添加诸如cout << z之类的语句。

此时，你可能会好奇pow函数如何执行其工作。例如，pow(2, 3)如何计算2^3是8？是通过2 x 2 x 2相乘吗？还是通过对数？幸运的是，作为函数的用户，你不需要知道函数是如何实现的。你只需要知道函数的规格说明：如果你提供参数x和y，函数返回x^y。工程师使用“黑盒”一词来描述具有给定规格但未知实现的设备。你可以把pow看作一个黑盒，如图2所示。

![](img/a735f9b626e35f219906b2e4385b73b7_222_1.png)

虽然恒温器通常是白色的，但你可以把它看作一个黑盒。输入是所需温度，输出是发送给加热器或空调的信号。

- 1. 考虑函数调用pow(2, 2)。参数和返回值是什么？
- 2. 函数调用pow(pow(2, 2), 2)的返回值是什么？
- 3. C++标准库中的ceil函数接受一个参数x并返回不小于x的最小整数。ceil(2.3)的返回值是什么？
- 4. 在不知道ceil函数如何实现的情况下，可以确定自测3的答案。使用工程术语来描述ceil函数的这一方面。

**立即练习** 现在你可以尝试本章末尾的练习：R5.1，P5.1。

## 5.2 实现函数

在本节中，你将学习如何根据给定规格实现函数。我们将使用一个非常简单的示例：一个计算给定边长立方体体积的函数。

![](img/a735f9b626e35f219906b2e4385b73b7_223_0.png)

cube_volume函数使用给定的边长来计算立方体的体积。

定义函数时，你需要为函数命名，为每个参数的每个变量命名，并指定结果的类型。

编写此函数时，你需要

- 为函数选择一个名称（cube_volume）。
- 为每个参数声明一个变量（double side_length）。这些变量称为参数变量。
- 指定返回值的类型（double）。

将所有这些信息组合起来，形成函数定义的第一行：

```
double cube_volume(double side_length)
```

接下来，指定函数体：调用函数时执行的语句。

边长为s的立方体的体积是s x s x s。但是，为了更清晰，我们的参数变量被称为side_length，而不是s，因此我们需要计算side_length * side_length * side_length。

我们将把这个值存储在名为volume的变量中：

```
double volume = side_length * side_length * side_length;
```

为了返回函数的结果，使用return语句：

```
return volume;
```

函数体用大括号括起来。以下是完整的函数：

```
double cube_volume(double side_length)
{
   double volume = side_length * side_length * side_length;
   return volume;
}
```

return语句将函数的结果返回给调用者。

![](img/a735f9b626e35f219906b2e4385b73b7_224_0.png)

让我们使用这个函数。我们将提供一个main函数，它调用cube_volume函数两次。

```
int main()
{
    double result1 = cube_volume(2);
    double result2 = cube_volume(10);
    cout << "A cube with side length 2 has volume " << result1 << endl;
    cout << "A cube with side length 10 has volume " << result2 << endl;
    return 0;
}
```

当函数使用不同的参数调用时，函数返回不同的结果。考虑调用cube_volume(2)。参数2对应于side_length参数变量。因此，在此调用中，side_length为2。函数计算side_length * side_length * side_length，即2 * 2 * 2。当函数使用不同的参数调用时，例如10，则函数计算10 * 10 * 10。

现在我们将两个函数合并到一个测试程序中。因为main调用cube_volume，所以在定义main函数之前，cube_volume函数必须已知。这可以通过在源文件中将cube_volume放在第一个、main放在最后来轻松实现。（有关替代方案，请参见第203页的专题5.1。）

## 语法5.1 函数定义

![](img/a735f9b626e35f219906b2e4385b73b7_224_1.png)

以下是完整的程序。请注意描述函数行为的注释。（编程提示5.1在第199页描述了注释的格式。）

### ch05/cube.cpp

```
#include <iostream>
using namespace std;
/*
Computes the volume of a cube.
@param side_length the side length of the cube
@return the volume
*/
double cube_volume(double side_length)
{
   double volume = side_length * side_length * side_length;
   return volume;
}
int main()
{
   double result1 = cube_volume(2);
   double result2 = cube_volume(10);
   cout << "A cube with side length 2 has volume " << result1 << endl;
   cout << "A cube with side length 10 has volume " << result2 << endl;
   return 0;
}
```

### 程序运行

```
A cube with side length 2 has volume 8
A cube with side length 10 has volume 1000
```

![](img/a735f9b626e35f219906b2e4385b73b7_225_0.png)

- 5. cube_volume(3)的值是多少？
- 6. cube_volume(cube_volume(2))的值是多少？
- 7. 通过调用pow函数，提供cube_volume函数体的替代实现。
- 8. 定义一个函数square_area，计算给定边长正方形的面积。
- 9. 考虑此函数：
  ```
  int mystery(int x, int y)
  {
     double result = (x + y) / (y - x);
     return result;
  }
  ```
  调用mystery(2, 3)的结果是什么？

**立即练习** 现在你可以尝试本章末尾的练习：R5.2，P5.2，P5.7。

## 函数注释

每当你编写函数时，都应该*注释*其行为。注释是为人类读者而非编译器编写的，函数注释的布局没有通用标准。在本书中，我们将使用以下布局：

```
/**
 * Computes the volume of a cube.
 * @param side_length the side length of the cube
 * @return the volume
 */
double cube_volume(double side_length)
{
   double volume = side_length * side_length * side_length;
   return volume;
}
```

> 函数注释解释函数的目的、参数和返回值的含义以及任何特殊要求。

这种特定的文档风格借鉴自Java编程语言。它也广泛得到C++工具的支持，例如Doxygen工具（www.doxygen.org）。注释的第一行描述函数的目的。每个@param子句描述一个参数变量，@return子句描述返回值。请注意，函数注释不记录实现（*函数如何执行其操作*），而是记录设计（*函数做什么、其输入及其结果*）。注释允许其他程序员将函数用作“黑盒”。

## 5.3 参数传递

参数变量保存函数调用中提供的参数值：

在本节中，我们将研究将参数传递给函数的机制。当调用函数时，会创建其*参数变量*（参数变量的另一个常用术语是*形式参数*）。在函数调用中，为每个参数变量提供一个表达式，称为*参数*（此表达式的另一个常用术语是*实际参数*）。每个参数变量都用相应参数的值进行初始化。考虑图3所示的函数调用：

```
double result1 = cube_volume(2);
```

![](img/a735f9b626e35f219906b2e4385b73b7_226_0.png)

水果派食谱可能会说使用任何种类的水果。这里，“水果”是参数变量的一个示例。苹果和樱桃是参数的示例。


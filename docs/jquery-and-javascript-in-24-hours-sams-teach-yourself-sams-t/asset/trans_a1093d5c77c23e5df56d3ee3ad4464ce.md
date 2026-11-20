

findArea() 函数的函数原型在第 3 行。函数的代码包含在第 25-28 行。比较原型的名称、返回类型和参数类型：它们是相同的，但原型中的参数名为 length 和 width，而在函数中为 l 和 w。这种区别无关紧要，因为参数类型匹配。

**注意**

如果将 Area.cpp 中函数的定义移至其调用之前，则不需要原型。虽然在小型程序（如本书中创建的程序）中这是一个可行的解决方案，但在较大的编程项目中，确保所有函数在使用前都已定义会更加麻烦。使用原型声明所有函数可使您无需考虑此问题。

## 将变量与函数一起使用

函数以多种不同的方式处理变量。调用函数时，可以将变量指定为参数。可以在函数中创建变量，并在函数完成时使其不再存在。变量也可以由函数和程序的其余部分共享。

### 局部变量

在函数中创建的变量称为 *局部变量*，因为它仅在函数内部局部存在。当函数返回时，其所有局部变量均不再可供程序使用。

局部变量的创建方式与其他变量相同。函数接收的参数也被视为局部变量。清单 5.2 中的 Temperature 程序使用局部变量将以华氏度表示的温度值转换为摄氏度。

#### 清单 5.2 Temperature.cpp 的完整文本

```
1: #include <iostream>
2:
3: float convert(float);
4:
5: int main()
6: {
7:    float fahrenheit;
8:    float celsius;
9:
10:   std::cout << "Please enter the temperature in Fahrenheit: ";
11:   std::cin >> fahrenheit;
12:   celsius = convert(fahrenheit);
13:   std::cout << "\nHere's the temperature in Celsius: ";
14:     std::cout << celsius << "\n";
15:     return 0;
16: }
17:
18: // function to convert Fahrenheit to Celsius
19: float convert(float fahrenheit)
20: {
21:     float celsius;
22:     celsius = (fahrenheit - 32) * 5 / 9;
23:     return celsius;
24: }
```

以下是使用用户输入的华氏度值 77、32 和 85 运行程序三次所产生的输出：

请输入华氏度温度：77
以下是摄氏度温度：25

请输入华氏度温度：32
以下是摄氏度温度：0

请输入华氏度温度：85
以下是摄氏度温度：29.4444

该程序在第 19-24 行定义了一个 convert() 函数，该函数接受一个参数：名为 fahrenheit 的 float 值。

第 21 行声明了一个名为 celsius 的局部变量，并在第 22 行为其赋值。该值使用将华氏度转换为摄氏度的三步公式确定：

- 1. 从数字中减去 32。
- 2. 将结果乘以 5。
- 3. 将该结果除以 9。

转换后的值由函数在第 23 行返回。当函数结束时，局部变量 fahrenheit 和 celsius 将不再存在，且无法再使用。

在 main() 方法中，创建了一个名为 fahrenheit 的变量来保存用户输入的值。一个名为 celsius 的变量保存该温度的转换版本。这些变量与 convert() 函数中的局部变量同名，但它们是不同的变量。

它们之所以不同，是因为它们在不同的作用域中创建。变量的作用域是变量存在的程序部分。作用域决定变量在程序中可用的时间以及可以访问的位置。在块内声明的变量具有该块的作用域。当块以结束 } 大括号结束时，变量将不可用。

您可以在任何块内声明变量，例如 if 条件语句或函数。

## 全局变量

可以在 C++ 程序的所有函数之外（包括 main() 函数）定义变量。这些变量称为全局变量，因为它们在程序中到处都可用。

在任何函数之外定义的变量具有全局作用域，因此可从程序中的任何函数访问，包括 main()。

清单 5.3 中的 Global 程序是 Temperature 的修订版，使用了全局变量。

#### 清单 5.3 Global.cpp 的完整文本

```
1: #include <iostream>
2:
3: void convert();
4:
5: float fahrenheit;
6: float celsius;
7:
8: int main()
9: {
10:
11: std::cout << "Please enter the temperature in Fahrenheit: ";
12: std::cin >> fahrenheit;
13: convert();
14: std::cout << "Here's the temperature in Celsius: ";
15: std::cout << celsius << "\n";
16: return 0;
17: }
18:
19: // function to convert Fahrenheit to Celsius
20: void convert()
21: {
22: celsius = (fahrenheit - 32) * 5 / 9;
23: }
```

编译并运行后，该程序的运行方式与 Temperature 程序完全相同，尽管代码存在几个显著差异。

float 变量 fahrenheit 和 celsius 在第 5–6 行声明，位于 main() 函数和 convert() 函数之外。这使它们成为全局变量，可以在任何地方使用，而无需考虑作用域。

由于变量是全局的，`convert()` 函数不接受参数，并使用全局 `fahrenheit` 来转换摄氏度值。该函数也不返回值，使用 `void` 作为其返回类型，因为它将转换后的温度存储在全局 `celsius` 中。

虽然全局变量在此示例中可能似乎很有用，但在您创建的更复杂的程序中采用这种方法是在找麻烦。全局变量容易导致难以查找的错误。全局变量的值可以在程序中的任何语句中更改，因此如果出现错误，您必须逐行检查直到找到错误。

变量作用域的一个优点是，当变量包含您意想不到的值或被不当使用时，它限制了必须检查的程序部分。

`global` 程序是本书中唯一使用全局变量的程序。既然您了解了它们，就忘记您刚才学到的一切。

## 函数参数

函数以函数参数的形式接收信息。只要参数之间用逗号分隔，就可以有多个参数，或者函数可以完全不带参数调用。发送到函数的参数不必是相同的数据类型。例如，函数可以用一个整数、两个长整型和一个字符作为参数来调用。

任何有效的 C++ 表达式都可以作为函数参数，包括常量、数学和逻辑表达式以及返回值的其他函数。

传递给函数的参数是该函数内的局部变量，即使它们与调用函数的语句作用域内的变量同名。

请参考以下示例代码，它似乎交换两个变量的值：

```
int x = 4, y = 13;
swap(x, y);

void swap(int x, int y) {
  int temp = x;
  x = y;
  y = temp;
}
```

与您可能预期的相反，`swap()` 函数并未交换变量值以使 x 等于 13 且 y 等于 4。相反，变量保留其原始值。原因是 `swap()` 函数接收的参数是该函数内的局部变量。更改它们的值不会影响在调用 `swap()` 之前创建的同名变量。

对函数参数所做的更改不会影响调用函数中的值。这称为按值传递，因为值被传递给函数，并且每个参数都会制作一个本地副本。这些本地副本的处理方式与任何其他局部变量相同。

swap() 函数交换作为参数接收的局部变量，而保留用于调用 swap() 的变量不变。

因为变量是按值传递给函数的，所以 swap() 函数无法工作。

从第 10 小时 "创建指针" 开始，您将学习几种按值传递的替代方案，这些方案使函数能够更改传递给它们的变量。

## 从函数返回值

函数返回一个值或 void。

要从函数返回值，关键字 return 后跟要返回的值。该值可以是字面量、变量或表达式，因为所有表达式都会产生一个值。

以下是一些示例：

```
return 5;
return (x > 5);
return (convert(fahrenheit));
```

这些都是允许的 return 语句，前提是 convert() 返回一个值。第二条语句中返回的值在 x 小于或等于 5 时为 false，否则为 true。

执行 return 语句时，程序执行会立即返回到调用函数的语句。return 后面的任何语句都不会执行。

函数中可以有多个 return 语句。清单 5.4 中的 LeapYear 程序演示了这一点。

#### 清单 5.4 LeapYear.cpp 的完整文本

```
1: #include <iostream>
2:
3: bool isLeapYear(int year);
4:
5: int main()
6: {
7:   int input;
8:   std::cout << "Enter a year: ";
9:   std::cin >> input;
10: if (isLeapYear(input))
11:   std::cout << input << " is a leap year\n";
12: else
```


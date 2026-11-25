

## 清单 12.6 续

```
7: int x = 5, y = 10;
8:
9: std::cout << "Main. Before swap, x: " << x
10:<< " y: " << y << "\n";
11: swap(x, y);
12:
13: std::cout << "Main. After swap, x: " << x
14:<< " y: " << y << "\n";
15:
16: return 0;
17: }
18:
19: void swap(int& rx, int& ry)
20: {
21: int temp;
22: std::cout << "Swap. Before swap, rx: " << rx
23:<< " ry: " << ry << "\n";
24:
25: temp = rx;
26: rx = ry;
27: ry = temp;
28:
29: std::cout << "Swap. After swap, rx: " << rx
30:<< " ry: " << ry << "\n";
31: }
```

在程序的输出中，交换的成功得到了演示：

```
Main. Before swap, x:5 y: 10
Swap. Before swap, rx:5 ry:10
Swap. After swap, rx:10 ry:5
Main. After swap, x:10 y:5
```

与指针示例一样，声明了两个变量（第 7 行），它们的值在第 9 行和第 10 行显示。第 11 行调用函数 swap()，但请注意，传递的是 x 和 y，而不是它们的地址。调用函数只是传递变量。

当调用 swap() 时，程序执行跳转到第 17 行，在那里，参数类型和名称之间的引用运算符 & 将变量标识为引用。x 和 y 的值在第 20-21 行显示，但请注意不需要特殊运算符。这些是原始值的别名，可以像这样使用。

在第 24-26 行交换值，然后在第 28-29 行显示它们。程序执行跳回到调用函数，在第 12 行和第 13 行在 main() 中显示值。因为 swap() 的参数被声明为引用，所以 main() 中的值是按引用传递的，因此在 main() 中也会被更改。

引用提供了普通变量的便利性和易用性，同时具备指针的能力和按引用传递的能力。

## 理解函数头和原型

接受引用的 swap() 函数更易于使用，代码也更易于阅读。但是，调用函数如何知道值是按引用还是按值传递的？作为 swap() 的用户，程序员必须确保 swap() 确实会更改参数。

这是函数原型的另一种用途。通过检查原型中声明的参数（原型通常与头文件中的所有其他原型一起），程序员知道传递到 swap() 的值是按引用传递的，因此会被正确交换。

如果 swap() 是类的成员函数，类声明（同样可在头文件中找到）将提供此信息。

在 C++ 中，类的用户（任何其他类中使用该类的函数）依赖头文件来获取所需的所有信息；它充当类或函数的接口。实际实现对客户端隐藏。这使程序员能够专注于手头的问题，并使用类或函数，而无需关心其实现方式。

## 返回多个值

如前所述，函数只能返回一个值。如果需要从函数中获取两个值怎么办？解决此问题的一种方法是按引用将两个对象传递给函数。然后函数可以用正确的值填充这些对象。因为按引用传递使函数能够更改原始对象，这实际上让函数返回两个信息片段。这种方法绕过了函数的返回值，然后可以将其保留用于报告错误。

再次说明，这可以通过引用或指针来完成。清单 12.7 中的 ReturnPointer 程序演示了一个返回三个值的函数，其中两个作为指针参数，一个作为函数的返回值。

```
LISTING 12.7 The Full Text of ReturnPointer.cpp
1: #include <iostream>
2:
3: short factor(int, int*, int*);
4:
5: int main()
6: {
7: int number, squared, cubed;
8: short error;
9:
10: std::cout << "Enter a number (0 - 20): ";
11: std::cin >> number;
12:
13: error = factor(number, &squared, &cubed);
14:
15: if (error)
16: {
17: std::cout << "number: " << number << "\n";
18: std::cout << "squared: " << squared << "\n";
19: std::cout << "cubed: " << cubed << "\n";
20: }
21: else
22: {
23: std::cout << "Error encountered!\n";
24: return 0;
25: }
26:
27: short factor(int n, int *pSquared, int *pCubed)
28: {
29: short value = 0;
30: if (n > 20)
31: {
32: value = 1;
33: }
34: else
35: {
36: *pSquared = n*n;
37: *pCubed = n*n*n;
38: value = 0;
39: }
40: return value;
41: }
```

ReturnPointer 程序产生以下输出：

```
Enter a number (0 - 20): 3
number: 3
squared: 9
cubed: 27
```

在第 7 行，number、squared 和 cubed 被定义为 int。number 根据用户输入分配值。这个数字以及 squared 和 cubed 的地址被传递给函数 factor()。

factor() 检查第一个参数，该参数按值传递。如果它大于 20（此函数可以处理的最大值），它将其值设置为简单的错误值。请注意，factor() 的返回值保留用于此错误值或值 0，表示一切正常。该函数在第 39 行返回此值。

调用函数的用户实际需要的值，即数字的平方和立方，不是通过返回机制返回的，而是通过使用传递到函数中的指针直接更改值来返回的。在第 35 行和第 36 行，指针被分配它们的返回值。在第 37 行，value 被分配成功值 0。在第 39 行，value 被返回。

对该程序的一个改进可能是声明以下内容：

```
enum ERR_CODE { SUCCESS, ERROR };
```

然后，程序可以返回 SUCCESS 或 ERROR，而不是返回 0 或 1。除非另有说明，否则枚举常数根据其顺序被赋予整数值，因此第一个枚举值（SUCCESS）被赋予值 0，第二个被赋予值 1。

## 按引用返回值

尽管 ReturnPointer 程序可用，但可以通过使用引用而不是指针来使其更易于阅读和维护。清单 12.8 中的 ReturnReference 程序显示了重写后的相同程序，使用引用并包含 ERR_CODE 枚举。

## 清单 12.8 ReturnReference.cpp 的完整文本

```
1: #include <iostream>
2:
3: enum ERR_CODE { SUCCESS, ERROR };
4:
5: enum ERR_CODE factor(int, int&, int&);
6:
7: int main()
8: {
9:     int number, squared, cubed;
10:    ERR_CODE result;
11:
12:    std::cout << "Enter a number (0 - 20): ";
13:    std::cin >> number;
14:
15:    result = factor(number, squared, cubed);
16:
17:    if (result == SUCCESS)
18:    {
19:        std::cout << "\nnumber: " << number << "\n";
20:        std::cout << "squared: " << squared << "\n";
21:        std::cout << "cubed: " << cubed << "\n";
22:    }
23:    else
24:    {
25:        std::cout << "Error encountered!\n";
26:    }
27:
28:    return 0;
29: }
30:
31: ERR_CODE factor(int n, int &rSquared, int &rCubed)
32: {   if (n > 20)
33: {
34: return ERROR; // simple error code
35: }
36: else
37: {
38: rSquared = n*n;
39: rCubed = n*n*n;
40: return SUCCESS;
41: }
42: }
```

以下是 ReturnReference 程序的示例输出：

```
Enter a number (0 - 20): 3
number: 3
squared: 9
cubed: 27
```

ReturnReference 程序与 ReturnPointer 程序相同，有两个例外。ERR_CODE 枚举使第 34 行和第 40 行以及第 17 行的错误处理中的错误报告更加明确。

然而，更大的变化是 factor() 函数现在被声明为接受 squared 和 cubed 的引用，而不是指针。这使得对这些参数的操作更加简单且更易于理解。

## 总结

在这一小时中，您使用了引用，引用的作用与指针相似，有时会被误认为是指针。区别在于，指针是保存对象地址的变量，而引用是对象的别名。

理解指针和引用的区别很重要。

引用是另一个对象的别名，该对象称为目标。引用充当目标的替代名称。对引用采取的任何操作实际上都会影响目标。

引用提供了指针的能力，但语法更简单。

## 问答

问：如果指针可以做引用能做的一切，为什么要使用引用？
答：引用更易于使用和理解。间接性被隐藏，不需要反复解引用变量。


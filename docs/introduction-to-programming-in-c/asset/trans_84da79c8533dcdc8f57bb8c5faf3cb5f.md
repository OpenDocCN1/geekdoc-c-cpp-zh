

if (!(counter%2))
    continue;
    product *= counter;
}
cout << "The product of the positive odd integers less than "
     << counter << " is " << product << endl;
return 0;
}

运行程序显示的输出为

小于 10 的正奇数的乘积为 945

该程序通过对变量 counter 的当前值取模 2，对所有 counter 为偶数的值采用 continue 路径。

如果该值为 0，即 false，则跳过作用域其余部分的执行。

下一个程序说明了在 while 语句作用域内使用 break 语句。程序提示用户输入最多十个整数。while 循环的条件子句被编程为允许计算最多十个整数。但是，如果当前计算的整数之和大于 100，与最终 if 语句关联的 break 语句会导致循环终止。执行立即转到循环作用域终结符之后的下一条语句，在本程序中是其最终的 cout 语句，其中显示当前程序执行的和与计数。

```
#include <iostream>
using namespace std;

int main ()
{ int counter = 0, product = 1, nr = 10;
cout << "The program will terminate normally after " << endl
<< "the sum of the integers is greater than 100" << endl
<< "or the counter of the while clause is greater than 10."
<< endl;
while (counter < nr) {
++counter;
product *= counter;
if ( product > 100) break;
}
cout << "Product is " << product << " with count " << counter
<< endl;
return 0;
}
```

该程序输出的最后一行将是

**乘积为 120，计数为 5**

continue 和 break 语句在解决 while 和 for 循环内的程序流问题时非常有用。但是，它们是从循环本身的作用域内控制循环的继续执行，而不是从循环头部的条件子句控制。因此，它们应在循环中谨慎使用，如果使用的话。

通常，重新设计迭代循环及其头部将使我们能够更清晰地编程循环，而无需使用 continue 和 break 语句。

break 语句的一个附加特性是它可以将目标标签的名称作为操作数。强烈不鼓励使用此特性，因为它的功能完全像 goto 语句，会创建无结构的、面向循环的程序，这些程序可能变得非常难以维护。

### 3.6.5 无限循环

既然我们已从 for 语句头部移除了初始化代码和迭代终止代码，我们还应该意识到可以移除条件子句，从而生成一个没有内容的 for 语句头部，如下所示。

```
for (;;)
```

如果 for 语句包含这种头部，则控制条件被理解为始终为 true。因此，for 语句将继续永远执行，除非该 for 语句作用域内存在某个条件导致内部逻辑跳出 for 语句的作用域。以下程序说明了将前一个程序编写为无限循环的情况，该循环在 for 语句的作用域内包含一个 if 和一个 break 语句。

```
#include <iostream>
using std::cout;
using std::endl;

int main() {
   int counter = 0, product = 1;
   for (;;) {
      if (counter >= 10)
         break;
      product *= ++counter;
   }
   cout << "The value of the factorial of " << counter << " is "
      << product << endl;
   return 0;
}
```

遇到 break 语句时，迭代过程终止，执行转到该过程作用域之后的语句。

同样，while 语句和 do 语句也有无限形式。while 和 do 的 while 子句包含以下始终为真的条件子句。

```
while (1)
```

无限循环违反了 while 和 for 语句头部中迭代控制的概念，应予以避免。如果你觉得必须使用无限循环，那么很可能存在一种替代的条件子句表述，不需要无限循环。

在下一章中，我们将考虑上述程序的一个修订版，该版本使用 while 语句来控制输入到程序的数据流。该修订版将演示使用 while 语句的条件子句来管理数据流的更通用方法。

### 学生练习

- 1. 编写一个程序，使用 sizeof 运算符来确定并显示你系统上以下变量类型的字节大小：char、int 和 double。
- 2. 编写一个程序，计算并显示前五十个正整数的和。
- 3. 编写另一个程序，计算并显示前五十个正整数的累加和。（累加和是将当前数字及其所有前驱相加而累积得到的和。因此，该程序将显示五十个累加和。）
- 4. 编写另一个程序，计算并显示前五十个正奇整数。此外，程序显示这些整数的和。
- 5. 编写一个程序，计算并显示前十个正奇整数的乘积。
- 6. 编写一个程序，计算并显示前十个正整数的阶乘。正整数的阶乘是从 1 到包括该整数本身的所有整数的乘积。
- 7. 编写一个程序，计算并显示前十个斐波那契数。前两个斐波那契数是整数 0 和 1，任何后续斐波那契数的通用公式是它等于其两个直接前驱之和。因此，第三个斐波那契数是 1，第四个是 2，依此类推。

## 第 4 章

## 键盘输入简介

计算机编程的基本范式——输入、处理、输出——表明我们还应涵盖程序输入的内容。既然我们已使用 cout 对象和基本流程控制编程涵盖了向用户显示器输出的内容，我们还应包含一些关于键盘输入的入门材料。此材料由 cin 对象涵盖。

### 4.1 cin 对象

对于 cin 对象，运算符 >> 被定义为其输入运算符，并且为基本输入字段类型（即 int、float、double 和 char）定义了该运算符的基本形式。与 cout 对象相比，cin 对象在基本 C++ 编程中更为复杂，因为它正在将数据接收到程序中，并且必须对这些输入数据进行测试，以确定其是否适合正在输入的字段。通常会执行两项测试以确保最低数据完整性。

第一项测试是通过调用 cin.eof() 来测试 cin 对象是否到达文件末尾。就键盘输入而言，文件末尾意味着用户打算不再通过键盘向程序输入更多数据。在许多系统上，可以通过输入 Control-Z 命令来实现键盘输入的文件末尾。（按下并按住键盘上的 Ctrl 键，同时按下 Z 键，最后释放两个键。）文件末尾命令是特权命令，必须在对输入数据进行任何其他测试之前对其进行测试。如果用户输入 Control-Z 命令，用户应从程序运行中释放并返回到系统的命令模式，而无需任何进一步的可见程序活动。

cin 对象的第二项测试是根据字段类型检查良好数据，使用调用 cin.good()。此系统测试的包容性较低，因为它主要面向数值数据（即 int、float 和 double）的有效性。如果将非数值输入值输入到这三种类型之一的字段中，程序应向运行时用户发送错误消息，指出已输入无效数据。视情况而定，程序可能会随即终止，或尝试允许用户重新输入适当数据。另一方面，对于 char 类型的数据，不需要此测试，因为所有键盘输入数据值对于 char 字段都是可接受的。

以下示例提供了针对数值 int 数据字段输入的示例测试。请注意，cin 对象在此程序的全局区域中通过 using 语句隐式引用，以说明其存在，尽管它包含在 namespace std 中。

```
#include <iostream>
using namespace std;

int main ()
{ int a;
  cout << "Please enter an integer value: ";
```


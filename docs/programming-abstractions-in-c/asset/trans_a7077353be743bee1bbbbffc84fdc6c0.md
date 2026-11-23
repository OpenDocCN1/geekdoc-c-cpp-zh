

## 图 6-13 TokenScanner 类的私有部分

```cpp
/*
 * File: tokenscannerpriv.h
 * ------------------------
 * This file contains the private section for the TokenScanner class.
 */

private:

/* Instance variables */
std::string buffer;        /* The input string containing the tokens */
int cp;                    /* The current position in the buffer */
bool ignoreWhitespaceFlag; /* Flag set by a call to ignoreWhitespace */

/* Private methods */
void skipWhitespace();
```

## 图 6-14 简化的 TokenScanner 类的实现

```cpp
/*
 * File: tokenscanner.cpp
 * ----------------------
 * This file implements the TokenScanner class.  Most of the methods
 * are straightforward enough to require no additional documentation.
 */

#include <cctype>
#include <string>
#include "tokenscanner.h"
using namespace std;

TokenScanner::TokenScanner() {
  /* Empty */
}

TokenScanner::TokenScanner(string str) {
  setInput(str);
}

void TokenScanner::setInput(string str) {
  buffer = str;
  cp = 0;
}

bool TokenScanner::hasMoreTokens() {
  if (ignoreWhitespaceFlag) skipWhitespace();
  return cp < buffer.length();
}
```

## 图 6-14 简化的 TokenScanner 类的实现（续）

```cpp
/*
 * Implementation notes: nextToken
 *
 * This method starts by looking at the character at the current character
 * indicated by the index cp. If that index is past the end of the string,
 * nextToken returns the empty string. If that character is alphanumeric,
 * nextToken scans ahead until it finds the end of that word; if not,
 * nextToken returns that character as a one-character string.
 */
string TokenScanner::nextToken() {
    if (ignoreWhitespaceFlag) skipWhitespace();
    if (cp >= buffer.length()) {
        return "";
    } else if (isalnum(buffer[cp])) {
        int start = cp;
        while (cp < buffer.length() && isalnum(buffer[cp])) {
            cp++;
        }
        return buffer.substr(start, cp - start);
    } else {
        return string(1, buffer[cp++]);
    }
}

void TokenScanner::ignoreWhitespace() {
    ignoreWhitespaceFlag = true;
}

/*
 * Implementation notes: skipWhitespace
 *
 * This method is a private method and is therefore not exported. It
 * does, however, need to be declared in the private section of the
 * class, which is contained in the tokenscannerpriv.h file. This
 * method is called from both hasMoreTokens and nextToken.
 */
void TokenScanner::skipWhitespace() {
    while (cp < buffer.length() && isspace(buffer[cp])) {
        cp++;
    }
}
```

## 6.5 将程序封装为类

本章中你所见到的大多数类定义都会创建新的抽象类型，你可以像使用原始对象一样使用它们。例如，一旦你定义了 Rational 类，就可以像在 C++ 中使用原始类型那样使用 Rational 对象。你可以声明持有 Rational 值的变量，为这些变量赋予新值，使用运算符组合它们，在 cout 上打印它们，并将它们存储在任何集合类中。处理有理数的程序通常会创建许多 Rational 对象，它们都是同一个类的实例。

然而，即使你从不打算拥有某个特定类的多个对象，类仍然很有用。例如，将程序编写为类而不是一组自由函数通常更有意义。这样做的主要优势是类提供了更好的封装。由于对任何私有数据的访问仅限于类本身，因此使用私有实例变量共享信息比使用全局变量要安全得多，而全局变量不提供这种安全性。

作为这种技术的示例，图 6-15 中的程序展示了如何将图 5-5 中的结账队列模拟重新设计为类。在新设计中，自由函数 runSimulation 和 printReport 成为新 CheckoutLineSimulation 类中的公共方法。鉴于这些方法的主体与之前完全相同，这一变化本身对代码复杂度的影响不大。然而，变化的是这些函数之间共享的信息现在可以存储在实例变量中，而无需作为参数传递。能够在类的所有方法之间共享对这些数据的访问，大大减小了参数列表的大小和复杂度，在本例中，参数列表从三个参数缩减为零。

当你使用这种方法时，main 函数通常会变得短得多。它声明一个封装程序操作的类的对象，然后调用启动所需的公共方法，如图 6-15 中 main 的定义所示：

```cpp
int main() {
    CheckoutLineSimulation simulation;
    simulation.runSimulation();
    simulation.printReport();
    return 0;
}
```

使用类的优势随程序复杂度的增加而增加。本书中的程序仅在这样做能简化代码时才使用这种技术。

## 图 6-15 基于类的结账队列模拟版本

```cpp
/* File: CheckoutLineClass.cpp
 * This program duplicates the CheckoutLine program from Chapter 5,
 * but embeds the entire program in a class definition.
 */
#include <iostream>
#include <iomanip>
#include "queue.h"
#include "random.h"
using namespace std;

/* Constants */
const double ARRIVAL_PROBABILITY = 0.05;
const int MIN_SERVICE_TIME = 5;
const int MAX_SERVICE_TIME = 15;
const int SIMULATION_TIME = 2000;

/*
 * Class: CheckOutLineSimulation
 * This class encapsulates the code and data for the simulation.
 */
class CheckOutLineSimulation {
public:
   void runSimulation() {
      ... same as in Figure 5-5 ...
   }
   void printReport() {
      ... same as in Figure 5-5 ...
   }
private:
   int nServed;          /* Number of customers served */
   int totalWait;        /* Sum of all customer waiting times */
   int totalLength;      /* Sum of the queue length at each time step */
};

/* Main program */
int main() {
   CheckOutLineSimulation simulation;
   simulation.runSimulation();
   simulation.printReport();
   return 0;
}
```

## 摘要

本章的主要目的是为你提供自行设计和实现类所需的工具。本章中的示例侧重于将数据和操作封装为一个连贯整体的类，将更复杂的继承问题留到第 17 章。

本章涵盖的重要要点包括：

- 在许多应用程序中，将多个独立的数据值组合成单个抽象数据类型很有用。C++ 提供了几种以这种方式封装数据的策略。在最低级别，C++ 继续支持定义 C 风格的结构类型。然而，在现代编程实践中，这种封装更常通过类来实现。

- 在 C++ 中，类被分为控制客户端对该部分字段和方法访问权限的区段。类的公共部分对所有客户端可访问；私有部分仅对实现可访问。在现代面向对象编程中，实例变量在私有部分中声明。一个类可以通过将其他函数和类声明为友元，来授予它们访问其私有数据的权限。

- 给定一个是结构体或类的复合对象，你使用点运算符来选择单个组件。客户端只能在该字段位于公共部分时才能从复合对象中选择字段。然而，类的实现可以访问该类所有对象的私有成员。

- 类定义通常导出一个或多个构造函数，负责初始化该类的对象。一般来说，所有类定义都包含一个不带参数的默认构造函数。

- 为客户端提供访问实例变量值的方法称为 getter；允许客户端更改实例变量值的方法称为 setter。在对象创建后不给客户端任何机会更改对象值的类被称为不可变类。

- 接口导出的类定义通常将类方法的定义分离在接口和实现之间。.h 文件仅包含方法原型；这些方法的主体放在 .cpp 文件中。在 C++ 中，实现文件必须通过在方法名称前添加 :: 标记来指定每个方法所属的类。

- 类定义可以以两种方式之一重载标准运算符。将运算符定义为类方法意味着运算符是类的一部分，因此可以自由访问私有方法。将运算符定义为自由函数通常会产生更易读的代码，但这意味着运算符函数必须被指定为友元才能引用私有数据。


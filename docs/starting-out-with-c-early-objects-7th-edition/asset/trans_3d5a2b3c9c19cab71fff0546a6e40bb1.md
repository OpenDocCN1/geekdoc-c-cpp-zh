

使用循环且不使用递归，反之亦然，任何使用循环的函数都可以替换为等效的不使用循环的递归函数。

一般而言，使用递归的程序比使用迭代的程序开销更大。这是因为递归通常涉及多次函数调用，每次调用都会在运行时堆栈上创建一个新的激活记录。为了跟踪返回地址、创建函数的局部变量，最后在函数完成时销毁局部变量。本地计算机足够快，对于许多问题，人们不会注意到这种开销。然而，对于某些问题，例如使用递归和不使用递归的问题。在这种情况下，是否使用递归或迭代并没有太大区别。

然而，存在一些递归算法（如汉诺塔、斐波那契数列），在求解问题的过程中会反复重复对同一子问题的求解。此类算法往往效率极低，应始终避免使用，改用迭代。

一般而言，只要递归能提供自然的递归解法，且不会不必要地重复对子问题的求解，而基于迭代的等效解法要么不明显、要么难以实现，就应使用递归。

## 14.10 将所有内容串联起来：中缀表达式和前缀表达式

如果二元运算符写在其操作数之间，则称为中缀运算符，如表达式 x + y。如果写在操作数之前，则称为前缀运算符，如表达式 + x y。最后，如果写在操作数之后，则称为后缀运算符，如 x y +。由数字、变量和运算符组成的算术表达式，如果仅使用中缀运算符，则称为中缀表达式；如果仅使用前缀运算符，则称为前缀表达式；如果所有运算符都是后缀运算符，则称为后缀表达式。

### 表 14-2

| 中缀表达式 | 前缀表达式 | 后缀表达式 |
|---|---|---|
| 2 + 3 | + 2 3 | 2 3 + |
| 2 * 3 | * 2 3 | 2 3 * |
| x + 2 * y | + x * 2 y | x 2 * y + |
| x * (y + z) | * x + y z | x y z + * |
| x * y + z | + * x y z | x y * z + |

包含多个运算符的中缀表达式可以以不同的方式求值，从而得到不同的结果。考虑表达式 2 + 3 * 5。如果先加后乘，结果为 25。如果先乘后加，结果为 17。中缀表达式依赖于复杂的运算符优先级规则来确定运算的求值顺序。此外，有时必须在中缀表达式中使用括号来覆盖优先级规则。

前缀表达式和后缀表达式不存在这些缺点，既不需要优先级规则，也不需要括号。因为它们的运算符只是按遇到的顺序简单应用。前缀表达式和后缀表达式可以以非常紧凑的形式存储，从而节省所需的存储量。此外，前缀表达式和后缀表达式不需要处理括号或处理优先级，因此通常更简单。

然而，大多数编程语言使用中缀表示法。因为这是人们习惯的。许多编译器和解释器在内部将中缀表达式转换为前缀或后缀，因为它们可以利用存储和处理方面的处理效率。

在使用前缀表达式时，了解它们可以递归定义是有用的：
- 1. 单个变量（如 x）或数字（如 21）是前缀表达式。
- 2. 一个运算符后跟两个前缀表达式。
- 3. 一个运算符后跟两个前缀表达式。

基于此递归定义，我们将制定一种策略，将带有完整括号的中缀表达式转换为其前缀等效形式。如果表达式是标识符或数字，则它已经是前缀形式，在这种情况下无需任何操作。否则，我们需要通过将运算符放在其操作数之前来转换带有完整括号的中缀表达式，然后将此策略递归应用于其操作数。继续直到所有子表达式都已转换为前缀表达式。
- 1. 原始中缀表达式为 (x + 23) * y
- 2. 将最外层运算符放在其操作数之前，得到结果 * (x + 23) y。
- 3. 将相同策略递归应用于内部子表达式 x + 23，将 + 放在 x 和 23 之前，得到结果 * + x 23 y。
- 4. 将策略递归应用于 x、23 和 y。然而，这些都是基本情况，因此保持不变。该过程以结果 * + x 23 y 终止。

在使用前缀表达式获得一些实践经验后，让我们编写一个程序，读取前缀表达式，对其求值，并打印结果。请注意，前缀表达式不包含变量。

我们使用递归策略。基本情况是前缀表达式是单个数字时。在这种情况下，我们只需读取该数字并将其作为结果返回。否则，表达式不是单个数字，而必须由一个运算符后跟两个前缀表达式组成。要对这种表达式求值，我们读取运算符，然后递归求值两个前缀表达式以得到两个结果，然后将运算符应用于这两个结果。程序 14-11 中显示的递归函数 `prefix(&p)` 实现了此策略。

`prefix(&p)` 函数使用 `istream` 类的 `peek()` 成员函数来跳过空白字符并从前缀表达式中读取下一个字符。`peek()` 函数返回流中下一个可用字符，而不实际从流中读取它。如果 `peek()` 返回的字符不是空白字符，那么在跳过前导空白字符时，我们不会跳过属于表达式的一部分的字符。然后我们可以检查第一个非空字符是否是数字：如果是，我们知道前缀表达式是一个数字，并使用第 41 行的提取运算符读取它。

```
istream >> number;
```

以非空字符开头但不是数字的前缀表达式必须是一个运算符。在这种情况下，我们使用第 52 行的 `get()` 成员函数读取该字符：

```
ch = istream.get();
```

该程序的主函数一次只读取一行，将字符串转换为 `istringstream` 对象，然后调用 `prefix(&p)` 函数。用户可以在每行上输入多个前缀表达式。当用户输入空行时，程序终止。

## 程序 14-11

```
// This program evaluates prefix expressions.
#include <cstdlib>
#include <string>
#include <iostream>
#include <cctype>
#include <cstring>
using namespace std;

int prefixExp(istringstream& inStream); // Prototype

int main()
{
    istringstream input;
    cout << "Enter prefix expressions to evaluate. "
    << "Enter after each expression.\n"
    << "and press enter on a blank line to quit.\n\n";
    cout
    getline(cin, input); // Get prefix expression to evaluate. ";
    while (input.size() != 0)
    {
        // Convert string to istringstream
        istringstream inStream(input);
        istringstream exprStream(input);
        cout << prefixExp(exprStream) << endl;
        // Get next line of input
        cout << "Enter a prefix expression to evaluate. ";
        getline(cin, input);
    }
    return 0;
}
```

```cpp
//
// Takes an istream that contains a single prefix expression p *
// and returns the integer value of p
// **********************************************************
//
int prefixEval(istream& insPrefix)
{
  // Peek at first non-space character in prefix expression
  char ch = insPrefix.peek();
  while (isspace(ch))
  {
    ch = insPrefix.get(); // Read the space character
    ch = insPrefix.peek(); // Peek again
  }
  if (isdigit(ch))
  {
    // The prefix expression is a single number
    int number;
    insPrefix >> number;
    return number;
  }
  else
  {
    // The prefix expression is an operator followed
    // by two prefix expressions: Compute values of
    // the prefix expressions
    // Read the operator
  }
}
```


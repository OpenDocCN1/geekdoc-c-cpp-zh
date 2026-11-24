

值返回函数不仅限于返回数值结果，如前面的示例所示。当分支或循环取决于某个复杂条件时，布尔函数很有用。与其将条件直接编码到 If 或 While 语句中，不如调用布尔函数来形成控制表达式。

假设我们正在编写一个处理三角形的程序。该程序读取三个角度作为浮点数。然而，在对这些角度进行任何计算之前，我们希望通过将角度相加来确认它们的和等于 180 度，从而检查它们是否真正构成一个三角形。我们可以编写一个值返回函数，它以三个角度作为参数并返回一个布尔结果。这样的函数如下所示（回顾第 5 章，你应该只对浮点数进行近似相等性测试）：

```
#include <cmath> // For fabs()
...
bool IsTriangle(float angle1, float angle2, float angle3)
// This function returns true if its three incoming values
// add up to 180 degrees, forming a valid triangle, and
// false otherwise
{
    return (fabs(angle1 + angle2 + angle3 - 180.0) < 0.0000001);
}
```

以下程序展示了如何调用 IsTriangle 函数。（为了节省空间，函数定义未显示其文档。）

```
//********************************************************************
// Triangle program
// This program uses the IsTriangle function
//********************************************************************
#include <iostream>
#include <cmath>    // For fabs()

using namespace std;

bool IsTriangle(float, float, float);

int main()
{
   float angleA;    // Three angles of a potential triangle
   float angleB;
   float angleC;
   cout << "Triangle testing program; "
        << "a negative first angle ends the processing." << endl;
   cout << "Enter 3 angles: ";
   cin >> angleA;
   while (angleA >= 0)
   {
      cin >> angleB >> angleC;
      if (IsTriangle(angleA, angleB, angleC))
         cout << "The 3 angles form a valid triangle." << endl;
      else
         cout << "The 3 angles do not form a triangle." << endl;
      cout << "Enter 3 angles: ";
      cin >> angleA;
   }
   return 0;
}
//********************************************************************
bool IsTriangle(float angle1, float angle2, float angle3)
{
   return (fabs(angle1 + angle2 + angle3 - 180.0) < 0.0000001);
}
```

以下是输出：

```
Triangle testing program; a negative first angle ends the processing.
Enter 3 angles:
45 10 35
The 3 angles do not form a triangle.
Enter 3 angles:
45 45 90
The 3 angles form a valid triangle.
Enter 3 angles:
90 80 35
The 3 angles do not form a triangle.
Enter 3 angles:
-10
```

在三角形程序的 main 函数中，使用函数调用的 If 语句比直接编码整个条件要容易理解得多。当条件测试稍微复杂时，就应该使用布尔函数。

## 风格要点 命名值返回函数

![](img/bd41361c8cd4e736eeb035c1237fbe0f_582_0.png)

在第 8 章中，我们说过，命名 void 函数时使用祈使动词是良好的风格。偏好此做法的原因是，对 void 函数的调用是一个完整的语句，应该看起来像是对计算机的命令：

```
PrintResults(a, b, c);
DoThis(x);
DoThat();
```

然而，这种命名方案不适用于值返回函数。像这样的语句

```
z = 6.7 * ComputeMaximum(d, e, f);
```

大声读出来时会显得别扭：“将 z 设置为 6.7 乘以 d、e 和 f 的计算最大值。”

对于值返回函数，函数调用代表表达式中的一个值。代表值的事物，如变量和值返回函数，最好命名为名词或偶尔的形容词。听听大声读出这个语句时会好听多少：

```
z = 6.7 * Maximum(d, e, f);
```

你会将其读作“将 z 设置为 6.7 乘以 d、e 和 f 的最大值。”其他表示值而非动作的名称包括 SquareRoot、Cube、Factorial、StudentCount、SumOfSquares 和 SocialSecurityNum。如你所见，它们都是名词或名词短语。

布尔值返回函数（和变量）通常使用形容词或以 Is 开头的短语来命名。以下是一些示例：

- while (Valid(m, n))
- if (Odd(n))
- if (IsTriangle(s1, s2, s3))

在为值返回函数选择名称时，尽量使用名词或形容词，使名称暗示一个值，而不是对计算机的命令。

## 接口设计与副作用

值返回模块的接口设计与 void 模块的接口设计大致相同。我们只需列出模块需要什么以及必须返回什么。因为值返回模块只返回一个值，列表中只有一个标记为“Out”的项目：模块返回值。列表中的其他所有内容都标记为“In”，没有任何标记为“In/out”的项目。

从值返回模块返回多个值（通过修改调用者的参数）是一种副作用，因此应避免。如果你的接口设计要求返回多个值，则应使用 void 函数而不是值返回函数。

经验法则是避免在值返回模块的参数列表中使用引用参数，而应仅使用值参数。让我们看一个演示此规则重要性的函数。假设我们定义了以下函数：

```
int SideEffect(int& n)
{
    int result = n * n;
    n++;
    // Side effect
    return result;
}
```

此函数返回其传入值的平方，但在返回前还会递增调用者的参数。现在假设我们用以下语句调用此函数：

```
y = x + SideEffect(x);
```

如果 x 原来是 2，那么存入 y 的值是多少？答案取决于编译器生成代码以求值表达式的顺序。如果编译后的代码先调用函数，则答案是 7。如果它先访问 x 以准备将其与函数结果相加，则答案是 6。这种不确定性正是你不应该在值返回函数中使用引用参数的原因。会导致不可预测结果的函数不应该出现在编写良好的程序中。

此规则的一个例外是，当使用 I/O 流对象作为参数为 C++ 实现设计模块时。请记住，C++ 要求流对象作为引用参数传递。请记住，在函数中从文件读取或写入文件实际上是一种副作用。如果你选择走这条路，请务必在后条件中清楚地记录你的决定。

在值返回函数定义中仅使用值参数还有另一个优势：你可以使用常量和表达式作为参数。例如，我们可以使用字面量和其他表达式调用 IsTriangle 函数：

```
if (IsTriangle(30.0, 60.0, 30.0 + 60.0))
    cout << "The three angles form a valid triangle.";
else
    cout << "The 3 angles do not form a triangle.";
```

## 何时使用值返回函数

没有任何正式规则规定何时使用 void 函数和何时使用值返回函数，但以下是一些指导原则：

- 1. 如果模块必须返回多个值或修改调用者的任何参数，请勿使用值返回函数。
- 2. 避免使用值返回函数执行 I/O。如果必须这样做，请在后条件中清楚地记录副作用。
- 3. 如果模块只返回一个值且为布尔值，则使用值返回函数是合适的。
- 4. 如果只返回一个值并且将立即在表达式中使用，则使用值返回函数是合适的。
- 5. 存疑时，使用 void 函数。你可以通过添加一个额外的输出参数来携带计算结果，将任何值返回函数重新编写为 void 函数。
- 6. 如果 void 函数和值返回函数都可接受，请使用你觉得更舒适实现的形式。

值返回函数被纳入 C++ 是为了提供一种模拟数学函数概念的方法。C++ 标准库通过头文件 cmath 提供了一组常用的数学函数。这些函数的列表出现在附录 C 中。

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_585_0.png)

- 9.4.1 如果模块有三个 In 参数和一个 Out 参数，应该将其实现为 void 函数还是值返回函数？（第 432 页）
- 9.4.2 值返回函数与 void 函数的区别是什么？（第 422–424 页）
- 9.4.3 鉴于以下函数头，你将如何编写对它的调用，以传递值 98.6 并将结果赋给变量 fever？（第 422–424 页）
- bool TempCheck(float temp)
- 9.4.4 值返回函数返回多少个值？（第 422 页）


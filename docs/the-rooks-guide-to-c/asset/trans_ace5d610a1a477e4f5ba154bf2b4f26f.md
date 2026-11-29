

## 4.1 复习题

- 1. 下列哪一项是给类型为 **int** 的变量 x 赋值的不正确方式？

  (a) 7 = x;
  (b) **int** x = 7;
  (c) **int** x(7);
  (d) x = 7;

- 2. 下列哪一项是给类型为 **string** 的变量赋值的不正确方式？

  (a) **string** myString = "word";
  (b) **string** myString = 'word';
  (c) myString = "word";

- 3. 下面的代码不正确吗？如果不正确，为什么？如果正确，又为什么？

  ```cpp
  int x = 6, y;
  char myChar = 'x';
  y = myChar + x;
  ```

- 4. 编写一个程序，声明两个 **int** 变量和两个 **double** 变量。对你声明的每个整数变量分别加 5 和减 5。然后对你的 **double** 变量分别加 7.32 和减 7.32。然后把你的每个结果输出到屏幕上。

## 4.2 复习题答案

- 1. **a. 当我们把一个值存入变量时，变量位于赋值运算符的左边，而被存入该变量的值位于赋值运算符的右边。**

- 2. **b. 字符串字面量必须用双引号括起来，而不是单引号；单引号用于单个字符，例如 'b'。**

- 3. 这段代码不正确。它可能不会产生预期的结果；它试图把一个 **int** 和一个 **char** 相加，并把该值存储到类型为 **int** 的变量中。

## 第5章

### 输出

C++ 中的输出是通过 `cout` 对象（“console **输出**”）完成的。`cout` 对象把有用的信息打印到屏幕上供用户查看。例如，如果我们想用 *请输入你的名字* 来提示用户：我们就要使用 `cout`。当你刚开始学习 C++ 时，`cout` 极其重要，因为它让你能够显示任何变量的当前状态，并在程序的任何位置向用户提供反馈。让我们来编写一个向屏幕输出内容的程序：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    return 0;
}
```

符号 `<<` 称为**插入运算符**，它必须位于 `cout` 和你想显示到屏幕上的内容之间。在这个例子中，我们显示的是一个字符串字面量 `"Go Cadets!"`。如你所知，C++ 中的每条语句都以分号结尾，这一条也不例外。

不过，如果我们想打印更多内容呢？

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    cout << "You can do it!";
    return 0;
}
```

试着编译并运行它。它能运行，但这并不是我们真正想要的输出。你会得到：

Go Cadets!You can do it!

我们如何让它们分别显示在不同的行上呢？其中一种方法是使用 `endl` 对象。`endl` 的意思是“结束行”，当你想要结束一行并在下一行重新开始时使用——它就像在键盘上按下回车键。你还需要在字符串字面量和 `endl` 之间再加一个插入运算符。把这些放在一起看起来像这样：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!" << endl;
    cout << "You can do it!";
    return 0;
}
```

这会打印：

Go Cadets!
You can do it!

这样就更符合预期了。另外，我们可以把使用 `cout` 的两行合并成一行，像这样：

`cout << "Go Cadets!" << endl << "You can do it!";`

另一种实现方式不需要额外的插入运算符，就是使用特殊字符 `'\n'`。`'\n'` 是换行符；它会打印一个新行，就像 `endl` 对象一样。

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!\nYou can do it!";
    return 0;
}
```

这会打印：

Go Cadets!
You can do it!

我们可以与控制台输出对象一起使用的另一样东西是特殊字符 `'\t'`。打印这个字符等同于在键盘上按下 Tab 键，用于缩进和格式化。我们来看一个使用了换行符、制表符和一些文本的例子：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "\tGo Cadets!\nYou can do it!";
    return 0;
}
```

这段代码打印：

    Go Cadets!
You can do it!

我们并不总是必须用 `cout` 向屏幕输出文字。我们还可以打印 `int`、`double` 和 `float` 类型的变量，并控制小数点后出现的位数。例如，如果我们有一个包含值 3.14159265 的变量，我们可能只关心小数点后的前两位数字，只想把 3.14 输出到屏幕上。我们使用 `precision()` 成员函数来实现这一点。这个函数调用会使后续的 `float` 或 `double` 变量按照指定的小数位数打印。在下面的代码中，位数被设置为 2：

```cpp
#include <iostream>
using namespace std;
int main()
{
    double num = 3.14159265;
    cout.precision(2);
    cout << num << endl;
}
```

这段代码打印：

3.14

为了以类似电子表格的方式显示数据，我们可以创建字符字段，并使用 `width()` 和 `fill()` 成员函数设置每个字段中的字符数量。注意下面代码中 `left` 标志的使用，它把输出定位在字段的左侧；默认情况下输出位于右侧：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Norwich" << endl;
    cout.width(15);
    cout << "University" << endl;
    cout.fill('*');
    cout.width(20);
    cout << left << "Corps of Cadets" << endl;
}
```

上面的代码打印：

Norwich
    University
Corps of Cadets*****

### 5.1 复习题

- 1. 下列哪一项是向屏幕输出 Hello World 的正确方式？

  (a) output: "Hello World";
  (b) cout >> "Hello World";
  (c) cout << "Hello World";
  (d) console.output << "Hello World";

- 2. 下列哪一项是正确的方式，在一行输出 Hello!，并在下一行输出 Goodbye!？

  (a) cout >> "Hello!" >> "Goodbye!";
  (b) output: "Hello!\nGoodbye!";
  (c) cout << "Hello!" << \n << "Goodbye!";
  (d) cout << "Hello!" << '\n' << "Goodbye!";

- 3. 除了上一题的答案之外，再写出两种在屏幕上分两行打印 Hello! 和 Goodbye! 的替代方法。

- 4. 在 `main()` 中编写几行代码，使用 `width()` 和 `fill()` 函数在屏幕上打印 Programming!，并在其后打印 4 个 'x' 字符。

- 5. 编写代码，把值 124、12.376、z、1000000 和 strings! 作为彼此独立的值输出，并用空格分隔。

- 6. 下列程序的输出是什么？

  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  int main()
  {
      string shirt = "maroon", pants = "blue";

      cout << shirt << " " << pants << endl;
      return 0;
  }
  ```

### 5.2 复习题答案

- 1. c.

- 2. d.

- 3. `cout << "Hello!" << endl << "Goodbye!";` 或 `cout << "Hello!\nGoodbye!";`

  （其他类似的答案也是可能的）

- 4. `cout.fill('x');`

  `cout.width(16);`

  `cout << left << "Programming!";`

- 5. `cout << 124 << " " << 12.376 << " z" << 1000000 << " strings!";`

- 6. maroon blue

### 5.3 延伸阅读

- http://java-samples.com/showtutorial.php?tutorialid=245
- http://www.cplusplus.com/doc/tutorial/basic_io
- http://www.cplusplus.com/reference/ostream/ostream/
- http://www.cplusplus.com/doc/tutorial/functions/

## 第6章

### 输入

当程序员希望用户输入数据（例如某件商品的价格）时，他或 she……他或她会在程序中使用 **cin** 对象（读作“see-in”），并结合 `>>`，即**提取运算符**。我们来看下面的代码：

```cpp
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    return 0;
}
```

当你编译并运行这段代码时，输出会像这样：

Please enter a value for x:

作为用户，你可能想要检查所输入的值。为此，只需


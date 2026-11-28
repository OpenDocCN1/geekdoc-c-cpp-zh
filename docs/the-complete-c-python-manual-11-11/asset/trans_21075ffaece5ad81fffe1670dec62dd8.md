

### STEP 5

当你调用 C++ 数学库时，有趣的数学内容就来了。在这个头文件中，有几十个数学函数以及更多运算符。从计算余弦到带两个参数的反正切，再到 PI 的值，应有尽有。你可以这样调用这个头文件：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_0.png)

### STEP 8

计算数字的幂可以这样做：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    float number = 12;
    cout << number << " to the power of 2 is " <<
    pow(number, 2) << "\n";
    cout << number << " to the power of 3 is " <<
    pow(number, 3) << "\n";
    cout << number << " to the power of .08 is "
    << pow(number, 0.8) << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_1.png)

### STEP 6

首先获取一个数字的平方根：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    float number = 134;
    cout << "The square root of " << number << "\nis: " << sqrt(number) << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_2.png)

### STEP 9

这里我们创建了一个名为 number 的浮点数用于计算。当然，你可以在不使用变量的情况下计算幂和平方根。例如，pow(12, 2) 输出的值与代码中第一行 cout 相同。

![](img/140ffc487d82ceeb0aea36a604da7885_112_3.png)

### STEP 7

这里我们创建了一个名为 number 的新浮点数，并使用 sqrt(number) 函数显示变量 number（即 134）的平方根。构建并运行代码，你的答案将显示为 11.5758。

![](img/140ffc487d82ceeb0aea36a604da7885_112_4.png)

### STEP 10

PI 的值也存储在 cmath 头文件库中。可以使用 M_PI 函数调用它。在代码中输入 cout << M_PI;，你将得到 3.14159；或者你可以用它来计算：

```
#include <iostream>
#include <cmath>
using namespace std;
int main ()
{
    double area, radius = 1.5;
    area = M_PI * radius * radius;
    cout << area << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_112_5.png)

## C++ 输入/输出

![](img/140ffc487d82ceeb0aea36a604da7885_113_0.png)

当你编写代码询问用户输入，然后使用该输入生成用户可以看到的内容时，会有一种令人满意的感觉。即使只是询问某人的姓名并显示个性化的欢迎消息，这也是一个巨大的进步。

用户交互、字符常量、定义常量以及文件输入/输出都将在以下页面中介绍。所有这些都将帮助你更好地理解 C++ 程序的工作原理。

- 116 用户交互
- 118 字符常量
- 120 定义常量
- 122 文件输入/输出

## 用户交互

没有什么比创建一个能响应你的程序更令人满意的了。这种基本的用户交互是任何语言中最常教授的方面之一，有了它，你能做的远不止是按姓名问候用户。

### 你好，戴夫

在我们的代码中，你已经使用过 cout，即标准输出流。现在你将使用 cin，即标准输入流，来提示用户响应。

### STEP 1

任何你希望用户输入到系统内存中的内容都需要存储在系统内存的某个位置，以便可以检索和使用。因此，任何输入都必须首先声明为变量，以便用户可以使用。首先创建一个带有头文件的空白 C++ 文件。

![](img/140ffc487d82ceeb0aea36a604da7885_115_0.png)

### STEP 2

变量的数据类型也必须与你希望从用户那里获取的输入类型匹配。例如，要询问用户的年龄，你可以使用整数，如下所示。

```
#include <iostream>
using namespace std;
int main ()
{
 int age;
 cout << "What is your age: ";
 cin >> age;
 cout << "\nYou are " << age << " years old.\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_115_1.png)

### STEP 3

cin 命令的工作方式与输出（cout 命令）相反。通过第一行 cout，你将 "What is your age: " 输出到屏幕上，如箭头所示。cin 使用方向相反的箭头，表示输入。输入被放入整数 age 中，并在第二行 cout 命令中调用。构建并运行代码。

![](img/140ffc487d82ceeb0aea36a604da7885_115_2.png)

### STEP 4

如果你在提问，需要将输入存储为字符串；要询问用户的姓名，可以使用：

```
#include <iostream>
using namespace std;
int main ()
{
 string name;
 cout << "What is your name: ";
 cin >> name;
 cout << "\nHello, " << name << ". I hope you're well today!\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_115_3.png)

### STEP 5

原理与之前的代码相同，因为包含多个字符的姓名被存储在字符串中。只要变量 'name' 不更改，你就可以在代码中的任何位置调用它。

![](img/140ffc487d82ceeb0aea36a604da7885_116_0.png)

### STEP 6

你可以将用户的输入请求链接在一起，但请确保一开始就有一个有效的变量来存储输入。假设你希望用户输入两个整数。

```
#include <iostream>
using namespace std;

int main ()
{
    int num1, num2;

    cout << "Enter two whole numbers: ";
    cin >> num1 >> num2;

    cout << "You entered " << num1 << " and " <<
    num2 << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_1.png)

### STEP 7

同样，一旦用户输入的两个数字存储在变量中，就可以对输入的数据进行操作。例如，要求用户输入两个数字并对它们进行一些数学运算：

```
#include <iostream>
using namespace std;

int main ()
{
    float num1, num2;

    cout << "Enter two numbers: \n";
    cin >> num1 >> num2;

    cout << num1 << " + " << num2 << " is " <<
    num1 + num2 << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_2.png)

### STEP 8

虽然 cin 对大多数输入任务都很有效，但它确实有一个局限性。cin 始终将空格视为终止符，因此专为单个单词而非多个单词设计。然而：getline 将第一个参数作为输入流，第二个参数作为变量：

```
#include <iostream>
using namespace std;

int main ()
{
    string mystr;

    cout << "Enter a sentence: \n";
    getline(cin, mystr);
    cout << "Your sentence is: " << mystr.size() <<
    " characters long.\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_3.png)

### STEP 9

构建并执行代码，然后输入一个带有空格的句子。完成后，代码将读取字符数。如果你删除 getline 行并将其替换为 cin >> mystr 然后再试一次，结果只会显示到第一个空格之前的字符数。

![](img/140ffc487d82ceeb0aea36a604da7885_116_4.png)

### STEP 10

getline 通常是新 C++ 程序员容易忘记包含的命令。当你无法弄清楚为什么代码无法工作时，终止符空格会很烦人。简而言之，今后最好使用 getline(cin, variable)：

```
#include <iostream>
using namespace std;

int main ()
{
    string name;

    cout << "Enter your full name: \n";
    getline(cin, name);
    cout << "\nHello, " << name << "\n";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_116_5.png)

## 字符常量

在 C++ 中，常量是一个定义后在整个代码中保持不变的对象或变量。然而，字符常量由反斜杠定义，例如你在 cout 语句末尾用来表示换行的 \n。

### 转义序列

当在类似 cout 语句的内容中使用时，字符常量也称为转义序列代码。它们允许你插入引号、警报、换行符等更多内容。

### STEP 1

创建一个新的 C++ 文件并输入相关头文件：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_0.png)

### STEP 3

如果你想在已经使用引号的 cout 语句中插入引号：

```
#include <iostream>
using namespace std;
int main ()
{
    cout << "Hello, user. This is how to use
\"quotes\", \""";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_1.png)

### STEP 2

你已经体验过 \n 字符常量，它会在调用处放置一个新行。行：cout << "Hello\n" << "I'm a C++" << "Program\n" 输出三行文本，每行都在上一个 \n 之后开始。

![](img/140ffc487d82ceeb0aea36a604da7885_117_2.png)

### STEP 4

甚至有一个字符常量可以触发警报，使用时会发出提示音。在 Windows 10 中，使用 \a 时会发出通知声音。尝试此代码，并调大音量。

```
#include <iostream>
using namespace std;
int main ()
{
    cout << "ALARM! \a";
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_117_3.png)




1 for atoi ()

argv，即**参数向量**，是一个数组（第 21.4 节），包含所有命令行字符串。换句话说，因为每个命令行字符串本身就是一个 `char` 数组，所以 `argv` 是一个 `char` 数组的数组。`argc`，即**参数计数**，是 `argv` 中 `char` 数组的数量。

`main()` 需要向父进程返回一个 `int`。在 *nix 系统中，进程的返回值称为其退出状态。推测，父进程可以使用退出状态来决定下一步做什么。25 如果一切正常，返回值应为 0；如果出错，则应为非零错误代码。这可以通过几种不同的方式实现。

- 使用显式
  `return 0;`
  语句，如我们在大多数示例中所做的那样。

- 如果 `main()` 块中没有 return 语句，则在到达右花括号 `}` 时默认返回 0。示例 1.20 演示了这一点。

- 为实现最大可移植性，严格遵守 C++ 标准的程序应
  `#include <cstdlib>`
  然后使用
  `return EXIT_SUCCESS;`
  显式终止 `main()`，如第 1.11 节所示。

> **注意**
> 尽量不要将 `0` 的这种解释与 `bool` 值 `false` 混淆，后者也等于 `0`。

如果使用命令行参数运行此程序，输出中将看到类似以下内容：

25 我们在第 17.1 节讨论控制各种独立进程的程序。

```
clargs> ./clargs spam eggs "space wars" 123
argc = 5
argv[0] is ./clargs
argv[1] is spam
argv[2] is eggs
argv[3] is space wars
argv[4] is 123
246
```

第一个参数是可执行文件的名称。其他参数是从命令行中作为由空格或制表符分隔的字符串获取的。要将包含空格的字符串作为单个参数传递，必须将字符串用引号括起来。

最后一个参数看起来像数字 123。实际上，它是该数字的字符串表示形式。如果需要使用该数字进行计算，则有必要使用合适的函数将字符串 "123" 转换为数字 123。

## 使用 Qt 处理命令行参数

在示例 1.20 中，我们重写了示例 1.19，以使用 Qt 类型设置和访问命令行参数，并避免使用数组。这两个应用程序产生相同的输出。

### 示例 1.20 src/clargs/qt/clargs.cpp

```
#include <QTextStream>
#include <QCoreApplication>
#include <QStringList>

int main (int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    QTextStream cout(stdout);
    QStringList arglat = app.arguments();
    cout << "argc = " << argc << endl;
    for (int i=0; i<arglat.size(); ++i) {
        cout << QString("argv#%1 is %2").arg(i).arg(arglat[i]) << endl;
    }
    int num = arglat[argc - 1].toInt();
    cout << num * 2 << endl;
}
```

大多数使用 Qt 类型的应用程序应在 main() 中尽早定义 QCoreApplication 或 QApplication 类型的对象。26 第 8.3 节更详细地讨论了这样做的原因以及这两种类型之间的区别。QCoreApplication app 使用参数计数和参数向量进行初始化。app 会静默地将 argv 中的 char 数组转换为 `QString`，并将这些字符串存储在 `QStringList`（第 4.2.1 节）中。然后可以通过使用 app 调用 arguments() 函数来访问和处理命令行参数。使用这些高级数据结构可以消除使用 char 数组的需要，从而降低内存损坏的风险。27 请注意 QString 函数 toInt() 的使用。

26 仅使用 QString、QStringList 和 QTextStream 等类型的应用程序不需要 QCoreApplication。
27 首先阅读第 1.15 节，然后阅读第 21 章“内存访问”。Bjarne Stroustrup 也就此主题提供了一些有用的建议。

### 1.13.2 算术

每种编程语言都支持基本算术运算和表达式。对于 C++ 的每种原生数值类型，都提供以下四个基本算术运算符：

- 加法 (+)
- 减法 (-)
- 乘法 (*)
- 除法 (/)

这些运算符符号用于在你在数学课上学到的标准中缀语法中形成表达式。

C++ 提供了快捷运算符，将每个基本运算符与赋值运算符 (=) 结合，因此例如可以写成

```
x += y;
```

而不是

```
x = x + y;
```

C++ 还提供可与整型一起使用的一元自增 (++) 和自减 (--) 运算符。如果将这些运算符之一应用于其左侧的变量（前缀），则在对表达式的其余部分求值之前执行该操作。如果将其应用于其右侧的变量（后缀），则在对表达式的其余部分求值之后执行该操作。现代编译器在编译前缀运算符时通常比编译后缀运算符生成更短的机器代码块，因此当操作是在表达式求值之前还是之后执行无关紧要时，建议使用前缀运算符而非后缀运算符。示例 1.21 至示例 1.25 演示了 C++ 算术运算符的使用。

### 示例 1.21 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
#include <QTextStream>
int main() {
    QTextStream cout(stdout);
    double x(1.23), y(4.56), z(7.89);
    int i(2), j(5), k(7);
    x += y;
    z *= x;
    cout << "x = " << x << "\tz = " << z
         << "\n-x = z - " << -x - z << endl ;
}
```

整数除法作为一种特殊情况处理。将一个 int 除以另一个 int 的结果生成一个 int 商和一个 int 余数。运算符 / 用于获取商。运算符 %（称为**取模运算符**）用于获取余数。示例 1.22 演示了这些整数算术运算符的使用。

### 示例 1.22 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
cout << "k / i = " << k / i
     << "\tk % j = " << k % j << endl ;
cout << "i = " << i << "\tj = " << j << "\tk = " << k << endl;
cout << "\n++i = " << ++i << "\tk / i = " << k / i << endl;
cout << "i += k -= i = " << i += k -= i << "\tk = " << k << endl;
cout << "i *= j-- = " << i *= j-- << endl;
cout << "i -= i = " << i -= i << "\tk / j = " << k / j << "\tk = " << k << endl;
```

如果有效，混合表达式通常生成参数类型中最宽的类型的结果。28 在示例 1.23 中，可以看到 double 除以 int 的结果是 double。

### 示例 1.23 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
cout << "z / j = " << z / j << endl ;
```

转换在第 19 章“类型和表达式”中进一步讨论。
C++ 还提供一套完整的布尔运算符来比较数值表达式。
这些运算符中的每一个都返回 true 或 false 的 bool 值。

- 小于 (<)
- 小于或等于 (<=)
- 等于 (==)
- 不等于 (!=)
- 大于 (>)
- 大于或等于 (>=)

可以使用一元非 (!) 运算符对布尔表达式取反。可以使用两个或多个布尔表达式以及连词和析词运算符来形成表达式

- 与 (&&)
- 或 (||)

### 示例 1.24 src/arithmetic/arithmetic.cpp

```
[ . . . . ]
/* if () ... else approach */
if ( x * j < z )
cout << x * j << " = " << z << endl ;
else
cout << x * j << " > " << z << endl ;
```

除了二元布尔运算符外，示例 1.25 还使用条件表达式。

```
(boolExpr) ? expr1 : expr2
```

如果 boolExpr 为 true，则返回 expr1，否则返回 expr2。

### 示例 1.25 src/arithmetic/arithmetic.cpp

```
[ . . . ]

/* conditional operator approach */
cout << x * k
<< ((x * k < y * j) ? " < " : " >= ")
<< y * j << endl;

return 0;
}
```

示例 1.26 显示了该程序的输出。

### 示例 1.26 src/arithmetic/arithmetic.cpp

```
[ . . . ]
```

### 输出：

x = 5.79 z = 45.6831
x - z = -39.8931
k / i = 3 k % j = 2
i = 2 j = 5 k = 7
++k / i = 4
i = 2 j = 5 k = 8
i * j-- = 10
i = 2 j = 4 k = 8
z / j = 11.4208
23.16 <= 45.6831
46.32 >= 18.24

### 1.13.3 练习：C++ 简单类型

- 1. 编写一个简短程序，提示用户输入摄氏度值，然后计算等效的华氏温度。它应使用 QInputDialog




```
#import <Foundation/Foundation.h>

struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
};

int main (int argc, const char * argv[]) {
    struct budget vacationBudget;

    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;

    vacationBudget.budget -= 100;
    NSLog(@"Converting 100 US dollars into euros leaves $%.2f", vacationBudget.budget);
    vacationBudget.euroTransaction = 100 * vacationBudget.exchangeRate;
    vacationBudget.budget -= vacationBudget.euroTransaction;
    NSLog(@"Charging 100 euros leaves $%.2f", vacationBudget.budget);

    return 0;
}
```

- 3. 单击项目窗口工具栏上的运行按钮以构建并运行应用程序。

您在调试器控制台中的输出应如下所示：

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_139_0.png)

您可以在网站上的示例 5B 文件夹中找到完成的项目，该文件夹位于第 5 章文件夹中。

前面编号列表中的代码与您在前一节中编写的程序并没有太大区别，只有少数例外。

您定义了一个名为 budget 的结构体（您在 main 函数之外完成此操作，这使得该定义可供 main.m 文件中的任何函数使用，如您将看到的那样）。然后您声明一个 struct budget（这为其变量分配一些内存，名为 europe，就像声明任何其他变量一样）。

如您所见，Objective-C 将这种数据结构（或结构体）视为其内置类型。或者至少，几乎是相同的，因为类型是 struct budget，而不是简单的 budget。（我将向您展示如何省略 struct。）

理解*结构体类型名*与这种（结构体）类型的*变量*之间的区别很重要。您可以声明任意数量的此结构体类型的变量（例如，*europe* 和 *england*），就像声明 int、float、double 等一样。

声明该结构体类型的变量后，您可以直接操作其成员。为此，您使用点运算符（.），插入在结构体类型变量名（标识符）和成员名之间。例如：

```
vacationBudget.budget = 1000.00;
vacationBudget.budget -= 100;
```

## 使用自定义数据类型

当您定义一个结构体时，您正在创建一个新数据类型，但使用起来可能有点别扭。每次我使用它时都必须使用

```
struct budget someBudget;
```

因为我讨厌不得不输入比绝对必要的更多内容，我将向您展示一种在声明中避免使用 struct 的方法。这也使结构体看起来更像内置数据类型。您只需使用关键字 typedef（这是 Objective-C 中描述数据结构的语句的另一个示例）：

```
typedef type typeName;
```

在这里，type 是内置类型，或您使用结构体创建的类型（例如 struct budget），而 typeName 是您正在定义的新类型的名称。例如：

```
typedef struct budget budget;
```

然后您可以在以下内容中使用该类型名而不是 int：

```
theTypeAlsoKnownAsInt anInt;
```

要在我的程序中定义 budget typedef，我只需添加一行代码（**粗体所示）：

```
struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
};
typedef struct budget budget;
```

现在您可以像使用任何内置类型一样使用新类型——budget（无需 struct）。例如：

```
budget vacationBudget;
```

为了更加方便，您可以一次性定义结构体和 typedef。随后是该类型的变量声明：

```
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
budget vacationBudget;
```

这与您需要思考类和对象的方式，以及我让您在程序中执行的方式更加一致。

您需要了解我首先解释的两步过程，因为您可能在某些框架头文件中看到这种做法。它使您能够一次性定义结构体并声明该类型的变量，随后是 typedef。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_141_0.png)

```
struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
} vacationBudget;
typedef struct budget budget;
```

typedef 实际上并不创建不同的类型——它只是为您指定的内容创建一个新名称。就编译器而言，当它看到 budget 时，它只会将 budget 理解为 struct budget。

如您将看到的，当您声明 budget 类型的变量时，将不再需要使用 struct。与之前一样，使用 struct budget 时，当您将变量声明为 budget 类型时，您正在为其保留内存。

现在是时候更新您的代码以使用 typedef 了：

- 1. 删除您之前输入的内容，使 main.m 如下所示：

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]) {
    return 0;
}
```

- 2. 在第一行 #import <Foundation/Foundation.h> 之后添加以下代码（**粗体所示）：

```
#import <Foundation/Foundation.h>
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
```

这定义了包含我之前提到的三个变量的 struct budget：exchangeRate、budget 和 euroTransaction。它还执行了必要的 typedef。

- 3. 输入其余**粗体**所示的代码：

```
#import <Foundation/Foundation.h>
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;

int main (int argc, const char * argv[]) {
    budget vacationBudget;

    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;

    vacationBudget.budget -= 100;
    NSLog(@"Converting 100 US dollars into euros leaves
    $%.2f", vacationBudget.budget);
    vacationBudget.euroTransaction =
    vacationBudget.budget / vacationBudget.exchangeRate;
    vacationBudget.budget =
    vacationBudget.euroTransaction;
    NSLog(@"Charging 100 euros leaves %.2f",
    vacationBudget.budget);

    return 0;
}
```

- 4. 单击项目窗口工具栏上的运行按钮以构建并运行您的应用程序。

您在 Xcode 调试器控制台中的输出应如下所示：

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_143_0.png)

您可以在网站上的示例 5C 文件夹中找到完成的项目，该文件夹位于第 5 章文件夹中。

## 编写函数

在本节中，您将 main 中之前编写的显示事务结果的语句收集到执行相同操作的函数中。使用函数等模块的优点之一是，在检查这组语句可用后，您就不必再担心该函数了。

称为函数的一组语句有一个名称，您可以按该名称调用这组语句以执行其代码。使用函数的概念与第 4 章中的任何指令一样，对编程至关重要。事实上，这如此基本，以至于您永远无法躲避函数——毕竟，main 是一个函数，您迄今为止一直在其中完成所有工作。main 函数在您的程序中是必需的，因为当您运行应用程序时，main 是代码执行开始的地方。

再看一下 main 的示例：

```
int main (int argc, const char * argv[]) {
    NSLog(@"Hello, World!");
    return 0;
}
```

您看到一个返回类型（int）、一个名称（main）、括号内的一些参数，然后是花括号（{}）内的一些指令。这种结构是函数的基本结构。现在您将看到如何创建您自己的函数。我将在第 7 章中更详细地解释 main 函数。

目前，您将修改刚刚编写的程序以使用函数。您首先向 main 添加代码，这对您来说现在已是老生常谈，然后将您编写的代码移动到一个函数中。


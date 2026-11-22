

这里是你添加 switch 语句和循环所采取的步骤：

- 1. 为了让编译器知道什么是 Transaction，你添加了

  #import "Transaction.h"

- 2. 你删除了以下代码行，因为你不再需要它了。（你不再需要设置欧元数量。你在创建 Transaction 时进行设置。）

  double numberEuros = 100;

- 3. 你删除了旧的 NSNumber 事务和旧的 europe Transactions 数组：

  NSNumber *europeDollarTransaction = @100.00;
  NSNumber *europeDollarTransaction2 = @200.00;

  NSMutableArray *europeTransactions = [[NSMutableArray alloc] initWithCapacity:1];
  [europeTransactions addObject: europeDollarTransaction];
  [europeTransactions addObject: europeDollarTransaction2];

- 4. 你声明了 transactions 数组（注意你将初始条目数从 1 改为了 10），并使用三种不同类型的循环创建并添加了事务。你巧妙地使用计数器 (n) 来改变事务金额 (n*100)。

  NSMutableArray *transactions = [[NSMutableArray alloc] initWithCapacity:10];
  Transaction *aTransaction;
  for (int n = 1; n < 11; n++) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:cash];
      [transactions addObject:aTransaction];
  }

  int n = 1;
  while (n < 3) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:charge];
      [transactions addObject:aTransaction];
      n++;
  }

  do {
      aTransaction = [Transaction new];
      [aTransaction createTransaction:
[transactions addObject:aTransaction];
n++;
} while (n < 3);

更改名称可让你为第 10 章做好准备，在该章中，你将在单个数组中管理所有事务，而不考虑事务类型或目的地——这将显著降低程序的复杂性。你使用新事务创建了一个 transactions 数组。

- 5. 你将枚举器中的类型从 NSNumber 更改为 Transaction，以反映数组中现在的新对象类型。

- 6. 你替换了

[europeBudget spendDollars:aTransaction];

为新的 switch 结构：

switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
        [aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:
        [aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
}

- 7. 你删除了以下代码行，因为你不再需要它了（chargeForeignCurrency 现在在 switch 语句中）：

//[europeBudget chargeForeignCurrency:numberEuros];

## 构建新应用程序

为了让你欣赏自己所做的所有工作，是时候构建应用程序了。

单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

Converting 100.00 US dollars into foreign currency leaves $900.00
Charging 100.00 in foreign currency leaves $775.00
Charging 200.00 in foreign currency leaves $525.00
Charging 300.00 in foreign currency leaves $150.00
Converting 100.00 US dollars into foreign currency leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00

你可以在网站上的 Chapter 9 文件夹中的 Example 9 文件夹里找到完成的项目。

## 飞跃：跳转语句

为了完成你对 C 语言编程的探索，我将介绍 Objective-C 中可用的其余控制语句。你会在代码中使用其中几个，例如在 switch 语句中使用过的 break 和 return。其余的你会偶尔使用（goto 语句除外，你永远不应该使用它）。其余的控制语句如下：

- **break**: 使用 break，即使循环结束条件未满足，你也可以退出循环。它可以用于结束无限循环，或强制在自然结束之前终止循环。请记住，这就是在开始为特定 case 执行指令后终止指令执行的方式。
- **continue**: continue 语句会导致程序跳过当前迭代中循环的其余部分，并跳转到下一次迭代的开头。
- **return**: return 语句结束一个方法或函数。你在 main 以及你的方法中都使用过 return 语句。这里将其列出是为了提醒你，你可以在方法或函数的任何位置包含 return 语句，跳过函数中的任何后续指令（以及能够在循环中途退出），以将控制权返回给调用者。
- **goto**: goto 语句允许你对程序中的另一个点进行绝对跳转。它被几乎所有面向对象程序员，以及不少过程式程序员视为万恶之源。作为面向对象应用程序程序员，你永远不应该使用它。
- **exit**: exit 语句使用退出代码终止你的程序。其原型是 `void exit (int exitcode);`。

exit 被一些操作系统使用，并可能被调用程序使用。按照惯例，退出代码 0 表示程序正常结束，任何其他值都表示发生了一些错误或意外结果。

## 了解 switch 语句的问题

虽然我已经实现了为特定国家创建单个事务对象数组的目标，但如果我想实现一个能够处理所有国家所有事务类型的单个数组，我还有很长的路要走。

例如，如果我要向事务添加一个国家和 returnCountry: 方法，我就必须在每个现有 case 中添加一个额外的 switch 结构来使用正确的预算对象——一想到这个就头疼。而且，如你所见，随着我添加更多事务和国家，我的程序会变得复杂得多。虽然在本程序中（目前为止）只有一个地方需要使用这种逻辑，但在实际程序中，你可能到处都能找到它。

在以下代码示例中，我实现了一个处理不同国家的 switch 结构，嵌套在处理事务类型的 switch 结构中。你可以看到这多么容易失控：

for (Transaction *aTransaction in transactions) {
    switch ([aTransaction returnType]) {
        case cash:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        case charge:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        default:
            break;
    }
}

通过利用继承和多态，你可以获得比 switch 语句更优雅的解决方案。我在第 10 章中介绍了这两者。

## 第三部分

## 面向对象实践

## 第五波 作者：Rich Tennant

![](img/c8314d682c4965b9dbd970a67d5e0ed1_254_0.png)

> "他们正在进入内存管理部分。这应该足以让他们晕头转向，好让我们有时间换完轮胎。"

## 在本部分中 . . .

你已经掌握了所需的指令集和语言特性，现在准备开始构建一个真正的面向对象程序——其代码你不会感到羞愧地展示给你的开发者朋友看。

在本部分中，你将关注所谓的程序架构。可以将其类比为建筑师设计建筑以满足其使用者需求的方式。然而在此例中，你创建的东西不仅能够工作，还可以扩展以轻松添加新功能。

我还将向你展示每个程序都需要实现的基本应用程序功能——内存管理和对象初始化。Apple 为 Objective-C 添加了一项新的内存管理功能：自动引用计数。在本部分中，我会告诉你在应用程序中使用此功能所需了解的内容，以便你在应用程序内存上花费较少精力，而有更多时间让你的应用程序正常工作。


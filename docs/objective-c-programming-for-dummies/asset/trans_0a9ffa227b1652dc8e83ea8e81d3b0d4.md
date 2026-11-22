
如你所见，第一个圆括号后跟随三个部分，每个部分以分号结束：

- **计数器：** 计数器可以在此处声明，或者你可以使用已经声明并初始化的其他变量。在此示例中，它被声明并初始化：

  int n = 1;

- **条件：** 条件是返回 YES 或 NO 的某个表达式，并包含第 4 章中解释的逻辑或关系运算符之一（你知道的，比如 ==、<、>、| 等等）。只要条件保持为 YES，循环中的语句就会被执行。在此示例中，即 n 小于 2 时：

  n < 2

- **更新计数器的表达式：** 更新计数器可以是任何表达式——++n 甚至 n + a（其中 a 是代码块中可能被更新的变量）。在此示例中，计数器在每次循环中递增 1：

  n++

初始化和递增字段是可选的，但分号必须保留。例如，`for ( ; n<10 ; )` 指定无初始化和无递增，因为变量之前已初始化，并且你在条件为真时要执行的语句之一中对其递增。

你还可以使用逗号运算符 (,) 来指定相当复杂的初始化和计数器更新。例如：

```
for (int n = 0, y = 10; n <= y; ++n, y-=2) {
...
}
```

## while 循环

for 循环通常用于在进入循环之前已知迭代次数的情况，而 while 和 do while 循环则重复直到满足某个条件。

## for 还是 for in？

当你知道迭代次数时，会使用 for 循环。因为 `[europeTransactions count]` 决定了你需要遍历数组多少次，你本可以使用 for 循环，而不是使用第 7 章中描述的 for in 数组迭代器。

你知道它拥有的元素数量。（如我在第 7 章中提到的，这是你将使用的关键方法之一。）

```
for (int n = 1; n <=
    [europeTransactions
    count]; n++) {
    [europeBudget
    spendDollars:
    europeTransactions
    objectAtIndex:n];
}
```

你使用的迭代器是
for (NSNumber * aTransaction
    in europeTransactions) {
    [europeBudget spendDollars:
    aTransaction];
}

该迭代器只是比自己编写 for 循环更快、更方便。

要使用 while 循环向数组中添加事务，请编写以下代码：

```
int n = 1;
while (n < 3) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
}
```

while 循环与 for 循环类似。如你所见，将 for 循环转换为 while 循环只需执行以下操作：

- 1. 初始化计数器：
  int n = 1;

- 2. 在代码块中递增计数器：
  n++;

while 循环的正式形式是

```
while ( condition ) { Statement(s) to execute while the
condition is true }
```

顺序如下：

- 1. 对 condition 求值。如果为 true，则继续执行块内的代码；否则，循环结束并执行块后的下一条语句。

- 2. 执行“在条件为真时要执行的语句”块——它可以是单条语句，也可以是用花括号 { } 包围的块。

- 3. 循环返回到步骤 1。

请注意，“在条件为真时要执行的语句”可能永远不会被执行。

显然，为了结束循环，条件的值必须发生变化。在此示例中，你正在循环中更改条件的值，因此从实际目的来看，这就像一个 for 循环。不过，一般来说，你更可能在 while 循环中测试一个外部条件。例如，当用户移动他的或她的 iPhone 时，你可能会反复更新迷宫中球的位置；当你不确切知道循环需要重复多少次时，会使用 while 循环。

## do while 循环

do while 循环的工作方式与 while 循环相同，只有一个例外。条件是在执行“在条件为真时要执行的语句”之后而不是之前求值的，这意味着即使条件从未满足，你也至少会执行一次“在条件为真时要执行的语句”：

```
do {
    aTransaction = [Transaction new];
    [aTransaction createTransaction: n*100 ofType:
        charge];
    [transactions addObject:aTransaction];
    n++;
} while (n <= 3);
```

当决定循环结束的条件是循环内部操作的结果时，通常会使用 do while 循环。例如，你可以使用 do while 提示用户输入数据；然后用户可以输入一些数据，按 Enter 键，或执行其他操作来终止循环。

do while 循环的正式形式是

```
do { Statement(s) to execute while the condition is true }
   while ( condition );
```

顺序如下：

- 1. 执行“在条件为真时要执行的语句”。
- 2. 对 condition 求值。如果为 true，循环返回到步骤 1。

如果存在可能不想执行代码的情况，你就不想使用 do while 循环。在此示例中，如果数组可能为空，你就不想使用 do while 循环来遍历它。

请记住，必须在前面示例的 do while 循环后加上尾随分号，但其他循环不应以分号结尾，这增加了混淆。

尽管前面的代码是 do while 循环的一个相当糟糕的示例——你永远不会以这种方式使用它——但该示例确实说明了使用 do while 循环的机制。

## 向程序中添加循环

要将 switch 语句和循环添加到 main.m 文件的 main 中，请删除粗体、斜体、带下划线的代码，并添加粗体代码，如清单 9-3 所示。

## 清单 9-3：向 main 函数添加 switch 语句和循环

```
#import <Foundation/Foundation.h>
#import "Budget.h"
#import "Transaction.h"

int main (int argc, const char * argv[]) {
    //double numberEuros = 100;
    //double numberDollarsInPoundland = 100;
    double numberPounds = 100;

    //NSNumber *europeDollarTransaction = @100.00;
    //NSNumber *europeDollarTransaction2 = @200.00;
    NSNumber *englandDollarTransaction = @100.00;
    //NSMutableArray *europeDollarArray = [[NSMutableArray alloc]
    //[europeTransactions addObject:europeDollarTransaction];
    //[europeTransactions addObject:europeDollarTransaction2];

    NSMutableArray *transactions =
[[NSMutableArray alloc] initWithCapacity:10];
Transaction *aTransaction ;
for (int n = 1; n < 2; n++) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:cash];
    [transactions addObject:aTransaction];
}

int n=1;
while (n < 3) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
}

do {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
} while (n <= 3);

Budget *europeBudget = [Budget new];
[europeBudget createBudget:1000.00
    withExchangeRate:1.2500];

//for (NSNumber *aTransaction in europeTransactions) ...
//[europeBudget spendDollars:aTransaction];

for (Transaction * aTransaction in transactions) {
    switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
            [aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:
            [[aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
    }
}
// [europeBudget chargeForeignCurrency:numberEuros];

Budget *englandBudget = [Budget new];
[englandBudget createBudget:2000.00
    withExchangeRate:1.5000];
[englandBudget spendDollars:englandDollarTransaction];
[englandBudget chargeForeignCurrency:numberPounds];

return 0;
}
```



了解并记住你所使用的编译器的代码。程序有一个要完成的任务，例如编译你的程序或检查论文中单词的拼写。你需要知道程序的任务是什么，以便你能使用该程序，但你不需要（或者至少不应该）需要知道程序是如何完成其任务的。函数就像一个小程序，应该以类似的方式使用。在程序中使用函数的程序员需要知道函数的作用（例如计算平方根或将华氏温度转换为摄氏温度），但不需要知道函数如何完成其任务。这通常被称为将函数视为黑箱。

将某物称为黑箱是一种修辞手法，旨在传达这样一个形象：一种你知道如何使用但其操作方法是个谜的物理设备，因为它被封装在黑箱中，你无法看到箱内（也无法撬开它）。如果函数设计良好，程序员可以像使用黑箱一样使用该函数。程序员只需要知道，如果将适当的参数放入黑箱，那么就会从黑箱中得到适当的返回值。将函数设计为可以作为黑箱使用有时被称为信息隐藏，以强调程序员的行为就像函数体被隐藏起来一样。

显示4.7包含名为new_balance的函数的函数声明和两个不同的定义。如函数声明注释所解释的，函数new_balance在添加单利时计算银行账户中的新余额。例如，如果一个账户初始有100美元，并且向账户记入4.5%的利息，那么新余额是104.50美元。因此，以下代码将把vacation_fund的值从100.00更改为104.50：

```
vacation_fund = 100.00;
vacation_fund = new_balance(vacation_fund, 4.5);
```

程序员使用显示4.7中所示的new_balance的哪种实现并不重要。两个定义生成的函数返回完全相同的值。我们不妨在函数定义体上放一个黑箱，这样程序员就不知道正在使用哪种实现。为了使用函数new_balance，程序员只需阅读函数声明及其附带的注释。

将函数编写和使用得像黑箱一样也称为过程抽象。在C++编程中，称其为功能抽象可能更合适。然而，procedure是一个比function更通用的术语。计算机科学家将procedure一词用于所有“类函数”的指令集，因此他们使用过程抽象这一术语。抽象一词旨在传达这样的概念：当你将函数作为黑箱使用时，你抽象掉了函数体中包含的代码细节。你可以将这项技术称为黑箱原则或原则

## 显示4.7 黑箱等效的定义

### 函数声明

```
double new_balance(double balance_par, double rate_par);
//Returns the balance in a bank account after
//posting simple interest. The formal parameter balance_par is
//the old balance. The formal parameter rate_par is the interest rate.
//For example, if rate_par is 5.0, then the interest rate is 5 percent
//and so new_balance(100, 5.0) returns 105.00.
```

### 定义1

```
double new_balance(double balance_par, double rate_par)
{
    double interest_fraction, interest;
    interest_fraction = rate_par/100;
    interest = interest_fraction * balance_par;
    return (balance_par + interest);
}
```

### 定义2

```
double new_balance(double balance_par, double rate_par)
{
    double interest_fraction, updated_balance;
    interest_fraction = rate_par/100;
    updated_balance = balance_par * (1 + interest_fraction);
    return updated_balance;
}
```

的过程抽象或信息隐藏。这三个术语意思相同。无论你称这个原则为什么，重要的是你在设计和编写函数定义时应该使用它。

> **过程抽象**
> 
> 当应用于函数定义时，过程抽象原则意味着你的函数应该编写得可以像黑箱一样使用。这意味着使用该函数的程序员不需要查看函数定义体来了解函数的工作原理。函数声明及其附带的注释应该是程序员使用该函数所需了解的全部内容。为了确保你的函数定义具有这一重要属性，你应该严格遵守以下规则：

## 如何编写黑箱函数定义（返回值）

- 函数声明注释应告诉程序员函数参数所需的所有条件，并应描述使用这些参数调用函数时返回的值。
- 函数体中使用的所有变量都应在函数体中声明。（形式参数不需要声明，因为它们在函数声明中列出。）

## 编程提示 选择形式参数名

过程抽象原则指出，函数应该是与程序其余部分分别设计的自包含模块。在大型编程项目中，可能会分配不同的程序员来编写每个函数。程序员应该为形式参数选择他或她能找到的最有意义的名称。将替换形式参数的参数很可能是程序主体中的变量。这些变量也应该被赋予有意义的名称，通常由编写函数定义的程序员以外的人选择。这使得某些或所有参数可能与某些形式参数具有相同的名称。这完全可以接受。无论为将用作参数的变量选择什么名称，这些名称都不会与用于形式参数的名称产生任何混淆。毕竟，函数只会使用参数的值。当你使用变量作为函数参数时，函数只获取变量的值而忽略变量名。

既然你知道在选择形式参数名称时拥有完全的自由，我们将不再在每个形式参数名称的末尾加上"par"。例如，在显示4.8中，我们重写了来自显示4.3的函数total_cost的定义，使形式参数命名为number和price，而不是number_par和price_par。如果你用显示4.8中的版本替换显示4.3中出现的函数total_cost的声明和定义，那么程序将以完全相同的方式运行，即使会有名为number和price的形式参数，并且程序主体中也会有名为number和price的变量。

## 显示4.8 更简单的形式参数名

### 函数声明

```
1 double total_cost(int number, double price);
2 //Computes the total cost, including 5 percent sales tax,
3 //on number items at a cost of price each.
```

### 函数定义

```
1 double total_cost(int number, double price)
2 {
3   const double TAX_RATE = 0.05; //5 percent sales tax
4   double subtotal;
5   subtotal = price * number;
6   return (subtotal + subtotal * TAX_RATE);
7 }
```

### 编程提示 嵌套循环

当你在代码中看到嵌套循环时，你应该考虑是否应用过程抽象原则。考虑显示3.15中明确嵌套的循环，它计算了所有保护主义者统计的绿颈秃鹫蛋的总数。我们可以通过将循环移动到过程调用中来使代码更易读，如显示4.9所示。

我们统计绿颈秃鹫蛋总数的两个程序版本是等价的。两个程序都与用户产生相同的对话。然而，大多数人发现显示4.9中的版本更易于理解，因为循环体是一个函数调用。在考虑外层循环时，你应该将计算一个保护主义者报告的小计视为单个操作，而不是将其视为一个循环。

### 将循环体设为函数调用

无论何时，当你有一个循环嵌套在另一个循环中，或者循环体中包含任何其他复杂计算时，就将循环体设为函数调用。这样你可以将循环体的设计与程序其余部分的设计分开。这将你的编程任务分为两个更小的子任务。


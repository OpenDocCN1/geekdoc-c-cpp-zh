

## 不要使用类型测试

有些程序员使用特定的类型测试，以便实现随每个类而变化的行为：

```
if isinstance(q, ChoiceQuestion) : # Don't do this.
    # Do the task the ChoiceQuestion way:
elif isinstance(q, Question) :
    # Do the task the Question way:
```

这是一种糟糕的策略。如果添加了诸如 NumericQuestion 之类的新类，那么你需要修改程序中所有进行类型测试的部分，添加另一种情况：

```
elif isinstance(q, NumericQuestion) :
    # Do the task the NumericQuestion way.
```

相比之下，考虑将 NumericQuestion 类添加到我们的测验程序中。该程序无需任何更改，因为它使用多态，而不是类型测试。

每当你发现自己试图在类层次结构中使用类型测试时，请重新考虑，改用多态。在超类中声明一个方法 doTheTask，在子类中重写它，并调用

```
q.doTheTask()
```

## 开发继承层次结构

当你处理一组类时，其中一些类更通用，另一些更具体，你希望将它们组织成继承层次结构。这使你能够以统一的方式处理不同类的对象。

## 问题描述

- 模拟一家为客户提供以下账户类型的银行：
- 一个会产生利息的储蓄账户。利息按月复利，并基于每月最低余额计算。
- 一个不产生利息的支票账户，每月提供三次免费取款，并对每次额外取款收取 1 美元的交易费。

该程序将管理这两种类型的一组账户，并且应该以这样的方式构建，以便可以添加其他账户类型而不影响主处理循环。提供一个菜单

```
Deposit | Withdraw | Month end | Quit
```

对于存款和取款，查询账号和金额。在每次交易后打印账户余额。

在“月末”命令中，根据银行账户的类型累积利息或清除交易计数器。然后打印所有账户的余额。

## 步骤 1 列出层次结构中的类。

在我们的例子中，问题描述产生两个类：SavingsAccount 和 CheckingAccount。当然，你可以分别实现它们。但这不是个好主意，因为这些类将不得不重复常见功能，例如更新账户余额。我们需要另一个类来负责该常见功能。问题描述没有明确提到这样的类。因此，我们需要发现它。当然，在这种情况下，解决方案很简单。储蓄账户和支票账户是银行账户的特殊情况。因此，我们将引入一个公共超类 BankAccount。

## 步骤 2 将类组织成继承层次结构。

绘制一个显示超类和子类的继承图。以下是我们示例中的一个：

![](img/750b92790cdabe8df976962ba8bc905d_554_0.png)

## 步骤 3 确定常见职责。

在步骤 2 中，你将识别出层次结构底部的一个类。该类需要具有足够的职责来执行手头的任务。要找出这些任务是什么，请为对象处理编写伪代码。

- 对于每个用户命令
- 如果是存款或取款
  - 从指定账户存入或取出金额。
  - 打印余额。
- 如果是月末处理
  - 对于每个账户
    - 调用月末处理。
    - 打印余额。

从伪代码中，我们得出每个银行账户都必须执行的以下常见职责列表：

- 存入资金。
- 取出资金。
- 获取余额。
- 执行月末处理。

## 步骤 4 决定在子类中重写哪些方法。

对于每个子类和每个常见职责，决定该行为是可以继承还是需要重写。确保声明层次结构基类中继承或重写的任何方法。

```
## A bank account has a balance and a mechanism for applying interest or fees at
# the end of the month.
#
class BankAccount :
    ## Constructs a bank account with zero balance.
    #
    def __init__(self) :
        ...
    ## Makes a deposit into this account.
    # @param amount the amount of the deposit
    #
    def deposit(self, amount) :
```

```
## Makes a withdrawal from this account, or charges a penalty if
# sufficient funds are not available.
# @param amount the amount of the withdrawal
def withdraw(self, amount) :
    ...

## Carries out the end of month processing that is appropriate
# for this account.
def monthEnd(self) :
    ...

## Gets the current balance of this bank account.
# @return the current balance
def getBalance(self) :
    ...
```

SavingsAccount 和 CheckingAccount 类都重写了 monthEnd 方法。SavingsAccount 类还必须重写 withdraw 方法以跟踪最低余额。CheckingAccount 类必须在 withdraw 方法中更新交易计数。

## 步骤 5 定义每个子类的公共接口。

通常，子类具有超类之外的职责。列出这些职责，以及需要重写的方法。你还需要指定子类对象的构造方式。

在本示例中，我们需要一种为储蓄账户设置利率的方法。此外，我们需要指定构造函数和重写的方法。

```
## A savings account earns interest on the minimum balance.
class SavingsAccount(BankAccount) :
    ## Constructs a savings account with a zero balance.
    def __init__(self) :
        ...
```

```
## Sets the interest rate for this account.
# @param rate the monthly interest rate in percent
def setInterestRate(rate) :
    ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...

def monthEnd(self) :
    ...
```

```
## A checking account has a limited number of free deposits and withdrawals.
class CheckingAccount(BankAccount) :
    ## Constructs a checking account with a zero balance.
    def __init__(self) :
        ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...
def monthEnd(self) :
    ...
```

## 步骤 6 识别实例变量。

列出每个类的实例变量。如果你发现一个对所有类都通用的实例变量，请务必在层次结构基类中定义它。

所有账户都有余额。我们在 BankAccount 超类中定义实例变量 _balance，将该值存储为浮点数。

SavingsAccount 类需要存储利率。它还需要存储每月最低余额，该余额必须由所有取款更新。这些值将作为浮点数存储在实例变量 _interestRate 和 _minBalance 中。

CheckingAccount 类需要计算取款次数，以便在达到免费取款限额后应用费用。我们在 CheckingAccount 子类中定义实例变量 _withdrawals 来存储该值。

## 步骤 7 实现构造函数和方法。

BankAccount 类的方法更新或返回余额。

```python
class BankAccount :
    def __init__(self) :
        self._balance = 0.0
    def deposit(self, amount) :
        self._balance = self._balance + amount
    def withdraw(self, amount) :
        self._balance = self._balance - amount
    def getBalance(self) :
        return self._balance
```

在 BankAccount 超类级别，我们无法对月末处理说些什么，因为它取决于账户类型。因此，每个子类都必须实现该方法，以执行适合该类型账户的处理。我们选择让该方法什么也不做：

```
def monthEnd(self) :
    return
```

让该方法引发 NotImplementedError 异常也是合适的。这将表明该方法是抽象的（参见专题 10.4），并且应该在子类中重写：

```
def monthEnd(self) :
    raise NotImplementedError
```

在 SavingsAccount 类的 withdraw 方法中，会更新最低余额。注意对超类方法的调用：

```
def withdraw(self, amount) :
    super().withdraw(amount)
    balance = self.getBalance()
    if balance < self._minBalance :
        self._minBalance = balance
```


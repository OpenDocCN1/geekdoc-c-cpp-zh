

## 语法 9.1 构造函数

![](img/750b92790cdabe8df976962ba8bc905d_478_0.png)

> 默认参数可以与构造函数一起使用，以提供创建对象的不同方式。

Python 允许你为每个类定义只有一个构造函数。但你可以定义一个带有默认参数值的构造函数（参见专题 9.1）来模拟多个定义。例如，考虑一个 BankAccount 类，它需要两种构造函数形式：一种接受带有初始余额的参数，另一种使用默认初始余额 0。可以通过为 initialBalance 参数变量包含一个默认参数来实现这一点，

```
class BankAccount :
    def __init__(self, initialBalance = 0) :
        self.balance = initialBalance
```

类的用户可以在创建对象时选择使用哪种形式。如果在创建 BankAccount 对象时未向构造函数传递任何值，

```
joesAccount = BankAccount()
```

将使用默认值。如果向构造函数传递一个值，

```
joesAccount = BankAccount(499.95)
```

将使用该值而不是默认值。

![](img/750b92790cdabe8df976962ba8bc905d_478_1.png)

- 19. 第 9.2 节中的 Counter 类没有构造函数。提供一个。

- 20. 考虑类

  ```
  class Person :
      def __init__(self, firstName, lastName) :
          self.__name = lastName + ", " + firstName
          ...
  ```

  如果按如下方式构造对象
  ```
  harry = Person("Harry", "Morgan")
  ```
  其实例变量 __name 的值是多少？

- 21. 为 Person 构造函数提供一个实现，以便在调用
  p = Person()
  后，p 的 __name 实例变量为 "unknown"。

- 22. 如果为 CashRegister 类不提供构造函数，会发生什么？

- 23. 考虑一个 `Item` 类，其对象包含两个实例变量：一个字符串 `_description` 和一个浮点数值 `_price`。为构造函数提供一个实现：
  ```python
  def __init__(self):
  ```

- 24. 为 `Item` 类定义一个构造函数，允许在创建新 `Item` 对象时使用以下任何一种形式。
  ```python
  Item("Corn Flakes")
  Item("Corn Flakes", 3.95)
  Item()
  ```

**练习** 现在你可以尝试本章末尾的这些练习：R9.9、P9.4、P9.5。

## 尝试调用构造函数

![](img/750b92790cdabe8df976962ba8bc905d_479_0.png)

创建对象时会自动调用构造函数：
`register1 = CashRegister()`
对象构造完成后，不应再次直接在该对象上调用构造函数：
`register1.__init__()  # Bad style`
诚然，构造函数可以将新的 `CashRegister` 对象设置为清除状态，但你不应在现有对象上调用构造函数。相反，应使用新对象替换该对象：
`register1 = CashRegister()  # OK`
一般来说，你永远不应调用以双下划线开头的 Python 方法。所有这些方法都是为特定内部目的而设计的（在此情况下，用于初始化新创建的对象）。

## 默认参数和命名参数

![](img/750b92790cdabe8df976962ba8bc905d_479_1.png)

在前一节中，你了解到默认参数使得可以以多种方式初始化对象。此功能不仅限于构造函数。在 Python 中，你可以为任何函数或方法的参数变量指定默认值。例如，
`def readIntBetween(prompt, low = 0, high = 100) :`
当你按 `readIntBetween("Temperature:")` 调用此函数时，默认参数会自动提供，就好像你调用了 `readIntBetween("Temperature:", 0, 100)` 一样。你可以覆盖一些或所有默认值。例如，`readIntBetween("Percent:", 10)` 与 `readIntBetween("Percent:", 10, 100)` 相同。
函数或方法调用中的参数会按指定顺序传递给函数或方法的参数变量。但你可以按任何顺序传递参数，前提是使用 *命名参数*，如下所示：
`temp = readIntBetween(low=50, high=90, prompt="Temperature:")`
你已经见过一个命名参数的示例：print 函数的 `end` 参数。
使用命名参数时，不必为每个参数命名。只有按无序指定的参数变量的参数才需要命名。例如，
`temp = readIntBetween("Price:", high=1000)`
这里，`prompt` 参数变量设置为 "Price:"，`low` 设置为其默认值，`high` 设置为 1000。

## 9.6 实现方法

在实现类时，需要为所有方法提供方法体。实现方法与实现函数非常相似，只有一个本质区别：在方法体中访问对象的实例变量。

例如，以下是 `CashRegister` 类的 `addItem` 方法的实现。（本节末尾可以找到其余方法。）

```
def addItem(self, price):
    self.__itemCount = self.__itemCount + 1
    self.__totalPrice = self.__totalPrice + price
```

与构造函数一样，每个方法都必须包含特殊的 `self` 参数变量，并且必须将其列在第一位。调用方法时，

> 对方法应用的对象会自动传递给方法的 self 参数变量。

`register1.addItem(2.95)` 对调用方法的对象（`register1`）的引用会自动传递给 `self` 参数变量（参见图 4）。其余参数变量必须作为方法调用的参数提供。在前面的示例中，`price` 参数变量设置为 2.95。

![](img/750b92790cdabe8df976962ba8bc905d_480_0.png)

**图 4** self 引用的赋值

添加项目时，会影响调用该方法的收银机对象的实例变量。

![](img/750b92790cdabe8df976962ba8bc905d_481_0.png)

在方法中，通过 self 参数变量访问实例变量。

要在方法中访问实例变量（如 `_itemCount` 或 `_totalPrice`），必须通过 self 引用访问变量名。这表示你想访问调用该方法的对象的实例变量，而不是其他 CashRegister 对象的实例变量。

addItem 方法的第一条语句是

```
self._itemCount = self._itemCount + 1
```

哪个 `_itemCount` 被递增？在此调用中，是 register1 对象的 `_itemCount`。（参见图 4。）

当一个方法需要在同一对象上调用另一个方法时，你在 self 参数上调用该方法。假设我们想要提供一个 CashRegister 方法，用于添加多个相同项目的实例。实现此方法的简单方法是反复调用 addItem 方法：

```
def addItems(self, quantity, price) :
    for i in range(quantity) :
        self.addItem(price)
```

## 语法 9.2 方法定义

语法
```
class ClassName :
    def methodName(self, parameterName1, parameterName2, ...) :
        method body
        ...
```

每个方法都必须包含特殊的 self 参数变量。调用方法时，它会自动赋值。

```
class CashRegister :
    ...
    def addItem(self, price) :
        self._itemCount = self._itemCount + 1
        self._totalPrice = self._totalPrice + price
        ...
```

实例变量使用 self 参数引用。
局部变量

这里，addItem 方法是在由 self 引用的对象上调用的。即调用 addItems 方法的对象。例如，在调用 register1.addItems(6, 0.95) 时，addItem 方法在 register1 对象上被调用六次。

你现在已经掌握了实现 CashRegister 类所需的所有概念。该类的完整代码如下。在下一节中，你将看到如何测试该类。

## ch09/cashregister.py

```
1 ##
2 ## This module defines the CashRegister class.
3 ##
4 ##
5 # A simulated cash register that tracks the item count and the total amount due.
6 ##
7 class CashRegister :
8 ## Constructs a cash register with cleared item count and total.
9 ##
10 def __init__(self) :
11 self.__itemCount = 0
12 self.__totalPrice = 0.0
13 ##
14 # Adds an item to this cash register.
15 ## @param price the price of this item
16 ##
17 def addItem(self, price) :
18 self.__itemCount = self.__itemCount + 1
19 self.__totalPrice = self.__totalPrice + price
20 ##
21 # Gets the price of all items in the current sale.
22 ## @return the total price
23 ##
24 def getTotal(self) :
25 return self.__totalPrice
26 ##
27 # Gets the number of items in the current sale.
28 ## @return the item count
29 ##
30 def getCount(self) :
31 return self.__itemCount
32 ##
33 # Clears the item count and the total.
34 ##
35 def clear(self) :
36 self.__itemCount = 0
37 self.__totalPrice = 0.0
```

- 25. 执行这些语句后，register1._itemCount、register1._totalPrice、register2._itemCount 和 register2._totalPrice 的值是多少？register1 = CashRegister() register1.addItem(0.90) register1.addItem(0.95) register2 = CashRegister() register2.addItem(1.90)


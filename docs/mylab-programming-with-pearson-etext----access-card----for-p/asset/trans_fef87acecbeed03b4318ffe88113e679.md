
## 显示 10.9 SavingsAccount 派生类（第 2 部分，共 2 部分）

```
39             set(new_dollars, new_cents, get_rate());
40         }
41
42         void SavingsAccount::withdraw(int dollars, int cents)
43         {
44             double balance = get_balance();
45             balance -= dollars;
46             balance -= (static_cast<double>(cents) / 100);
47             int new_dollars = static_cast<int>(balance);
48             int new_cents = static_cast<int>((balance - new_dollars) * 100);
49             set(new_dollars, new_cents, get_rate());
```

withdraw 函数从余额中减去金额，并通过 set 函数更改成员变量

### 屏幕输出

```
Account balance $100.50
Interest rate 5.50%
Depositing $10.25.
Account balance $110.75
Interest rate 5.50%
Withdrawing $11.80.
Account balance $98.95
Interest rate 5.50%
```

```
//Create a new CD with $1000, 6% interest, 180 days to maturity
CDAccount newCD(1000, 0, 6.0, 180);

newCD.deposit(100.50);
days_to_maturity = newCD.get_days_to_maturity();
//Returns 180
balance = newCD.get_balance();
//Returns 1100.50
```

在 SavingsAccount 中调用函数

在 CDAccount 中调用函数

在 BankAccount 中调用函数

这个简短的示例只是初步展示了使用继承可以实现的功能。更多细节在第 15 章中有所描述。虽然学习如何有效地使用继承设计类需要付出一些努力，但从长远来看，这种努力会有回报。你最终会编写更少的代码，并且这些代码比不使用继承的代码更易于理解和维护。

## 自测练习

- 29. 继承如何支持代码复用并使代码更易于维护？
- 30. 派生类能否直接通过名称访问父类的私有成员变量？
- 31. 假设类 SportsCar 是类 Automobile 的派生类。假设类 Automobile 有名为 accelerate 和 addGas 的公共成员函数。类 SportsCar 的对象是否会拥有名为 accelerate 和 addGas 的成员函数？

## 章节摘要

- 结构体可用于将不同类型的数据组合成单个（复合）数据值。
- 类可用于将数据和函数组合成单个（复合）对象。
- 类的成员变量或成员函数可以是公共的或私有的。如果是公共的，可以在类外部使用。如果是私有的，只能在类中另一个成员函数的定义中使用。
- 函数可以具有类或结构体类型的形式参数。函数可以返回类或结构体类型的值。
- 类的成员函数可以像普通函数一样进行重载。
- 构造函数是类的一个成员函数，在声明类的对象时会自动调用。构造函数必须与其所属的类同名。
- 数据类型由一组值以及定义在这些值上的一组基本操作组成。
- 如果使用该类型的程序员不需要知道该类型的值和操作的实现细节，则该数据类型称为抽象数据类型（缩写为 ADT）。
- 在 C++ 中实现抽象数据类型的一种方法是定义一个类，其中所有成员变量均为私有，操作实现为公共成员函数。
- 继承是指类之间的父子关系。子类或派生类从父类继承成员。

- 1. a. double
  b. double
  c. 非法——不能使用结构体标签代替结构体变量
  d. 非法——savings_account 未声明
  e. char
  f. TermAccount

- 2. A $9.99
  A $1.11

- 3. 许多编译器的错误信息很糟糕。令人惊讶的是，g++ 的错误信息相当有信息量。
  ```
  g++ -fsyntax-only c10test3.cc
  c10test3.cc:8: semicolon missing after declaration of
  'Stuff'
  c10test3.cc:8: extraneous 'int' ignored
  c10test3.cc:8: semicolon missing after declaration of
  'struct Stuff'
  ```

- 4. A x = {1,2};

- 5. a. 初始化数量不足，不是语法错误。初始化后，due_date.month == 12，due_date.day == 21，due_date.year == 0。未提供初始值的成员变量将初始化为适当类型的零。
  b. 初始化后正确：12 == due_date.month，21 == due_date.day，2022 == due_date.year。
  c. 错误：初始化数量过多。
  d. 可能是设计错误，即意图上的错误。代码作者为日期初始值只提供了两位数字。年份应使用四位数字，因为使用两位数字日期的程序在世纪之交可能会以从有趣到灾难性不等的方式失败。

- 6.
  ```
  struct EmployeeRecord
  {
      double wage_rate;
      int vacation;
      char status;
  };
  ```

- 7.
  ```
  void read_shoe_record(ShoeType& new_shoe)
  {
  cout << "Enter shoe style (one letter): ";
  cin >> new_shoe.style;
  cout << "Enter shoe price $";
  cin >> new_shoe.price;
  }
  ```

- 8.
  ```
  ShoeType discount(ShoeType old_record)
  {
  ShoeType temp;
  temp.style = old_record.style;
  temp.price = 0.90 * old_record.price;
  return temp;
  }
  ```

- 9.
  ```
  struct StockRecord
  {
  ShoeType shoe_info;
  Date arrival_date;
  };
  ```

- 10.
  ```
  StockRecord aRecord;
  aRecord.arrival_date.year = 2006;
  ```

- 11.
  ```
  void DayOfYear::input()
  {
  cout << "Enter month as a number: ";
  cin >> month;
  cout << "Enter the day of the month: ";
  cin >> day;
  }
  ```

- 12.
  ```
  void Temperature::set(double new_degrees, char new_scale)
  {
  degrees = new_degrees;
  scale = new_scale;
  }
  ```

- 13. 点运算符和作用域解析运算符都与成员名一起使用，以指定成员名所属的类或结构体。如果类 DayOfYear 如显示 10.3 中所定义，且 today 是类 DayOfYear 的一个对象，则可以使用点运算符访问成员 month：today.month。在给出成员函数定义时，使用作用域解析运算符告诉编译器，这个函数是作用域解析运算符前面给出的类名中声明的那个函数。

- 14.
  ```
  void DayOfYear::check_date()
  {
      if ((month < 1) || (month > 12)
      || (day < 1) || (day > 31))
      {
          cout << "Illegal date. Aborting program.\n";
          exit(1);
      }
      if ((month == 4) || (month == 6) || (month == 9)
      || (month == 11))
      && (day == 31))
      {
          cout << "Illegal date. Aborting program.\n";
          exit(1);
      }
      if ((month == 2) && (day > 29))
      {
          cout << "Illegal date. Aborting program.\n";
          exit(1);
      }
  }
  ```

- 15.
  ```
  hyundai.price = 4999.99; //ILLEGAL. price is private.
      jaguar.set_price(30000.97); //LEGAL
      double a_price, a_profit; //ILLEGAL
      a_price = jaguar.get_price(); //LEGAL
      a_profit = jaguar.get_profit(); //ILLEGAL. get_profit is private.
      a_profit = hyundai.get_profit(); //ILLEGAL. get_profit is private.
      if (hyundai == jaguar) //ILLEGAL. Cannot use == with classes.
      cout << "Want to swap cars?";
      hyundai = jaguar; //LEGAL
  ```

- 16. 更改后，它们都将合法，除了以下仍然非法的情况：
  ```
  if (hyundai == jaguar) //ILLEGAL. Cannot use == with classes.
      cout << "Want to swap cars?";
  ```

- 17. private 限制对同一类函数定义的访问。这将对私有变量的任何更改限制为类作者提供的函数。类作者随后控制对私有数据的这些更改，防止类数据被意外损坏。

- 18. a. 只有一个。如果类（或结构体）中没有 public: 成员，编译器会发出警告。
  b. 没有；我们通常期望在类中找到至少一个 private: 部分。
  c. 在类中，这样的部分默认是 private: 部分。
  d. 在结构体中，这样的部分默认是 public: 部分。

- 19. 一个可能的正确答案如下：
  ```
  double difference(BankAccount account1, BankAccount account2)
  {
      return (account1.get_balance() - account2.get_balance());
  }
  ```

  请注意，以下是不正确的，因为 balance 是私有成员。
  ```
  double difference(BankAccount account1, BankAccount account2)
  {
      return (account1.balance - account2.balance); //ILLEGAL
  }
  ```

- 20.
  ```
  void double_update(BankAccount& the_account)
  {
      the_account.update();
      the_account.update();
  }
  ```

  请注意，由于这不是成员函数，调用 update 时必须提供对象名和点运算符。

- 21.
  ```
  BankAccount new_account(BankAccount old_account)
  {
      BankAccount temp;
      temp.set(0, old_account.get_rate());
      return temp;
  }
  ```

- 22.
  ```
  YourClass an_object(42, 'A'); //LEGAL
  YourClass another_object; //LEGAL
  YourClass yet_another_object(); //PROBLEM
  an_object = YourClass(99, 'B'); //LEGAL
  an_object = YourClass(); //LEGAL
  an_object = YourClass; //ILLEGAL
  ```

  标记为 //PROBLEM 的语句严格来说并不非法，但它的含义可能不符合你的预期。如果你打算将其声明为名为 yet_another_object 的对象，那么这是错误的。它是一个正确的函数声明，声明了一个名为 yet_another_object、不接受参数且返回 YourClass 类型值的函数，但这并非预期的含义。从实际角度来看，你大概可以将其视为非法。声明名为

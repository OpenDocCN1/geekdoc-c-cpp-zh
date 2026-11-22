

C++ 允许你在同一语句中声明枚举数据类型并定义该类型的一个或多个变量。前面的代码可以合并为以下语句：

```cpp
enum Car { PORSCHE, FERRARI, JAGUAR } sportsCar;
```

以下语句声明 Car 数据类型并定义两个变量：myCar 和 yourCar。

```cpp
enum Car { PORSCHE, FERRARI, JAGUAR } myCar, yourCar;
```

## 在 C++ 11 中使用强类型枚举

前面我们提到，在同一作用域内不能有多个同名的枚举常量。在 C++ 11 中，你可以使用一种新的枚举类型，称为强类型枚举（也称为枚举类），来绕过这一限制。以下是强类型枚举声明的两个示例：

```cpp
enum class Presidents { MCKINLEY, ROOSEVELT, TAFT };
enum class VicePresidents { ROOSEVELT, FAIRBANKS, SHERMAN };
```

这些语句声明两个强类型枚举：Presidents 和 VicePresidents。请注意，它们看起来与普通枚举声明类似，只是单词 class 出现在 enum 之后。尽管两个枚举都包含相同的枚举常量（ROOSEVELT），但这些声明可以无错误地编译。

使用强类型枚举常量时，必须在枚举常量前加上枚举名称，后跟 :: 运算符。以下是两个示例：

```cpp
Presidents prez = Presidents::ROOSEVELT;
VicePresidents vp = VicePresidents::ROOSEVELT;
```

第一条语句定义一个名为 prez 的 Presidents 变量，并用 Presidents::ROOSEVELT 枚举常量对其进行初始化。第二条语句定义一个名为 vp 的 VicePresidents 变量，并用 VicePresidents::ROOSEVELT 枚举常量对其进行初始化。以下是一个 if 语句示例，用于将 prez 变量与枚举常量进行比较：

```cpp
if (prez == Presidents::ROOSEVELT)
    cout << "Roosevelt is president\n";
```

强类型枚举常量像普通枚举常量一样存储为整数。但是，如果你想获取强类型枚举常量的底层整数值，必须使用强制转换运算符。以下是一个示例：

```cpp
int x = static_cast<int>(Presidents::ROOSEVELT);
```

该语句将 Presidents::ROOSEVELT 枚举常量的底层整数值赋给变量 x。以下是另一个示例：

```cpp
cout << static_cast<int>(Presidents::TAFT) << endl
    << static_cast<int>(Presidents::MCKINLEY) << endl;
```

该语句显示 Presidents::TAFT 和 Presidents::MCKINLEY 枚举常量的整数值。

声明强类型枚举时，可以选择指定任何整数数据类型作为底层类型。只需在枚举名称后写上冒号 (:)，后跟所需的数据类型。例如，以下语句声明一个为其枚举常量使用 char 数据类型的枚举：

```cpp
enum class Day : char { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
```

以下语句显示另一个示例。该语句声明一个名为 Water 的枚举，它使用 unsigned 作为其枚举常量的数据类型。此外，还为枚举常量赋值。

```cpp
enum class Water : unsigned { FREEZING = 32, BOILING = 212 };
```

## 检查点

- 21. 查看以下声明。

  ```cpp
  enum Flower { ROSE, DAISY, PETUNIA };
  ```

  在内存中，枚举常量 ROSE 将存储什么值？DAISY 呢？PETUNIA 呢？

- 22. 以下代码将显示什么？

  ```cpp
  enum { HOBBIT, ELF = 7, DRAGON };
  cout << HOBBIT << " " << ELF << " " << DRAGON << endl;
  ```

- 23. 检查点问题 22 中声明的枚举数据类型有名称，还是匿名的？

- 24. 以下代码将显示什么？

  ```cpp
  enum Letters { Z, Y, X };
  if (Z > X)
      cout << "Z is greater than X. \n";
  else
      cout << "Z is not greater than X. \n";
  ```

- 25. 以下代码会导致错误，还是可以无错误地编译？如果会导致错误，请重写它以使其编译通过。

  ```cpp
  enum Color { RED, GREEN, BLUE };
  Color c;
  c = 0;
  ```

- 26. 以下代码会导致错误，还是可以无错误地编译？如果会导致错误，请重写它以使其编译通过。

  ```cpp
  enum Color { RED, GREEN, BLUE };
  Color c = RED;
  c++;
  ```

> 注意：有关本章主题的其他示例，请参阅本章配套网站 pearsonhighered.com/gaddis 上的 High Adventure Travel Part 2 案例研究。

## 复习问题与练习

### 简答题

- 1. 什么是原始数据类型？

- 2. 结构声明是否会创建结构变量？

- 3. 数组和结构都能存储多个值。数组和结构之间有什么区别？

- 4. 查看以下结构声明。

  ```cpp
  struct Point
  {
      int x;
      int y;
  };
  ```

  编写语句，使其

  - A) 定义一个名为 center 的 Point 结构变量
  - B) 将 12 赋给 center 的 x 成员
  - C) 将 7 赋给 center 的 y 成员
  - D) 显示 center 的 x 和 y 成员的内容

- 5. 查看以下结构声明。

  ```cpp
  struct FullName
  {
      string lastName;
      string middleName;
      string firstName;
  };
  ```

  编写语句，使其

  - A) 定义一个名为 info 的 FullName 结构变量
  - B) 将你的姓、中间名和名赋给 info 变量的成员
  - C) 显示 info 变量成员的内容

- 6. 查看以下代码。

  ```cpp
  struct PartData
  {
      string partName;
      int idNumber;
  };
  PartData inventory[100];
  ```

  编写一条语句，显示 inventory 数组第 49 个元素的 partName 成员的内容。

- 7. 查看以下代码。

  ```cpp
  struct Town
  {
      string townName;
      string countyName;
      double population;
      double elevation;
  };
  ```

  Town t = { "Canton", "Haywood", 9478 };

  - A) t.townName 中存储什么值？
  - B) t.countyName 中存储什么值？
  - C) t.population 中存储什么值？
  - D) t.elevation 中存储什么值？

- 8. 查看以下代码。

  ```cpp
  struct Rectangle
  {
      int length;
      int width;
  };

  Rectangle *r = nullptr;
  ```

  编写语句，使其

  - A) 动态分配一个 Rectangle 结构变量，并使用 r 指向它。
  - B) 将 10 赋给结构的 length 成员，将 14 赋给结构的 width 成员。

- 9. 联合体和结构之间有什么区别？

- 10. 查看以下代码。

  ```cpp
  union Values
  {
      int ivalue;
      double dvalue;
  };

  Values v;
  ```

  假设 int 使用四个字节，double 使用八个字节，变量 v 使用多少内存？

- 11. 以下代码将显示什么？

  ```cpp
  enum { POODLE, BOXER, TERRIER };
  cout << POODLE << " " << BOXER << " " << TERRIER << endl;
  ```

- 12. 查看以下声明。

  ```cpp
  enum Person { BILL, JOHN, CLAIRE, BOB };
  Person p;
  ```

  指出以下每条语句或表达式是有效还是无效。

  - A) p = BOB;
  - B) p++;
  - C) BILL > BOB
  - D) p = 0;
  - E) int x = BILL;
  - F) p = static_cast<Person>(3);
  - G) cout << CLAIRE << endl;

## 填空题

- 13. 在创建结构变量之前，结构必须被 _______。

- 14. _______ 是结构类型的名称。

- 15. 在结构声明内部声明的变量称为 _______。

- 16. 结构声明的右花括号后需要一个 _______。

- 17. 在结构变量的定义中，_______ 放在变量名之前，就像普通变量的数据类型放在其名称之前一样。

- 18. _______ 运算符允许你访问结构成员。

## 算法工作台

- 19. 结构 Car 声明如下：
  ```cpp
  struct Car
  {
     string carMake;
     string carModel;
     int yearModel;
     double cost;
  };
  ```
  编写一个定义语句，定义一个 Car 结构变量，并用以下数据初始化：
  制造商：Ford
  型号：Mustang
  年份：1968
  成本：$20,000

- 20. 定义一个包含 25 个 Car 结构变量的数组（结构在问题 19 中声明）。

- 21. 定义一个包含 35 个 Car 结构变量的数组。用以下数据初始化前三个元素：

  | 制造商 | 型号 | 年份 | 成本 |
  | :--- | :--- | :--- | :--- |
  | Ford | Taurus | 1997 | $ 21,000 |
  | Honda | Accord | 1992 | $ 11,000 |
  | Lamborghini | Countach | 1997 | $200,000 |

- 22. 编写一个循环，遍历问题 21 中定义的数组，显示每个元素的内容。

- 23. 声明一个名为 TempScale 的结构，包含以下成员：
  fahrenheit：一个 double
  centigrade：一个 double
  接下来，声明一个名为 Reading 的结构，包含以下成员：
  windspeed：一个 int
  humidity：一个 double
  temperature：一个 TempScale 结构变量
  接下来定义一个 Reading 结构变量。




- 12. 假设练习 10 的声明。编写 C++ 语句，完成以下操作：(2, 3, 6, 7, 8)
  - a. 将以下信息存储在 course 中：
    name: Programming I
    callNum: 13452
    credits: 3
    grade: ""
  - b. 在数组 classList 中，将每个 gpa 初始化为 0.0。
  - c. 将数组 classList 的第三十一个分量的信息复制到 student 中。
  - d. 通过在之前值的基础上加 0.75，更新数组 classList 中第十个学生的 gpa。

- 13. 考虑以下语句（nameType 如练习 10 中定义）：
  ```cpp
  struct employeeType
  {
      nameType name;
      int performanceRating;
      int pid;
      string dept;
      double salary;
  };
  employeeType employees[100];
  employeeType newEmployee;
  ```
  将以下语句标记为有效或无效。如果语句无效，请说明原因。(2, 3, 6, 7, 8)
  - a. newEmployee.name = "John Smith";
  - b. cout << newEmployee.name;
  - c. employees[35] = newEmployee;
  - d. if (employees[45].pid == 555334444)
      employees[45].performanceRating = 1;
  - e. employees.salary = 0;

- 14. 假设练习 10 和 13 的声明。编写 C++ 语句，完成以下操作：(2, 3, 6, 7, 8)
  - a. 将以下信息存储在 newEmployee 中：
    name: Mickey Doe
    pid: 1111111
    performanceRating: 2
    dept: ACCT
    salary: 34567.78
  - b. 在数组 employees 中，将每个 performanceRating 初始化为 0。
  - c. 将数组 employees 的第 20 个分量的信息复制到 newEmployee 中。
  - d. 通过在之前值的基础上加 5735.87，更新数组 employees 中第 50 个员工的 salary。

- 15. 假设你有以下结构体定义：
  ```cpp
  struct partsType
  {
      string partName;
      int partNum;
      double price;
      int quantitiesInStock;
  };
  ```
  声明一个名为 inventory、包含 100 个 partsType 类型分量的数组。(7)

- 16. 假设练习 15 的定义。(7)
  - a. 编写 C++ 代码，按以下方式初始化 inventory 的每个分量：partName 设为空字符串，partNum 设为 -1，price 设为 0.0，quantitiesInStock 设为 0。
  - b. 编写 C++ 代码，使用循环输出 inventory 中存储的数据。假设变量 length 表示 inventory 中元素的数量。

- 17. 假设练习 15 的定义和声明。编写一个 void 函数的定义，该函数可用于向 partsType 类型的变量输入数据。还要编写 C++ 代码，使用你的函数向 inventory 输入数据。(4, 7)

- 18. 假设你有以下定义：(8)
  ```cpp
  struct timeType
  {
      int hr;
      double min;
      int sec;
  };
  struct tourType
  {
      string cityName;
      int distance;
      timeType travelTime;
  };
  ```
  - a. 声明 tourType 类型的变量 destination。
  - b. 编写 C++ 语句，将以下数据存储在 destination 中：cityName—Chicago，distance—550 英里，travelTime—9 小时 30 分钟。
  - c. 编写一个函数的定义，用于输出 tourType 类型变量中存储的数据。
  - d. 编写一个值返回函数的定义，该函数将数据输入到 tourType 类型的变量中。
  - e. 编写一个 void 函数的定义，该函数带有 tourType 类型的引用参数，用于向 tourType 类型的变量输入数据。

## 编程练习

- 1. 假设练习 4 的定义，该定义定义了 `struct fruitType`。编写一个程序，声明一个 `fruitType` 类型的变量，提示用户输入关于水果的数据，并输出水果数据。

- 2. 编写一个程序，读取学生姓名及其考试成绩。程序应输出每个学生的姓名，后跟考试成绩和相应的等级。它还应查找并打印最高考试成绩以及获得最高考试成绩的学生姓名。学生数据应存储在 `studentType` 类型的结构体变量中，该结构体有四个分量：`studentFName` 和 `studentLName` 为 `string` 类型，`testScore` 为 `int` 类型（testScore 在 0 到 100 之间），`grade` 为 `char` 类型。假设班级有 20 名学生。使用包含 20 个分量的 `studentType` 类型数组。你的程序必须至少包含以下函数：
  - a. 一个用于将学生数据读入数组的函数。
  - b. 一个用于为每个学生分配相应等级的函数。
  - c. 一个用于查找最高考试成绩的函数。
  - d. 一个用于打印获得最高考试成绩的学生姓名的函数。你的程序必须以以下形式输出每个学生的姓名：姓氏，后跟逗号，后跟空格，后跟名字；姓名必须左对齐。此外，除了声明变量和打开输入输出文件外，函数 `main` 仅应为函数调用的集合。

- 3. 定义一个结构体 `menuItemType`，包含两个分量：`menuItem` 为 `string` 类型，`menuPrice` 为 `double` 类型。

- 4. 编写一个程序，帮助当地餐厅自动化其早餐账单系统。程序应完成以下操作：
  - a. 向客户展示餐厅提供的不同早餐项目。
  - b. 允许客户从菜单中选择多个项目。
  - c. 计算并打印账单。假设餐厅提供以下早餐项目（每个项目的价格显示在项目右侧）：

  | Item | Price |
  |---|---|
  | Plain Egg | $1.45 |
  | Bacon and Egg | $2.45 |
  | Muffin | $0.99 |
  | French Toast | $1.99 |
  | Fruit Basket | $2.49 |
  | Cereal | $0.69 |
  | Coffee | $0.50 |
  | Tea | $0.75 |

  使用结构体 menuItemType 的数组 menuList，如编程练习 3 中定义。你的程序必须至少包含以下函数：
  - 函数 getData：该函数将数据加载到数组 menuList 中。
  - 函数 showMenu：该函数显示餐厅提供的不同项目，并告诉用户如何选择项目。
  - 函数 printCheck：该函数计算并打印账单。（注意账单金额应包含 5% 的税。）示例输出如下：

  ```
  Welcome to Johnny's Restaurant
  Bacon and Egg   $2.45
  Muffin          $0.99
  Coffee          $0.50
  Tax             $0.20
  Amount Due      $4.14
  ```

  将输出格式化为两位小数。输出中每个项目的名称必须左对齐。你可以假设用户只选择某一类型的一个项目。

- 5. 重做练习 4，以便客户可以选择特定类型的多个项目。在这种情况下，示例输出如下：

  ```
  Welcome to Johnny's Restaurant
  1 Bacon and Egg   $2.45
  2 Muffin          $1.98
  1 Coffee          $0.50
  Tax               $0.25
  Amount Due        $5.18
  ```

- 6. 编写一个程序，其 main 函数仅为变量声明和函数调用的集合。该程序读取一段文本，并输出字母及其计数，如下面函数 printResult 中所述。（不允许有全局变量！所有信息必须在函数之间传入和传出。使用结构体存储信息。）你的程序必须至少包含以下函数：
  - 函数 openFile：打开输入和输出文件。你必须将流作为参数传递给该函数（当然是按引用传递）。如果文件不存在，程序应打印适当的消息并退出。程序必须提示用户输入输入和输出文件的名称。
  - 函数 count：统计函数 openFile 中打开的文本文件中大写字母 A-Z 和小写字母 a-z 的每次出现次数。此信息必须存入结构体数组。数组必须作为参数传递，文件标识符也必须作为参数传递。
  - 函数 printResult：打印大写字母和小写字母的数量，以及每个字母 A-Z 的大写字母百分比和每个字母 a-z 的小写字母百分比。百分比应如下所示：“25%”。此信息必须来自结构体数组，并且该数组必须作为参数传递。

- 7. 编写一个程序，声明一个结构体以存储橄榄球运动员的数据（球员姓名、球员位置、达阵次数、接球次数、传球码数、接球码数和跑球码数）。声明一个包含 10 个分量的数组，以存储 10 名橄榄球运动员的数据。你的程序必须包含一个用于输入数据的函数和一个用于输出数据的函数。添加函数以搜索数组以查找特定球员的索引，并更新球员的数据。（你可以假设输入数据存储在文件中。）在程序终止之前，给用户提供将数据保存到文件的选项。你的程序应为菜单驱动，为用户提供各种选择。


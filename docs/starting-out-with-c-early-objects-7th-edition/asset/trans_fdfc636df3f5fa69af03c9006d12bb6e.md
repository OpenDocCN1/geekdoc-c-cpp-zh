

```
// Perform calculations
double depth = getDepth / 12.0;
double width = getWidth / 12.0;
double height = getHeight / 12.0;
subtotalPrice = cratePrice * PRICE_PER_CUBIC_YD;
totalPrice = subtotalPrice + TAX_RATE * subtotalPrice;
// Display output
cout << "Number of cubic yards needed = " << setprecision(2) << fixed << endl;
cout << "Price per cubic yard = $" << setprecision(2) << fixed << endl;
cout << "Price per cubic yard = $" << setprecision(2) << fixed << endl;
cout << "Total price = $" << setprecision(2) << fixed << endl;
return 0;
}
```

```
Program Output with Example Input Shown in Bold
Number of crates deep: 12[Enter]
Number of crates wide: 10[Enter]
Number of cubic yards needed: 10
Price per cubic yard: $ 22.00
Total price: $ 220.00

Program Output with Different Example Input Shown in Bold
Number of crates deep: 10[Enter]
Number of crates wide: 10[Enter]
Number of cubic yards needed: 7.40741
Price per cubic yard: $ 22.00
Total price: $ 162.96
```

## General Crates, Inc. 案例研究

以下附加案例研究包含第3章介绍的材料的应用，可在学生光盘中找到。

此案例研究开发了一个程序，用于接受要建造的箱子的尺寸，并输出其体积、建造成本、销售成本和利润的信息。该案例研究说明了主要的程序开发步骤：初始问题陈述、使用层次图和伪代码进行程序设计、开发创建箱体体积程序源代码所需的算法，以及使用多个测试用例运行程序生成的输出。

## 3.15 综合运用：单词游戏

凭借你迄今所学的编程知识，可以开始构建简单的程序。下面是一个用于玩单词游戏的程序示例。它将要求玩家输入以下内容：

- 他们的姓名 (name)
- 一个城市的名称 (city)
- 一项有趣的活动 (activity)
- 一种动物类型 (animal)
- 一种可以购买的食物或产品 (product)
- 一位名人的姓名 (name)
- 10到50之间的一个数字 (age)
- 0到15之间的一个数字 (kids)

然后它将使用15个单词显示一个故事。

程序 3-38

```
1 // This program uses strings to play a word game.
2 #include <iostream>
3 #include <string>
4 using namespace std;
5
6 int main()
7 {
8     string name;
9     // Stored strings
10    string s1 = "There once was a person named ",
11            s2 = " who lived in ",
12            s3 = ". At the age of ",
13            s4 = ", At the age of ",
14            s5 = ", graduated from high school and went to work in a ",
15            s6 = " factory.\n",
16            s7 = ". At the age of ",
17            s8 = ", got married and had a ",
18            s9 = " children and a pet ",
19           s10 = " named ",
20           s11 = ". They always weekend the family and ",
21           s12 = " had fun.",
22           s13 = " together.";
23
24    // Values input by the user
25    string name, city, activity, animal, product, petname;
26    int age, kids;
27
28    cout << "Enter the following information and I'll tell "
29         << "you a story.\n";
30    cout << "Your name: ";
31    getline(cin, name);
32

cout << "The name of a city: ";
getline(cin, city);

cout << "A physical activity (e.g., jogging, playing handball): ";
getline(cin, activity);

cout << "An animal: ";
getline(cin, animal);

cout << "Food or product you can buy: ";
getline(cin, product);

cout << "An adjective room (e.g., blue one): ";
getline(cin, petname);

cout << "A number between 10 and 50: ";
cin >> age;

cout << "A number between 0 and 15: ";
cin >> kids;

cout << endl;

cout << endl << endl << "My name is " << name << "I live in " << city << " activity:";
cout << "I am " << age << "My name is " << product << "My name is " << activity;
cout << "I have " << kids << "My name is " << animal << "My name is " << petname;
cout << "I will " << petname << "My name is " << activity << "My name is " << endl;
return 0;
}
```

```
Sample Run with User Input Shown in Bold
Enter the following information and I'll tell you a story.
Your name: [Enter]
The name of a city: [Enter]
A physical activity (e.g., jogging, playing handball): [Enter]
An animal: [Enter]
Food or product you can buy: [Enter]
An adjective room (e.g., blue one): [Enter]
A number between 10 and 50: [Enter]
A number between 0 and 15: [Enter]

There once was a person named [Name] who lived in [City].
At the age of [Age], [Name] graduated
from high school and went to work in a potato chip factory.
Every day, [Name] ate [Activity] with [Animal] and [Product].
Every weekend the family and dog ran fast and stayed together.
```

尝试使用各种输入运行此程序。
然后尝试修改它来编造新故事。

## 复习问题与练习

### 简答题

- 1. 假设已按以下方式定义字符串对象：

  ```
  string description;
  ```

  - A) 编写一条cin语句，读取一个单词的描述。
  - B) 编写一条语句，读取可以包含由空格分隔的多个单词的描述。

- 2. 编写一个字符数组的定义语句，其大小足以容纳以下任何字符串：

  - "Billy Bob's Bikes"
  - "Sutton's Auto Supply"
  - "Misty Hills School of Architecture"
  - "Old Colony Company"

- 3. 假设数组名按以下方式定义：

  ```
  char name[25];
  ```

  - A) 使用流操纵符，编写一条cin语句，将字符串读入name，但读取的字符数不超过name所能容纳的数量。
  - B) 使用getline函数，编写一条cin语句，将字符串读入name，但读取的字符数不超过name所能容纳的数量。

- 4. 假定义了以下变量：

  ```
  int num;
  double reg;
  char section;
  ```

  编写一条cin语句，将输入读入这些变量中的每一个。

- 5. 以下程序必须包含哪些头文件？

  ```
  int main()
  {
      double amount = 65.7;
      double tax = taxRate * amount; // taxRate = 0.0675;
      cout << setw(8) << amount << endl;
      return 0;
  }
  ```

- 6. 编写一个名为city的字符数组的定义语句。它应足够大，能够容纳长度为30个字符的字符串。

- 7. 假设程序中出现以下预处理器指令：

  ```
  #define SIZE 12
  ```

  预处理器将如何重写以下行？

  - A) price = SIZE * unitCost;
  - B) cout << setw(SIZE) << 99.7;
  - C) cout << SIZE;

- 8. 通过在值列中写出每个表达式的值来完成以下表格。

| 表达式 | 值 |
|---|---|
| 20 / 3 - 2 | |
| 6 + 18 / 3 * 6 | |
| 8 + 10 / 2 | |
| 9 - 3 * 2 | |
| 11 % 2 + 18 / 3 - 1 | |
| 9 - (7 - 3) * 2 | |
| (10 - 7) / 2 + 1 | |
| 14 % 5 + 3 * 2 - 1 | |
| (19 - 1) / (3 + 3) / 4 | |

- 9. 为以下代数表达式编写C++表达式：

  - A) a = 7x
  - B) z = 5x + 14y + 6k
  - C) y = x^4
  - D) R = (a + b + c) / 48
  - E) c = a^2 / b^3

- 10. 假设程序有以下变量定义：

  ```
  int x;
  char c;
  double weight;
  ```

  和以下语句：

  ```
  weight = x * c / 2;
  ```

  会发生哪些自动数据类型转换？

- 11. 假设程序有以下变量定义

  ```
  int a, b = 3;
  double x = 2.1;
  ```

  和以下语句：

  ```
  a = b + c;
  ```

  变量a中将存储什么值？

- 12. 假设xray和valsalva都是整数。使用类型转换表达式重写以下语句，使其不再执行整数除法。

  ```
  xray = xray / valsalva;
  ```

- 13. 重写以下变量定义，使该变量成为值为12的命名常量。

  ```
  int age;
  ```

- 14. 通过在右侧列中编写带有复合赋值运算符的语句来完成以下表格。这些语句应等同于左侧列中的语句。

| 带赋值运算符的语句 | 带复合赋值运算符的语句 |
|---|---|
| x = x + 5; | |
| total = total + subtotal; | |
| dirt = dirt * 2; | |
| gross = gross / 4; | |
| wage = wage % increase; | |
| num = num - 7; | |

- 15. 编写一个多重赋值语句，可用于替代以下赋值语句组：

  ```
  num1 = 1;
  num2 = 1;
  num3 = 1;
  num4 = 1;
  ```

- 16. 使用一个...替换以下语句：




为读取结构的每个成员赋值，然后返回该结构。

45. 编写名为 Items 的联合体的声明，包含以下成员。然后定义一个名为 antEater 的 Items 联合体变量。

```
alpha: a character          // 1 type
beta: an integer            // 2 type
gamma: a long integer       // 4 type
delta: a long double        // 8 type
```

46. 为 antEater 分配了多少字节的内存？

## 算法工作台

47. 假设有一个名为 Inventory 的类，用于跟踪公司库存中的产品。它具有成员变量 productDescription 和 qtyOnHand。编写一个构造函数，用传递的参数值初始化一个新的 Inventory 对象，同时为每个参数提供合理的默认值。

48. 编写一个返回类型的成员函数，接受一个单位数量的参数，并从库存中移除该数量的物品。如果操作成功完成，应返回该物品库存中剩余的单位数量。但是，如果要从库存中移除的单位数量大于库存中的单位数量，则不应执行移除操作，并应返回 -1 作为错误信号。

## 查找错误

以下每个声明、程序和程序段都有错误。尽可能多地找出错误。

49.

```
A)
struct
{
    int x;
    double y;
};
```

```
B)
struct Balloon
{
    string name;
    int age;
};
```

### 50.

```
A)
struct Node
{
    int a, b;
}
int main()
{
    Node a = 10;
    Node b = 20;
    return 0;
}
```

```
B)
inline ostream&
using namespace std;
struct Node
{
    int a, b, c;
}
int main()
{
    Node a = 1, b = 2, c = 3;
}
}
ThreeValue
cout << value of end;
return 0;
}
```

### 51.

```
A)
struct Name
{
    string first;
    string last;
}
int main()
{
    Name customer ("John", "Doe");
    cout << Name.first << endl;
    cout << Name.last << endl;
    return 0;
}
```

```
B)
struct Node
{
    int a = 5;
    int b = 10;
}
}
int main() {
    int a;
    cin >> a;
    while (a != 0) {
        cout << a << endl;
        return 0;
    }
}
```

### 52)

- A)

```
class Circle:
private:
    double centerX;
    double centerY;
public:
    double getCenterX();
    double getCenterY();
    void setCenter(double, double);
    double area(double);
}
```

- B)

```
Airline: overstream
Class Airplane:
Class Airplane:
Private:
    double airspeed;
    double altitude;
Public:
    Airplane(double airspeed = 0, // Constructor
             double altitude = 0);
    double getAirspeed();
    { return airspeed; }
    int main()
{
    double earth;
    cout << "What is your weight? ";
    cin >> earth;
    cout << "On Mars, you would weigh ";
    cout << "on the moon" << endl;
    return 0;
}
```

- C)

```
Airline overstream
class Football:
{
    int weight;
public:
    void setWeight(int);
```

### 53)

```
void setWeight(int w)
{
    weight = w;
}
int main()
{
    mammal cow;
    mammal.setWeight(200);
    cout << "The weight is " << cow.weight << endl;
    return 0;
}
```

- B) class Change
{
private:
    int pennies;
    int nickels;
    int dimes;
    int quarters;
public:
    Change( pennies = nickels = dimes = quarters = 0 );
};
Change::Change( int p, int n = 50, int d = 50, int q = 250 );
void Change::Change( pennies = p, nickels = n, dimes = d, quarters = q;
{
    pennies = p;
    nickels = n;
    dimes = d;
    quarters = q;
}

### 54.

如果以下列表中的项目出现在问题域描述中，哪些会是潜在的类？

- 动物
- 接种
- 医生
- 患者
- 药物
- 手术室
- 服务
- 文员
- 护士
- 不良措施
- 客户

### 55.

查看以下问题域描述：

银行向其客户提供以下类型的账户：储蓄账户、支票账户、货币市场账户。客户可以向账户存入资金（从而增加其余额）、从账户取出资金（从而减少其余额），并获得账户利息。每个账户都有一个利率。

假设你正在编写一个应用程序，用于计算银行账户获得的利息金额。

- A) 识别此问题域中的潜在类。
- B) 精简列表，仅包含此问题所需的类或类。
- C) 识别类或类的职责。

## 软技能

在团队中工作通常可以帮助个人更好地理解与编程相关的新想法。其他人可以解释你不理解的事情。此外，你会发现，向他人解释某事时，你实际上会更好地理解它。

- 56. 写下你关于第 7 章面向对象编程材料的一个问题。例如，你可以提到你希望了解关于对象如何创建、实例化、对象与类如何相关，或重载构造函数如何工作的内容。然后与另外三到四名学生组成小组。小组中的每个人都应该参与回答其他成员提出的问题。

## 编程挑战

- 1. 电影数据

编写一个程序，使用名为 MovieData 的结构来存储电影的以下信息：
标题
导演
发行年份
运行时间（分钟）

包含一个构造函数，允许在创建 MovieData 变量时指定所有四个成员数据值。程序应创建两个 MovieData 变量，并依次将每个变量传递给一个以清晰格式显示电影信息的函数。

### 2. 电影利润

修改为编程挑战 1 编写的电影数据程序，以包含两个额外成员，用于保存电影的制作成本和第一年收入。应修改构造函数，以便在创建 MovieData 变量时可以指定所有六个成员值。修改显示电影数据的函数，以显示标题、导演、发行年份、运行时间和第一年的盈亏。

### 3. 企业销售数据

编写一个程序，使用名为 CorpData 的结构来存储公司分部的以下信息：
分部名称（如东、西、北、南）
第一季度销售额
- 第二季度销售额
- 第三季度销售额
- 第四季度销售额
- 全年总销售额
- 平均季度销售额。

包含一个构造函数，允许在创建企业变量时指定分部名称和四个季度销售额。

程序应创建该结构的四个变量，分别代表以下企业分部：东、西、北、南。

每个变量应依次传递给一个函数，该函数计算并存储该分部的总销售额和平均季度销售额。使用一个通过地址传递每个变量的 void 函数。该函数应依次将每个变量传递给一个显示分部名称、总销售额和季度平均值的函数。

### 4. 月度预算

一名学生制定了以下月度预算：

| 类别 | 金额 |
| :--- | :--- |
| 住房 | $500.00 |
| 公用事业 | $150.00 |
| 家庭开支 | $65.00 |
| 交通 | $50.00 |
| 食品 | $250.00 |
| 医疗 | $30.00 |
| 保险 | $100.00 |
| 娱乐 | $150.00 |
| 服装 | $75.00 |
| 杂项 | $50.00 |

编写一个程序，声明一个 MonthlyBudget 结构，包含用于保存每个费用类别的成员变量。程序应创建两个 `MonthlyBudget` 结构变量。第一个将保存上面给出的预算数字。第二个将传递给一个函数，该函数让用户输入上个月每个预算类别实际花费的金额。然后程序应将两个结构变量传递给一个函数，该函数显示一份报告，显示学生在每个类别中超支或节省的金额，以及整个月度预算超支或节省的金额。

### 5. 起伏

编写一个程序，在屏幕底部中央左侧几英寸处显示单词 UP，并在屏幕顶部中央右侧几英寸处显示单词 DOWN。大约每秒移动一次，将单词 UP 向上移动一行，将单词 DOWN 向下移动一行，直到 UP 从屏幕顶部消失，DOWN 从屏幕底部消失。

### 6. 循环起伏

修改你为编程挑战 5 编写的程序，使得在从屏幕消失后，单词 UP 重新出现在屏幕底部，单词 DOWN 重新出现在屏幕顶部。这些单词应继续移动，直到用户按 [Enter] 键终止程序。

### 7. 左和右

修改你为编程挑战 6 编写的程序，以显示单词 LEFT（从屏幕右侧开始，位于中间下方一两行）和 RIGHT（从屏幕左侧开始，位于中间上方一两行）。以大约每秒 6 次移动的速度，将 LEFT 向左移动，将 RIGHT 向右移动，直到


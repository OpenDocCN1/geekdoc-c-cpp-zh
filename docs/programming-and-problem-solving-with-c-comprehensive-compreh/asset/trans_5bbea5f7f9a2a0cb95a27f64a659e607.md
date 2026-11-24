

| 姓名 | 号码 |
|---|---|
| Helmand | 5550101 |
| Jeng | 5552345 |
| Kellaug | 8881077 |
| Lepoutre | 9994280 |
| Marini | 7714444 |
| McCartney | 5550003 |
| Meely | 8884902 |
| Melchiore | 5557391 |
| Smit | 8883129 |
| Teernsma | 7713618 |

图 17.14 映射的概念示意图

以下语句

```cpp
map<string, int>::iterator place;
place = phonebook.find("Eben Johnson");
cout << *place.first << ": " << *place.second << endl;
phonebook.erase(place);
```

这会导致 find 返回一个指向 phonebook 中该 pair 元素的迭代器。对迭代器解引用后，我们可以使用 first 和 second 输出 pair 的两个部分。最后一条语句删除该元素。

这一切看起来不错，但编码起来有点繁琐。如果我们能直接使用数组语法就好了，是不是？这是 set 和 map 之间的另一个重大区别。对于 map，[] 运算符被重载，使我们能够将前面的代码段写成如下形式：

```cpp
map<string, int> phonebook;
string name = "Eben Johnson";
phonebook["name"] = 5550001;
cout << name << ": " << phonebook[name] << endl;
phonebook.erase(name);
```

如下面的案例研究所示，映射还可以用于将输入字符串转换为枚举值。

## 快速检查

- 17.6.1 什么是关联数据结构？（第 930 页）
- 17.6.2 set 和 map 之间的主要区别是什么？（第 933 页）
- 17.6.3 map 容器中重载了哪个运算符，使得从中存储和检索值变得容易？（第 934 页）
- 17.6.4 为什么我们称 map 为关联结构？（第 933 页）
- 17.6.5 你将如何将数字 42 插入名为 matches 的映射中，位于键值为 "answer" 的位置？（第 933–934 页）

## 问题解决案例研究

## 创建一副牌

**问题：** 在概率与统计课程中，你正在做一个项目，以经验方式探索各种纸牌游戏中特定牌型出现的概率。你希望首先开发一组类，用于模拟一副由 52 张牌组成的牌组，包含四种花色（红心、梅花、方块、黑桃），每种花色有 13 个点数（A 到 K）。一旦这些类正常工作，你就可以轻松构建所需的驱动程序来验证你的假设。

**识别初始类：** 基于问题描述，潜在类的列表如下：

- Deck
- Card
- Suits
- Values
- Hands
- Games

**筛选：** 稍加思考便可清楚，最后两个类涉及的是更大的问题，而非当前手头的任务。显然，我们需要一个结构来表示牌组以及单张牌。我们真的需要分别表示花色和点数的独立类吗，还是可以只使用一对 **枚举** 值？你预计在某些实验中希望能够输入牌的名称，并将 **枚举** 值转换回字符串的功能封装起来会很不错。所以，是的，构建表示这些对象的类是有意义的。

这是我们筛选后的列表：

- Deck
- Card

## 花色 点数

**初始类设计：** 让我们先看看最简单的类，它们分别表示花色和点数。除了特定的枚举外，这两个类很可能几乎相同。我们可以从 **花色** 开始，因为它的范围比 **点数** 小。我们希望能够从字符串或整数构造花色值。默认情况下，它应使用最小值 **梅花**。我们希望观察者能够将值转换为 **整数** 或 **字符串**。我们可以将这些职责称为 **转字符串** 和 **转整数**。为了比较，我们还应提供小于和等于的测试。

对职责的快速走查显示，大多数职责都很简单。在 **转字符串** 中，我们可以使用一个按 **枚举** 索引的字符串数组，将值转换为字符串。但是，对于接受字符串的构造函数，我们如何反向操作呢？正如我们刚才看到的，**映射** 是这项任务的完美选择。但还有一个问题。我们需要将输入字符串转换为全大写，以便正确匹配。我们可以使用循环将字符串逐字符转换为大写，但快速浏览 STL 后发现有一个名为 **转换** 的算法可以为我们完成这项工作。这是该类设计的 CRC 卡：

| 类名：Suits | 超类：无 | 子类：无 |
|---|---|---|
| 职责 | 协作类 | |
| 创建 Suits() | | |
| 创建 Suits(string) | 映射, 转换 | |
| 创建 Suits(int) | | |
| toString() 返回 string | | |
| toInt() 返回 int | | |
| Operator < 返回 bool | | |
| Operator == 返回 bool | | |

**点数** 类除了名称外将完全相同，因此我们不展示其 CRC 卡。以下是基于 CRC 卡设计的这两个类的规格文件。在考虑其实现之前，我们将等到完成其余设计。

```cpp
//************************
// SPECIFICATION File for class Suits
//************************
#include <string>
using namespace std;

class Suits
{
public:
    // Constructors
    Suits();
    Suits(string initString);
    Suits(int initInt);
    // Observers
    string toString() const;
    int toInt() const;
    // Relational operators
    bool operator<(Suits otherSuit) const;
    bool operator==(Suits otherSuit) const;

    enum Suit {CLUBS, DIAMONDS, HEARTS, SPADES};
    private:
    Suit MySuit;
};
```

```cpp
//************************
// SPECIFICATION File for class Values
//************************
#include <string>
using namespace std;

class Values
{
public:
    // Constructors
    Values();
    Values(string initString);
    Values(int initInt);
    // Observers
    string toString() const;
    int toInt() const;
    // Relational operators
    bool operator<(Values otherValue) const;
    bool operator==(Values otherValue) const;

    enum Value {ACE, TWO, THREE, FOUR, FIVE, SIX, SEVEN,
    EIGHT, NINE, TEN, JACK, QUEEN, KING};
    private:
    Value myValue;
};
```

现在让我们考虑一下 Card 的职责。我们应该提供一个接受点数和花色的构造函数。我们还希望能够观察这两个成员。由于有必要将卡片相互比较，我们还应支持关系运算符。我们就全部包含进去，以便将来使用。再次快速走查显示，这些职责中的大多数都很简单。然而，比较需要计算卡片在牌组中的等级（其花色值乘以 13 加上其面值）。如果我们创建一个辅助函数来执行此计算，将简化我们的工作。这是 Card 的 CRC 卡：

| 类名：Card | 超类：无 | 子类：无 |
|---|---|---|
| 职责 | 协作类 | |
| 创建 Card() | | |
| 创建 Card(Values, Suits) | Values, Suits | |
| 获取值 返回 Values | Value | |
| GetSuit 返回 Suits | Suits | |
| Operator < 返回 bool | | |
| Operator > 返回 bool | | |
| Operator == 返回 bool | | |
| Operator <= 返回 bool | | |
| Operator >= 返回 bool | | |
| Operator != 返回 bool | | |

事实上，这个类非常简单，我们可以直接实现它：

```cpp
// ********************************************************
// SPECIFICATION FILE for class Card
// ********************************************************
#include "Values.h"
#include "Suits.h"
class Card
{
public: // Constructors
    Card();
    Card(Values initValue, Suits initSuit);
    // Observers
    Values GetValue() const;
    Suits GetSuit() const;
    // Relational operators
    bool operator<(const Card& otherCard) const;
    bool operator>(const Card& otherCard) const;
    bool operator==(const Card& otherCard) const;
    bool operator<=(const Card& otherCard) const;
    bool operator>=(const Card& otherCard) const;
    bool operator!=(const Card& otherCard) const;
private:
    Values myValue;
    Suits mySuit;
    int rank() const; // Helper function for relational ops
};
```


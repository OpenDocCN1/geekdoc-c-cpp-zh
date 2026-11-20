

## 示例运行：

```
Line 8: My grade: A
Line 9: The ordinal value of myGrade is 0
Line 10: myGrade name: A
Line 11: mySport: BASKETBALL
Line 12: The ordinal value of mySport is 1
Line 13: mySport name: BASKETBALL
Line 14: Sport:
BASEBALL's ordinal value is 0
BASKETBALL's ordinal value is 1
FOOTBALL's ordinal value is 2
GOLF's ordinal value is 3
HOCKEY's ordinal value is 4
SOCCER's ordinal value is 5
TENNIS's ordinal value is 6
```

前面的程序工作原理如下。第 1 行和第 2 行的语句分别定义枚举类型 Grades 和 Sports。第 4 行的语句将 myGrade 声明为 Grades 类型的引用变量，第 5 行的语句将 mySport 声明为 Sports 类型的引用变量。第 6 行的语句将对象 A 赋给 myGrade，第 7 行的语句将对象 BASKETBALL 赋给 mySport。

第 8 行的语句输出 myGrade，第 9 行的语句使用方法 ordinal 输出 myGrade 的序数值，第 10 行的语句使用方法 name 输出 myGrade 的名称。

第 11 行的语句输出 mySport，第 12 行的语句使用方法 ordinal 输出 mySport 的序数值，第 13 行的语句使用方法 name 输出 mySport 的名称。

第 15 行的 foreach 循环输出 Sports 的值及其序数值。注意，表达式 Sports.values() 中的方法 values 将枚举类型 Sport 的值作为列表返回。循环控制变量 sp 逐个遍历这些值，从第一个值开始。

本节开头指出，枚举类型是一种特殊的类，枚举常量是指向该枚举类型对象的引用变量。因为枚举类型是一个类，除了枚举常量之外，它还可以包含构造函数、（私有）数据成员和方法。在详细描述枚举类型或 enum 之前，请注意以下几点：

- 1. 枚举类型使用关键字 enum 而不是 class 来定义。
- 2. enum 类型隐式为 final，因为枚举常量不应被修改。
- 3. 枚举常量隐式为 static。

- 4. 一旦创建了枚举类型，就可以声明该类型的引用变量，但不能使用运算符 new 实例化对象。事实上，尝试使用运算符 new 实例化对象会导致编译错误。

（因为枚举对象不能使用运算符 new 实例化，所以枚举的构造函数（如果有）不能是 public。事实上，枚举类型的构造函数隐式为 private。）

本节前面定义了枚举类型 Grades。让我们通过添加构造函数、数据成员和方法来重新定义这个枚举类型。请考虑以下定义：

```
public enum Grades
{
   A ("Range 90% to 100%"),
   B ("Range 80% to 89.99%"),
   C ("Range 70% to 79.99%"),
   D ("Range 60% to 69.99%"),
   F ("Range 0% to 59.99%");

   private final String range;

   private Grades ()
   {
      range = "";
   }

   private Grades (String str)
   {
      range = str;
   }

   public String getRange ()
   {
      return range;
   }
}
```

这个枚举类型 Grades 包含枚举常量 A、B、C、D 和 F。它有一个类型为 String 的私有命名常量 range、两个构造函数和方法 getRange。注意，每个 Grades 对象都有数据成员 range。让我们考虑以下语句：

A "Range 90% to 100%"

这条语句使用带参数的构造函数和字符串 "Range 90% to 100%" 创建 Grades 对象，并将该对象赋给引用变量 A。方法 getRange 用于返回对象中包含的字符串。

在构造函数的标题中不需要指定修饰符 private。每个构造函数隐式为 private。因此，枚举类型 Grades 的两个构造函数可以写成：

```
Grades()
{
    range = "";
}
Grades(String str)
{
    range = str;
}
```

示例 D-4 说明枚举类型 Grades 的工作原理。

## 示例 D-4

```
public class EnumExample2
{
    public static void main(String[] args)
    {
        System.out.println("Grade Ranges"); //Line 1
        for (Grades gr : Grades.values()) //Line 2
            System.out.println(gr + " " +
            gr.getRange()); //Line 3
        System.out.println(); //Line 4
    }
}
```

## 示例运行：

```
Grade Ranges
A Range 90% to 100%
B Range 80% to 89.99%
C Range 70% to 79.99%
D Range 60% to 69.99%
F Range 0% to 59.99%
```

第 2 行的 foreach 循环使用方法 values 将枚举常量作为列表检索。第 3 行的方法 getRange 用于检索 Grades 对象中包含的字符串。

下面的编程示例使用枚举类型创建一个玩石头剪刀布游戏的程序。

## 编程示例：石头、剪刀、布游戏

每个人都熟悉石头剪刀布游戏。游戏有两名玩家，每人从三个物体中选择一个：石头、剪刀或布。如果玩家 1 选择石头，玩家 2 选择布，则玩家 2 获胜，因为布包裹石头。游戏按照以下规则进行：

- 如果两名玩家选择相同的物体，则这一局是平局。
- 如果一名玩家选择石头，另一名玩家选择剪刀，则选择石头的玩家赢得这一局，因为石头砸碎剪刀。
- 如果一名玩家选择石头，另一名玩家选择布，则选择布的玩家赢得这一局，因为布包裹石头。
- 如果一名玩家选择剪刀，另一名玩家选择布，则选择剪刀的玩家赢得这一局，因为剪刀剪断布。

我们编写一个交互式程序，允许两名玩家玩这个游戏。

输入：该程序有两种输入：
- 玩家玩游戏的响应
- 玩家的选择

输出：玩家的选择和每一局的获胜者。游戏结束后，还应输出总局数以及每位玩家获胜的次数。

## 问题分析与算法设计

两名玩家玩这个游戏。玩家通过键盘输入他们的选择。每位玩家输入 R 或 r 表示石头，P 或 p 表示布，S 或 s 表示剪刀。当第一名玩家输入选择时，第二名玩家要移开视线。一旦两个输入都完成，如果输入有效，程序将输出玩家的选择并宣布这一局的获胜者。游戏持续进行，直到其中一名玩家决定退出。游戏结束后，程序输出总局数以及每位玩家获胜的次数。此讨论转化为以下算法：

- 1. 简要说明游戏及其玩法。
- 2. 询问用户是否想玩游戏。
- 3. 获取两名玩家的出招。
- 4. 如果出招有效，输出出招和获胜者。
- 5. 更新总游戏计数和获胜者计数。
- 6. 只要用户继续玩游戏，就重复步骤 2–5。
- 7. 输出局数以及每位玩家获胜的次数。

为了描述对象 ROCK、PAPER 和 SCISSORS，我们定义以下枚举类型：

```
public enum RockPaperScissors
{
    ROCK ("Rock crushes scissors."),
    PAPER ("Paper covers rock."),
    SCISSORS ("Scissors cuts paper.");

    private String msgs;

    private RockPaperScissors ()
    {
        msgs = "";
    }

    private RockPaperScissors(String str)
    {
        msgs = str;
    }

    public String getMessage ()
    {
        return msgs;
    }
}
```

变量（方法 main）很明显，在方法 main 中需要以下变量：

```
int gameCount; //to count the number of
//games played
int winCount1; //to count the number of
//games won by player 1
int winCount2; //to count the number of
//games won by player 2
int gameWinner;
char response; //to get the user's response
//to play the game
char selection1;
char selection2;
RockPaperScissors play1; //player1's selection
RockPaperScissors play2; //player2's selection
```

该程序分为六个方法，以下各部分将详细描述。


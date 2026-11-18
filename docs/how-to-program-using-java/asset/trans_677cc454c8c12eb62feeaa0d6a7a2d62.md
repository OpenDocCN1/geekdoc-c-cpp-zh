

他收到多少钱以及花费多少钱。程序将需要哪些变量？

金钱是浮点数值，因此埃尔维斯程序中的所有值都将声明为 double。会有一个变量存储他当前拥有的金额，另一个变量存储他花费的任何金额。这些将用于合适的表达式，以便在他花费一些金额后更新他拥有的金额。

他收到的金额不太可能经常变化，但偶尔可能会变化，因此会使用常量来表示该金额。声明可能如下所示：

```
final double weeklyPocketMoney = 15.00;
double pocketMoney;
double amountSpent;
```

程序中可能会有这样的赋值语句：

```
pocketMoney += weeklyPocketMoney;
```

这当然等同于：

```
pocketMoney = pocketMoney + weeklyPocketMoney;
```

另一个赋值语句会改变埃尔维斯花费一些金额后拥有的金额：

```
pocketMoney = pocketMoney - amountSpent;
```

请记住，最后这条语句也可以写成：

```
pocketMoney -= amountSpent;
```

看看这种简写如何节省输入！下面是一个完整示例：

```
/* MoneyTracker.java - A simple pocket-money tracker
Author     : GPH
Date       : 30th December 2002
Tested on  : Linux (Red Hat 7.3) with JDK 1.4.0
*/

public class MoneyTracker
{
   private final double WeeklyAllowance = 15.00;
   private double pocketMoney;

   public MoneyTracker (double amount)
   {
      pocketMoney = amount;
   }

   public double getAmount ()
   {
      return pocketMoney;
   }
}
```

```
public void spend (double amountSpend)
{
    pocketMoney -= amountSpend;
}
public void addAllowance()
{
    pocketMoney += WeeklyAllowance;
}
public static void main(String args[])
{
    MoneyTracker mt = new MoneyTracker (13.50);
    double amountSpend = 5.30;
    System.out.println ("Money left from previous week : £"
        + mt.getAmount ());
    mt.addAllowance();
    System.out.println ("After this week's allowance : £"
        + mt.getAmount ());
    mt.spend (amountSpend);
    System.out.println ("After spending £" + amountSpend +
        " this week, there is £" +
        mt.getAmount () + " left.");
}
```

在这个示例中，类的构造函数接受一个参数（表示埃尔维斯拥有的金额），这是我们第一次看到这种情况，所以请仔细看！

## 示例 3 – 西拉的板球难题

西拉和她的朋友们都喜欢板球。因为喜欢让所有鸭子都开心，马芬尼尔先生允许他们每周四下午打板球。愿意打球的鸭子数量经常变化，取决于天气、翅膀酸痛等等。西拉编写了一个计算机程序，用来计算从合格鸭子中能组成多少支队伍。她的变量声明如下所示：

```
final int TEAMSIZE = 11;
int numDucks = 36;
```

西拉按如下方式计算能组成多少支队伍：

```
int numTeams = numDucks / TEAMSIZE;
```

当她运行程序时，程序告诉她本周有三支完整的队伍可用。她惊讶地发现有些鸭子没有队伍。这是怎么回事？

西拉搞混了数据类型，或者至少她没有仔细考虑除法结果会是什么。因为她赋值中的所有变量都是整数，所以发生了整数除法，并且除法的余数被忽略了。她需要一个表达式来计算有多少个备用球员，该表达式如下所示：

```
int spareDucks = numDucks % TEAMSIZE;
```

这使用了取模运算符，正如我们之前学到的，它给出第一个操作数除以第二个操作数的余数。这将告诉西拉周四下午会有多少只合格的鸭子无事可做。这个表达式等同于相当繁琐的：

```
int spareDucks = numDucks - (TEAMSIZE * numTeams);
```

说了这么多，将这些计算移到单独的方法中（例如 getNumTeams 和 getRemainder）是有意义的，这样如果计算需要大幅更改，可以在方法体中一次性完成，而不是在 main 方法中（可能）多次完成。

下面是完整程序：

```
/* Cricket Scheduler.java - Cilla's cricket scheduling software
Author : GPH
Date : 9th June 2003
Tested on : Linux (Red Hat 8.0), JDK 1.4.1
*/
public class CricketScheduler
{
public CricketScheduler () {}
public int getNumTeams (int num, int size)
{
return num / size;
}
public int getRemainder (int num, int size)
{
return num % size;
}
public void printInfo (int num, int size)
{
System.out.println ("There are " +num+ " ducks available.");
System.out.println ("This means " +getNumTeams(num, size)
+ " teams of " +size+ ".");
System.out.println ("This leaves " +getRemainder(num, size)
+ " substitutes.");
}
public static void main (String[] args)
{
CricketScheduler cs =new CricketScheduler ();
int numDucks = 36;
final int TEAMSIZE=11;
cs.printInfo (numDucks, TEAMSIZE);
}
}
```

![](img/88ab59a8a914ad6d2054af193af2fe40_126_0.png)

### 8.1 假设 number 被声明为整型变量，以下每条语句会给 number 赋予什么值？

```
number = 10;
number = 10 + 6;
number = 10 * 6 + 4;
number = 10 * 6 / 4 / 2;
number = 10 * 6 + 4 / 2 - 2;
```

### 8.2 再次假设 number 被声明为整型变量且其值大于 0，以下所有语句都实现相同的效果。是什么？

```
number = number + number / number;
number += number / number;
number = number * number / 7 / 7;
```

### 8.3 编写另外两条语句，使其达到与练习 8.2 中语句相同的结果。

### 8.4 找出并解释以下代码片段中的问题：

```
int coots;
char answer;
coots = 10;
answer = coots;
```

### 8.5 找出并解释以下片段中的错误（或者，确实，错误）。

```
string name;
name = 'Buddy';
```

### 8.6 一个程序在字符串变量中存储一群鸭子最喜欢的巧克力棒名称。以下哪个是该变量的良好标识符？

- thefavouritechocolatebaroftheducks
- theDucksFavouriteBar
- walrus
- favBar
- THEDUCKSTOPBAR

### 8.7 假设 number 被声明为整型变量，这些语句对变量值有什么影响？

```
number --;
// number = 10;
// number *= 2;
```

### 8.8 建议用于存储以下内容的变量最可能的数据类型：

- 你的姓名
- 你的年龄
- 你的生日
- 你的身高
- 你的姓名缩写

### 8.9 解释、找出并纠正以下 Java 程序中的错误。

```
public class Days
{
public static void main(String args[])
{
final int daysInYear = 365;
double numYears = 64;
int totalDay = daysInYear * numYears;
System.out.println("There are " + totalDay + " days in " + numYears + " years.");
}
}
```

### 8.10 鸡蛋总是按半打（每包六个）出售。编写一个 Java 程序，声明一个变量来存储可供包装的鸡蛋数量，然后计算需要的盒子数量。可以假设每个盒子必须恰好包含六个鸡蛋。你的程序还应计算剩余多少个鸡蛋。如果新法规意味着鸡蛋必须按每盒十个出售，你需要在程序中做哪些更改？

### 8.11 本章中的所有示例都是使用对象编写的。它们也可以不使用对象来编写，我们承认，有时使用对象有点繁琐。请再看一遍，并请一位有经验的 Java 程序员向你展示如果不使用对象它们会是什么样子。本章有很多内容需要学习，所以你可能不久不想回头再读一遍！这里描述的思想是本书其他所有内容的基础，因此请确保在继续阅读之前对它们充满信心。

![](img/88ab59a8a914ad6d2054af193af2fe40_127_0.png)

你现在应该知道什么是变量以及如何声明变量。你应该理解变量具有类型和标识符。你应该知道如何为程序中的变量识别适当的类型并选择良好的标识符。


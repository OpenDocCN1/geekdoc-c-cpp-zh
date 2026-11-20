

这里，要分配给数组的每个元素都列在一个*数组初始化器*中。下面是一个`int`数组的数组初始化器示例：

```
int[] primes = { 2, 3, 5, 7, 11, 13, 17 };
```

**注意：** 使用初始化器创建的数组的长度由初始化器中列出的值的数量决定。

编写初始化器的另一种方法是这样的：

```
int[] primes = new int[] { 2, 3, 5, 7, 11, 13, 17 };
```

要使用这种类型的初始化器，请使用`new`关键字，后跟数组类型和一组空括号。然后编写初始化器。

## 将for循环与数组一起使用

处理数组最常见的方法之一是使用`for`循环。事实上，`for`循环是专门为了处理数组而发明的。下面是一个`for`循环，它创建一个包含100个随机数的数组，值范围从1到100：

```
int[] numbers = new int[100];
for (int i = 0; i < 100; i++)
    numbers[i] = (int) (Math.random() * 100) + 1;
```

下面是一个循环，它用用户输入的字符串填充一个玩家名称数组：

```
String[] players = new String[count];
for (int i = 0; i < count; i++)
{
    System.out.print("Enter player name: ");
    players[i] = sc.nextLine(); // sc is a Scanner
}
```

对于此示例，假设`count`是一个`int`变量，用于保存要输入的玩家数量。

你也可以使用`for`循环来打印数组的内容。例如：

```
for (int i = 0; i < count; i++)
    System.out.println(players[i]);
```

这里，名为`players`的`String`数组的元素被打印到控制台。

前一个示例假设数组的长度在循环执行前已存储在变量中。如果你手头没有数组长度，可以从数组的`length`属性中获取它：

```
for (int i = 0; i < players.length; i++)
    System.out.println(players[i]);
```

## 使用数组解决作业问题

偶尔，一个数组和一两个`for`循环可以帮你替孩子们解决作业问题。我曾帮女儿解决过一个七年级数学课的艰难作业。问题大致是这样的：

Bobo（这些问题里总有一个名叫Bobo的角色）周六去当地高中，发现学校所有1000个储物柜都整齐地关着。于是他从学校的一端开始，把它们都打开。然后他回到起点，关掉每隔一个储物柜（2号、4号、6号，以此类推）。然后他回到起点，每隔三个储物柜操作一次：如果是开着的，他就关上；如果是关着的，他就打开。然后他操作每隔四个、每隔五个储物柜，以此类推。他整个周末都在这样做，在走廊里来回走动，开关储物柜1000次。然后他感到无聊，回家了。学校1000个储物柜中有多少个还开着，是哪些？

哎呀！

这个问题颇具挑战性，作为一个计算机极客父亲，我觉得这是教女儿了解`for`循环和数组的好时机。于是我写了一个小程序，建立了一个包含1000个布尔值的数组。每个元素代表一个储物柜：`true`表示打开，`false`表示关闭。然后我写了一对嵌套的`for`循环来进行计算。

我的第一次尝试告诉我，1000个储物柜中有10000个被打开了，所以我意识到哪里出错了。在查看代码时，我意识到储物柜的编号是1到1000，但我数组中的元素编号是0到999，这部分导致了混淆，使得我的第一个答案荒谬可笑。

于是我决定创建一个包含1001个元素的数组，并忽略第一个元素。这样，索引就很好地对应储物柜编号了。

经过几个小时的工作，我写出了清单2-1中的程序。

### 清单2-1：解决经典储物柜问题

```
public class BoboAndTheLockers
{
    public static void main(String[] args)
    {
        // true = open; false = closed
        boolean[] lockers = new boolean[1001];  ->6

        // close all the lockers
        for (int i = 1; i < 1000; i++)   ->9
            lockers[i] = false;
```

### 清单2-1：（续）

```
for (int skip = 1; skip <= 1000; skip++)
{
    System.out.println("Bobo is changing every "
        + skip + " lockers.");
    for (int locker = skip; locker < 1000;
        locker += skip)
        lockers[locker] = !lockers[locker];
}
System.out.println("Bobo is bored"
    + " now so he's going home.");

// count and list the open lockers
String list = "";
int openCount = 0;
for (int i = 1; i <= 1000; i++)
{
    if (lockers[i])
    {
        openCount++;
        list += i + " ";
    }
}

System.out.println("Bobo left " + openCount
    + " lockers open.");
System.out.println("The open lockers are: "
    + list);
}
}
```

下面是该程序工作原理的要点：

- 6 这一行建立了一个包含1001个元素的布尔数组。我多创建了一个元素，以便可以忽略元素0。
- 9 这个for循环关闭所有储物柜。这一步其实不是必须的，因为布尔值会初始化为false，但明确进行初始化是个好习惯。
- 12 这个循环的每次迭代都代表一次完整的走廊行程，开关储物柜。skip变量表示Bobo每次行程跳过多少个储物柜。他先操作每个储物柜，然后是每隔一个，接着是每隔三个。所以这个循环只是从1计数到1000。
- 16 这个循环的每次迭代都代表走廊行程中在一个储物柜处的一次停留。for语句中的第三个表达式（在下一行）将skip变量添加到索引变量，以便Bobo在每次走廊行程中可以访问每个第n个储物柜。

- 18 这条语句使用非运算符(!)来反转每个储物柜的设置。因此，如果储物柜是打开的(true)，它会被设置为关闭(false)，反之亦然。

- 27 另一个for循环遍历所有储物柜并计算打开的数量。它还将每个打开的储物柜编号添加到字符串末尾，以便打印所有打开的储物柜。

该程序输出超过1000行，但只有最后几行很重要。如下：

```
Bobo is bored now so he's going home.
Bobo left 31 lockers open.
The open lockers are: 1 4 9 16 25 36 49 64 81 100 121 144 169
196 225 256 289 324 361 400 441 484 529 576 625 676 729
784 841 900 961
```

所以答案是：31个储物柜保持打开。我得了A。（我是说，我女儿得了A。）

顺便说一句，你注意到保持打开的储物柜是编号为完全平方数的那些吗？或者31是平方小于1000的最大数？我也没有注意到——直到第二天放学后女儿告诉我。

## 使用增强for循环

Java 1.5引入了一种新的for循环类型，称为增强for循环，旨在简化处理数组和集合（将在下一章介绍）的循环。当它与数组一起使用时，增强for循环的格式如下：

```
for (type identifier : array)
{
    statements...
}
```

type标识数组中元素的类型，identifier为用于访问每个元素的局部变量提供一个名称。array指定你要处理的数组。

下面是一个示例：

```
String[] days = { "Sunday", "Monday", "Tuesday",
    "Wednesday", "Thursday",
    "Friday", "Saturday" };

for (String day : days)
{
    System.out.println(day);
}
```

这个循环将以下行打印到控制台：

```
Sunday
Monday
Tuesday
Wednesday
Thursday
Friday
Saturday
```

换句话说，它将数组中的每个字符串分别打印在单独的一行上。

## 将数组与方法一起使用

你可以编写接受数组作为参数并返回数组作为返回值的方法。只需使用一组空括号来指示参数类型或返回类型是数组。

下面是一个静态方法，它创建并返回一个包含一周每天名称的String数组：

```
public static String[] getDaysOfWeek()
{
    String[] days = {"Sunday", "Monday", "Tuesday",
        "Wednesday", "Thursday",
        "Friday", "Saturday"};
    return days;
}
```

下面是一个静态方法，它将任何String数组的内容打印到控制台，每行一个字符串：

```
public static void printStringArray(String[] strings)
{
    for (String s : strings)
        System.out.println(s);
}
```

最后，下面是调用这些方法的两行代码：

```
String[] days = getDaysOfWeek();
printStringArray(days);
```

第一条语句声明一个String数组，然后调用getDaysOfWeek来创建数组。第二条语句将数组作为参数传递给printStringArray方法。


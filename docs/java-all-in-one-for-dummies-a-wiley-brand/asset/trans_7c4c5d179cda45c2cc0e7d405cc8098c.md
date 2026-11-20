

public static int getRandomNumber()
{
    int num = (int)(Math.random() * 10) + 1;
    return num;
}
}

在此程序中，getRandomNumber 方法使用 Math.random 方法计算 1 到 10 之间的随机数。（有关 Math.random 方法的更多信息，请参见第 II 册，第 3 章。）return 语句返回计算出的随机数。

因为 return 语句可以指定表达式，也可以指定简单变量，我同样可以这样编写 getRandomNumber 方法：

```
public static int getRandomNumber()
{
    return (int)(Math.random() * 10) + 1;
}
```

这里 return 语句包含计算随机数的表达式。

## 使用返回类型的方法

你可以在赋值语句中使用返回值的方法，如下所示：

```
int number = getRandomNumber();
```

这里调用了 getRandomNumber 方法，并将其返回的值赋给变量 number。

你也可以在表达式中使用返回值的方法，例如

```
number = getRandomNumber() * 10;
```

这里将 getRandomNumber 方法返回的值乘以 10，并将结果赋给 number。

## 你必须有一个正确的 return 语句

如果方法声明的返回类型不是 void，则必须使用 return 语句返回一个值。编译器不会允许你使用没有正确 return 语句的方法。

如果 return 语句位于 if 语句内部，情况可能会变得复杂。有时，编译器会被迷惑并拒绝编译你的程序。为了解释这种情况，我讲述以下关于多次尝试解决本应是简单编程问题的故事。

假设你想创建一个随机数方法，返回 1 到 20 之间的随机数，但永远不返回 12（因为你患有被称为十二恐惧症的病症，正如《花生漫画》中的露西会告诉你的那样，这是对数字 12 的恐惧）。你的第一个想法是直接忽略 12，如下所示：

```
public static int getRandomNumber()
{
    int num = (int) (Math.random() * 20) + 1;
    if (num != 12)
        return num;
}
```

然而，编译器不会被你的伎俩迷惑。它知道如果数字是 12，return 语句不会被执行，因此会发出“缺少 return 语句”的消息并拒绝编译你的程序。

你的下一个想法是每当出现 12 时就简单地将其替换为 11：

```
public static int getRandomNumber()
{
    int num = (int) (Math.random() * 20) + 1;
    if (num == 12)
        return num;
    else
        return 11;
}
```

当天晚些时候，你意识到这个解决方案不好，因为数字不再真正随机。一个好的随机数生成器的要求是，任何数字出现的概率都应与其他任何数字相同。但因为你将所有 12 都改为 11，导致 11 出现的概率是其他任何数字的两倍。

为了修复这个错误，你决定将随机数生成器放在一个循环中，只有当随机数不是 12 时循环才结束：

```
public static int getRandomNumber()
{
    int num;
    do
    {
        num = (int)(Math.random() * 20) + 1;
        if (num == 12)
            return num;
    } while (num == 12);
}
```

但编译器再次拒绝编译该方法。事实证明，编译器很聪明，但不够聪明。它没有捕捉到 do-while 循环中的条件与 if 语句中的条件相反这一事实，这意味着退出此循环的唯一方式是通过 if 语句中的 return 语句。因此，编译器再次抱怨“缺少 return 语句”。

之后。
- -> 69 askForAnotherRound 方法，如果用户输入 Y 或 y，则返回 true。
- -> 71 askForAnotherRound 方法，如果用户输入 N 或 n，则返回 false。

## 带参数的方法

参数是你可以传递给方法的一个值。然后，方法可以将该参数视为一个局部变量，该局部变量由调用方法传递给它的变量的值进行初始化。

清单 7-2 所示的猜谜游戏应用程序具有一个名为 getRandomNumber 的方法，该方法返回 1 到 10 之间的随机数：

```
public static int getRandomNumber()
{
   return (int)(Math.random() * 10) + 1;
}
```

此方法很有用，但如果你能告诉它希望随机数落在的范围，它会更有用。能够这样调用方法来获取 1 到 10 之间的随机数将非常好：

```
int number = getRandomNumber(1, 10);
```


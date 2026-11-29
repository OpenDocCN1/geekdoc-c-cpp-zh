

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_34_0.png)

## 编程

如果你已经理解了前一个示例，那么将 PAP 实现为 C# 程序对你来说应该特别容易：

```
class Program
{
    static void Main(string[] args)
    {
        const int Nmax = 10;        // maximale Anzahl von Werten
        Console.WriteLine("Maximalbestimmung einer Zahlenfolge:"); // Überschrift
        Console.WriteLine();        // Leerzeile
        int[] arr = new int[10];    // Array dimensionieren
        int n = 0;
        int max = 0;
        Console.Write("Geben Sie die gewünschte Anzahl von Werten ein: "); n = Convert.ToInt32(Console.ReadLine()); // Eingabe n
        if (n > Nmax)               // Bedingung trifft zu
        {
            Console.WriteLine("Es dürfen maximal nur " + Nmax.ToString() +
            " Werte eingegeben werden");
        }
        else // Bedingung trifft nicht zu
        {
            for (int i = 1; i <= n; i++) // Beginn der Schleife
            {
                Console.Write("Geben Sie die " + i + ". Zahl ein: ");
                arr[i - 1] = Convert.ToInt32(Console.ReadLine()); // Eingabe i-te Zahl in Array
                if ((i == 1) || (arr[i - 1] > max)) max = arr[i - 1];
            } // Ende der Schleife
            Console.WriteLine();
            Console.WriteLine("Das Maximum ist " + max.ToString() + "!"); // Ergebnis
            Console.ReadLine();
        }
    }
}
```

## 测试

程序启动后，你将立即被要求输入值的数量，该数量可以任意大。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_35_0.png)

## 备注

- 源代码中的注释仅限于相对于前一个示例的新内容，主要是数组和将恰好循环 n 次的 for 循环语句。
- 数组索引始终位于数组变量后面的方括号中。数组的下标从零开始，因此第一个数字存储在 arr[0] 中。
- 每个 .NET 对象都拥有的 ToString 函数将数组索引 i（整数类型）转换为字符串（字符串类型），以便可以通过 Write 进行输出。

## R3 在运行时更改数组大小

在前一个示例中，程序在单次运行后结束，之后需要重新启动。

### 任务描述

扩展程序，使其在确定最大值后可以重新开始或结束！

### 解决方案

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_36_0.png)

### 编程

程序流程与前一个示例有许多相似之处，因此仅通过注释指出新内容：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Maximum einer Zahlenfolge");       // Überschrift
        Console.WriteLine();                                  // Leerzeile
        int[] arr = null;
        int n = 0;
        int max = 0;
        string c = String.Empty;
        do
        {
            Console.WriteLine("Geben Sie die gewünschte Anzahl von Werten ein: ");
            n = Convert.ToInt32(Console.ReadLine());            // Eingabe n
            arr = new int[n];
            for (int i = 1; i <= n; i++)
            {
                Console.Write("Geben Sie die " + i.ToString() + ". Zahl ein: ");
                arr[i - 1] = Convert.ToInt32(Console.ReadLine()); // Eingabe i-te Zahl
                if ((i == 1) || (arr[i - 1] > max)) max = arr[i - 1];
            }
            Console.WriteLine();
            Console.WriteLine("Das Maximum ist " + max.ToString() + "!"); // Ergebnis
            arr = null;
            Console.WriteLine();
            Console.WriteLine("Wollen Sie das Programm beenden? (j/n) ");
            c = Console.ReadLine();
        } while (c != "j");
    }
}
```

### 测试

现在你可以重复计算循环任意次，并重新设定要输入的数字序列的长度（参见下图）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_38_0.png)

注意：输入 "j" 或 "n" 后，必须按回车键！

### 备注

- 通过 null（指向“无”的指针变量）释放数组占用的内存空间。
- do ... while 循环语句要求在末尾提供一个终止条件。
- 在我们的示例中，字符串变量 c 用于接收用户输入（“j”或“n”）。

## R4 将计算移至方法中

没有哪个程序不能进一步改进。由于从一组数字中可以获得的信息远不止最大值，你还需要解决另一个问题。

### 任务描述

扩展程序，使其也能输出最小值和平均值！

### 解决方案

尽管功能更加丰富，下图所示的 PAP 绝不会比其前身更复杂。这主要是通过将最大值、最小值和平均值的计算功能移至一个子程序（方法）来实现的。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_39_0.png)

### 编程

由于与前一个示例有许多相似之处，此处也仅通过注释指出特殊之处：

```
class Program
{
    // globale Variablen deklarieren:
    static int[] arr;
    static int max, min;
    static string av;
    static void berechne()        // hier beginnt die Methode
    {
        double sum = arr[0]; // lokale Variable
        min = arr[0]; max = arr[0]; // globale Variablen initialisieren
        int n = arr.Length - 1;
        for (int i = 1; i <= n; i++)
        {
            if (arr[i] > max)
                max = arr[i];
            else
                if (arr[i] < min) min = arr[i];
            sum += arr[i];
        }
        double d = sum / (n + 1); // Durchschnitt berechnen
        av = d.ToString("#0.00"); // globale Variable zuweisen
    } // hier endet die Methode

    static void Main(string[] args)
    {
        Console.WriteLine("Auswerten einer Zahlenfolge"); // Überschrift
        Console.WriteLine(); // Leerzeile
        int n = 0;
        string c = String.Empty;
        do
        {
            Console.WriteLine("Geben Sie die gewünschte Anzahl von Werten ein :");
            n = Convert.ToInt32(Console.ReadLine()); // Eingabe n
            arr = new int[n];
            for (int i = 1; i <= n; i++)
            {
                Console.Write("Geben Sie die " + i.ToString() + ". Zahl ein :");
                arr[i - 1] = Convert.ToInt32(Console.ReadLine()); // Eingabe i-te Zahl
            }
            Console.WriteLine();
            berechne(); // Zahlenfolge auswerten (Methodenaufruf)

            // Globale Variablen anzeigen:
            Console.WriteLine("Das Maximum ist " + max.ToString() + " !");
            Console.WriteLine("Das Minimum ist " + min.ToString() + " !");
            Console.WriteLine("Der Durchschnitt ist " + av + " !");
            arr = null;
            Console.WriteLine();

            Console.Write("Wollen Sie das Programm beenden? (j/n) ");
            c = Console.ReadLine();
            Console.WriteLine();
        }
        while (c != "j");
    }
}
```

### 测试

此程序提供的信息远比其前身多：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_41_0.png)

### 备注

- 在我们的源代码中，使用了全局级别（在整个程序内有效）和局部级别（在方法 berechnen 内有效）的变量。局部变量始终优先于同名的全局变量。
- ToString("#0.00") 方法在此带有一个所谓的格式字符串作为参数，以便将平均值（浮点数）转换为字符串，始终显示两位小数。
- arr 变量的 Length 属性返回数组元素的数量。由于动态数组的索引始终从零开始，最高索引始终比数量少一。
- 当需要提高程序的清晰度，或需要多次执行相同的代码段时，子程序（此处为用户自定义方法 berechne）总是很有用。此外，它还便于源代码的重复使用（参见下一个示例 R5）。


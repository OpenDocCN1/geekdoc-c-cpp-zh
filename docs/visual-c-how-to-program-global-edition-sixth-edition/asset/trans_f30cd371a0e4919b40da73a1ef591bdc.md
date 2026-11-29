

## 18.2 搜索算法

查找电话号码、访问网站以及查阅字典中单词的定义，都涉及搜索大量数据。接下来的两个部分讨论两种常见的搜索算法——一种易于编程但相对低效，另一种相对高效但编程更复杂。

### 18.2.1 线性搜索

线性搜索算法按顺序搜索数组中的每个元素。如果搜索键与数组中的元素不匹配，算法会测试每个元素，并在到达数组末尾时通知用户搜索键不存在。如果搜索键在数组中，算法会测试每个元素，直到找到与搜索键匹配的元素，并返回该元素的索引。

例如，考虑包含以下值的数组

| 34 | 56 | 2 | 10 | 77 | 51 | 93 | 30 | 5 | 52 |
|---|---|---|---|---|---|---|---|---|---|

以及一个正在搜索 51 的方法。使用线性搜索算法，该方法首先检查 34（位于索引 0）是否与搜索键匹配。不匹配，因此算法检查 56（位于索引 1）是否与搜索键匹配。该方法继续按顺序遍历数组，测试 2（位于索引 2），然后是 10（位于索引 3），然后是 77（位于索引 4）。当该方法测试 51（位于索引 5）时，它与搜索键匹配，该方法返回 51 在数组中的位置（5）。如果在检查每个数组元素后，该方法确定搜索键与数组中的任何元素都不匹配，该方法返回 -1。如果数组中有重复值，线性搜索返回数组中与搜索键匹配的第一个元素的索引。

### 执行线性搜索

图 18.2 实现了线性搜索算法。方法 Main 将局部变量声明为一个 Random 对象（第 10 行），用于生成随机 int 值，以及 int 数组 data（第 11 行），用于存储随机生成的 int。第 14–17 行将范围为 10–99 的随机 int 存储在 data 中。第 19 行使用字符串方法 Join 显示数组，创建一个由空格分隔数组元素的字符串。Join 的第一个参数是放置在每对元素之间的分隔符，第二个参数是数组。第 22–23 行提示并输入搜索键。第 26–45 行循环，直到用户输入 -1。第 29 行调用方法 LinearSearch 以确定 searchInt 是否在数组中。如果是，LinearSearch 返回元素的索引，该索引在第 33–34 行显示。如果不是，LinearSearch 返回 -1，第 38–39 行通知用户。第 43–44 行提示并输入下一个搜索键。

```csharp
// Fig. 18.2: LinearSearchTest.cs
// Class that contains an array of random integers and a method
// that searches that array sequentially.
using System;

public class LinearSearchTest
{
    static void Main()
    {
        var generator = new Random();
        var data = new int[10]; // create space for array

        // fill array with random ints in range 10-99
        for (var i = 0; i < data.Length; ++i)
        {
            data[i] = generator.Next(10, 100);
        }

        Console.WriteLine(string.Join(" ", data) + "\n"); // display array

        // input first int from user
        Console.Write("Enter an integer value (-1 to quit): ");
        var searchInt = int.Parse(Console.ReadLine());

        // repeatedly input an integer; -1 terminates the app
        while (searchInt != -1)
        {
            // perform linear search
            int position = LinearSearch(data, searchInt);

            if (position != -1) // integer was found
            {
                Console.WriteLine($"The integer {searchInt} was found in " +
                    $"position: {position}\n");
            }
            else // integer was not found
            {
                Console.WriteLine(
                    $"The integer {searchInt} was not found.\n");
            }

            // input next int from user
            Console.Write("Enter an integer value (-1 to quit): ");
            searchInt = int.Parse(Console.ReadLine());
        }
    }

    // perform a linear search on the data
    public static int LinearSearch(int[] values, int searchKey)
    {
        // loop through array sequentially
        for (int index = 0; index < values.Length; ++index)
        {
            if (values[index] == searchKey)
            {
                return index; // return the element's index
            }
        }
        return -1; // integer was not found
    }
}
```

图 18.2 | 包含随机整数数组并按顺序搜索该数组的方法的类。（第 1 部分，共 3 部分。）

```
90 84 62 28 68 55 27 78 73

Enter an integer value (-1 to quit): 78
The integer 78 was found in position: 8.

Enter an integer value (-1 to quit): 64
The integer 64 was found in position: 0.

Enter an integer value (-1 to quit): 65
The integer 65 was not found.

Enter an integer value (-1 to quit): -1
```

图 18.2 | 包含随机整数数组并按顺序搜索该数组的方法的类。（第 3 部分，共 3 部分。）

### 方法 LinearSearch

第 49–61 行执行线性搜索。搜索键传递给参数 searchKey。第 52–58 行遍历数组中的元素。第 54 行将数组中的当前元素与 searchKey 进行比较。如果值相等，第 56 行返回元素的索引。如果循环结束而未找到该值，第 60 行返回 -1。

### 线性搜索的效率

搜索算法都实现相同的目标——查找与给定搜索键匹配的元素（如果存在这样的元素）。然而，许多因素使搜索算法彼此不同。主要区别在于完成搜索所需的工作量。描述这种工作量的一种方法是使用 Big O 表示法，它是衡量算法最坏情况运行时间的指标——即算法解决问题可能需要付出多少努力。对于搜索和排序算法，这在很大程度上取决于数据集中有多少个元素以及所使用的算法。

### 常数运行时间

假设一个算法旨在测试数组的第一个元素是否等于第二个元素。如果数组有 10 个元素，此算法需要一次比较。如果数组有 1,000 个元素，此算法仍然只需要一次比较。事实上，此算法与数组中的元素数量完全无关，因此被认为具有常数运行时间，在 Big O 表示法中表示为 O(1)。O(1) 的算法不一定只需要一次比较。O(1) 只是意味着比较次数是常数——它不会随着数组大小的增加而增长。测试数组的第一个元素是否等于接下来的三个元素中的任何一个的算法仍然是 O(1)，尽管它需要三次比较。

### 线性运行时间

测试数组的第一个元素是否等于数组中任何其他元素的算法最多需要 n – 1 次比较，其中 n 是数组中的元素数量。如果数组有 10 个元素，此算法最多需要九次比较。如果数组有 1,000 个元素，此算法最多需要 999 次比较。随着 n 变得更大，表达式中的 n 部分占主导地位，减去一变得无关紧要。Big O 旨在突出这些主导项，并忽略随着 n 增长而变得不重要的项。因此，总共需要 n – 1 次比较的算法（如前面描述的算法）被称为 O(n)。O(n) 算法被称为具有线性运行时间。O(n) 通常读作“n 阶”或更简单地称为“n 阶”。

### 平方运行时间

现在假设你有一个数组，用于测试数组中的任何元素是否在数组的其他位置重复。第一个元素必须与数组中的每个其他元素进行比较。第二个元素必须与除了第一个以外的每个其他元素进行比较（它已经与第一个比较过了）。第三个元素必须与除了前两个以外的每个其他元素进行比较。最终，此算法将进行 (n – 1) + (n – 2) + ... + 2 + 1 或 n²/2 – n/2 次比较。随着 n 增加，n² 项占主导地位，n 项变得无关紧要。同样，Big O 表示法突出 n² 项，留下 n²/2。但正如我们很快将看到的，常数因子在 Big O 表示法中被省略。

Big O 关注算法的运行时间如何随处理的项目数量而增长。假设一个算法需要 n² 次比较。有四个元素时，算法需要 16 次比较；有八个元素时，算法需要 64 次比较。使用此算法，元素数量翻倍会使比较次数变为四倍。考虑一个类似的算法，需要 n²/2 次比较。有四个元素时，算法需要 8 次比较；有八个元素时，需要 32 次比较。同样，元素数量翻倍会使比较次数变为四倍。这两种算法都随 n 的平方增长，因此 Big O 忽略常数，两种算法都被认为是 O(n²)，称为平方运行时间，读作“n 平方阶”或更简单地称为“n 平方阶”。

当 n 较小时，O(n²) 算法（在当今每秒可执行数十亿次操作的个人计算机上运行）不会显著影响性能。但随着 n 增长，你会开始注意到性能下降。在百万级元素数组上运行的 O(n²) 算法需要一万亿次操作（其中每次操作实际上可能需要多条机器指令才能执行）。这可能需要几分钟才能执行。十亿级元素数组需要一百万万亿次操作，这个数字大到算法可能需要数十年！O(n²) 算法易于编写，如你不久将看到的。你还将看到具有更有利 Big O 指标的算法。这些高效算法通常需要更多的巧妙构思和努力来创建，但其卓越的性能往往值得付出额外的努力，尤其是当 n 变得很大时。

### 线性搜索运行时间

线性搜索算法在 O(n) 时间内运行。此算法的最坏情况是必须检查每个元素，以确定搜索项是否存在于数组中。如果数组的大小翻倍，算法必须执行的比较次数也会翻倍。如果与搜索键匹配的元素恰好位于数组前部或附近，线性搜索可以提供出色的性能。但我们寻求的是在所有搜索中平均表现良好的算法，包括与搜索键匹配的元素位于数组末尾附近的情况。


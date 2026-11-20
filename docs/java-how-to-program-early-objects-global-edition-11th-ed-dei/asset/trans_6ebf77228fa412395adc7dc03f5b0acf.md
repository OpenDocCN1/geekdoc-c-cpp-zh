

| 章节 | 算法 | 位置 |
|---|---|---|
| 排序算法： | | |
| 16 | 类 Collections 的 sort 方法 | 图 16.6–16.9 |
| | SortedSet 集合 | 图 16.16 |
| 19 | 选择排序 | 第 19.6 节 |
| | 插入排序 | 第 19.7 节 |
| | 递归归并排序 | 第 19.8 节 |
| | 冒泡排序 | 练习 19.5 和 19.6 |
| | 桶排序 | 练习 19.7 |
| | 递归快速排序 | 练习 19.10 |
| 21 | 二叉树排序 | 第 21.7 节 |

图 19.1 | 本文介绍的搜索和排序算法。（第 2 部分，共 2 部分。）

## 关于示例中计数器控制的 for 循环的说明

在本章中，我们使用许多计数器控制的 for 循环来演示使用各种算法进行搜索和排序的机制。现在，这些循环中的许多可以使用 Java SE 8 的流功能（第 17 章）来实现。

## 19.2 线性搜索

查找电话号码、通过搜索引擎查找网站以及在字典中查询单词定义，都涉及搜索大量数据。本节和第 19.4 节讨论两种常见的搜索算法——一种易于编程但相对低效（线性搜索），另一种相对高效但编程更复杂（二分搜索）。

### 线性搜索算法

线性搜索算法按顺序搜索数组中的每个元素。如果搜索键与数组中的元素不匹配，算法会测试每个元素，并在到达数组末尾时通知用户搜索键不存在。如果搜索键在数组中，算法会测试每个元素，直到找到与搜索键匹配的元素并返回该元素的索引。

例如，考虑包含以下值的数组

```
34 56 2 10 77 51 93 30 5 52
```

以及一个正在搜索 51 的程序。使用线性搜索算法，程序首先检查 34 是否与搜索键匹配。不匹配，因此算法检查 56 是否与搜索键匹配。程序继续顺序遍历数组，测试 2，然后是 10，然后是 77。当程序测试 51（与搜索键匹配）时，程序返回索引 5，即 51 在数组中的位置。如果在检查每个数组元素后，程序确定搜索键与数组中的任何元素都不匹配，它将返回一个哨兵值（例如，-1）。

## 线性搜索实现

类 LinearSearchTest（图 19.2）包含用于对 int 数组执行搜索的静态方法 linearSearch 和用于测试 linearSearch 的 main。

```
1 // Fig. 19.2: LinearSearchTest.java
2 // Sequentially searching an array for an item.
3 import java.security.SecureRandom;
4 import java.util.Arrays;
5 import java.util.Scanner;
6
7 public class LinearSearchTest {
8 // perform a linear search on the data
9 public static int linearSearch(int[] data, int searchKey) {
10 // loop through array sequentially
11 for (int index = 0; index < data.length; index++) {
12 if (data[index] == searchKey) {
13 return index; // return index of integer
14 }
15 }
16
17 return -1; // integer was not found
18 }
19
20 public static void main(String[] args) {
21 Scanner input = new Scanner(System.in);
22 SecureRandom generator = new SecureRandom();
23
24 int[] data = new int[10]; // create array
25
26 for (int i = 0; i < data.length; i++) // populate array
27 data[i] = 10 + generator.nextInt(90);
28 }
29
30 System.out.printf("%s%n%n", Arrays.toString(data)); // display array
31
32 // get input from user
33 System.out.print("Please enter an integer value (-1 to quit): ");
34 int searchInt = input.nextInt();
35
36 // repeatedly input an integer; -1 terminates the program
37 while (searchInt != -1) {
38 int position = linearSearch(data, searchInt); // perform search
39
40 if (position == -1) // not found
41 System.out.printf("%d was not found%n%n", searchInt);
42 else // found
43 System.out.printf("%d was found in position %d%n%n",
44 searchInt, position);
45 }
46 }
47
```

```
[59, 97, 34, 90, 79, 56, 24, 51, 30, 69]
Please enter an integer value (-1 to quit): 79
79 was found in position 4
Please enter an integer value (-1 to quit): 61
61 was not found
Please enter an integer value (-1 to quit): 51
51 was found in position 7
Please enter an integer value (-1 to quit): -1
```

图 19.2 | 顺序搜索数组中的项目。（第 2 部分，共 2 部分。）

### 方法 linearSearch

方法 linearSearch（第 9–18 行）执行线性搜索。该方法接收两个参数：要搜索的数组（data）和 searchKey。第 11–15 行遍历数组 data 中的元素。第 12 行将每个元素与 searchKey 进行比较。如果值相等，第 13 行返回该元素的索引。如果数组中存在重复值，线性搜索将返回与搜索键匹配的第一个元素的索引。如果循环结束仍未找到该值，第 17 行返回 –1。

### 方法 main

方法 main 允许用户搜索数组。第 24–28 行创建一个包含 10 个 int 的数组，并用 10–99 之间的随机 int 填充它。然后，第 30 行使用 Arrays 的静态方法 toString 显示数组内容，该方法返回数组的字符串表示形式，元素用方括号（[ 和 ]）括起来并用逗号分隔。
第 33–34 行提示用户输入并存储搜索键。第 38 行调用方法 linearSearch 以确定 searchInt 是否在数组 data 中。如果不在，linearSearch 返回 –1，程序通知用户（第 41 行）。如果 searchInt 在数组中，linearSearch 返回该元素的位置，程序在第 44–45 行输出该位置。第 49–50 行从用户处获取下一个搜索键。

### 使用 Java SE 8 流生成随机值数组

回顾第 17.14 节，您可以使用 SecureRandom 方法 ints 生成随机值流。在图 19.2 中，第 24–28 行可以替换为

```
int[] data = generator.ints(10, 10, 91).toArray();
```

ints 的第一个参数（10）是流中的元素数量。第二个和第三个参数表示 ints 生成的随机值将在 10 到 91 之间（不包括 91，即 10–90）。在得到的 IntStream 上，我们调用 toArray 以获取包含 10 个随机值的 int 数组。在本章的后续示例中，我们将使用这种基于流的技术，而不是使用 for 语句来填充数组。我们仍将使用 for 语句，以便创建可视化输出，展示搜索和排序算法的工作原理。

## 19.3 大 O 表示法

搜索算法都实现相同的目标——查找与给定搜索键匹配的元素（或元素），前提是这样的元素确实存在。然而，有许多方面区分了不同的搜索算法。主要区别在于完成搜索所需的工作量。描述这种工作量的一种方法是使用大 O 表示法，它指示算法解决问题可能需要付出多少努力。对于搜索和排序算法，这特别取决于数据元素的数量。在本章中，我们使用大 O 来描述各种搜索和排序算法的最坏情况运行时间。

### 19.3.1 O(1) 算法

假设一个算法旨在测试数组的第一个元素是否等于第二个元素。如果数组有 10 个元素，该算法需要一次比较。如果数组有 1000 个元素，它仍然只需要一次比较。事实上，该算法与数组中的元素数量完全无关。这种算法被认为具有常数运行时间，在大 O 表示法中表示为 O(1)，读作“阶一”。O(1) 算法不一定只需要一次比较。O(1) 只是意味着比较次数是常数——它不会随数组大小的增加而增长。一个测试数组的第一个元素是否等于接下来三个元素中任何一个的算法仍然是 O(1)，尽管它需要三次比较。

### 19.3.2 O(n) 算法

一个测试数组的第一个元素是否等于数组中任何其他元素的算法最多需要 n − 1 次比较，其中 n 是数组元素的数量。如果数组有 10 个元素，该算法最多需要九次比较。如果数组有 1000 个元素，它最多需要 999 次比较。随着 n 变得更大，表达式 n − 1 中的 n 部分“占主导地位”，减去一变得无关紧要。大 O 旨在突出这些主导项，并忽略随着 n 增长而变得不重要的项。因此，总共需要 n − 1 次比较（如前面描述的算法）的算法被称为 O(n)。O(n) 算法被称为具有线性运行时间。O(n) 通常读作“n 阶”或简称为“阶 n”。

### 19.3.3 O(n²) 算法

现在假设你有一个算法，用于测试数组中的任何元素是否在数组的其他位置重复出现。第一个元素必须与数组中的每个其他元素进行比较。第二个元素必须与除第一个元素外的每个其他元素进行比较（它已经与第一个元素比较过了）。第三个元素必须与除前两个元素外的每个其他元素进行比较。最终，该算法将进行 (n − 1) + (n − 2) + ... + 2 + 1 或 n²/2 − n/2 次比较。随着 n 增加，n² 项占主导地位，n 项变得无关紧要。同样，大 O 表示法突出 n² 项，舍去 n/2。但是，正如我们很快将看到的，常数因子在大 O 表示法中被省略。


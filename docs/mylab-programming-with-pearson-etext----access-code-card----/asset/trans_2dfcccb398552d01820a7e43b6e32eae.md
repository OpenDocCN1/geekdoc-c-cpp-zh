

**15.16** 当你擦除包含指向动态分配对象的指针的容器元素时会发生什么？
**15.17** 描述 multiset 有序关联容器。
**15.18** multimap 有序关联容器如何用于信用卡交易处理系统？
**15.19** 编写一条语句，创建并初始化一个包含三个键值对的 string 和 int 的 multimap。
**15.20** 解释栈的 push、pop 和 top 操作。
**15.21** 解释队列的 push、pop、front 和 back 操作。
**15.22** 向 priority_queue 插入一项与向几乎任何其他容器插入一项有何不同？

## 编程练习

**15.23** **（回文）** 编写一个函数模板 palindrome，它接受一个 vector 参数，并根据该 vector 是否正向和反向读取相同返回 true 或 false（例如，包含 1、2、3、2、1 的 vector 是回文，但包含 1、2、3、4 的 vector 不是）。

**15.24** **（带 bitset 的埃拉托斯特尼筛法）** 本练习重新探讨了我们在练习 7.27 中讨论过的用于查找质数的埃拉托斯特尼筛法。使用 bitset 实现该算法。你的程序应显示 2 到 1023 之间的所有质数，然后允许用户输入一个数字来确定该数字是否为质数。

**15.25** **（埃拉托斯特尼筛法）** 修改练习 15.24（埃拉托斯特尼筛法），使得如果用户输入的数字不是质数，程序会显示该数字的质因数。请记住，质数的因数只有 1 和它本身。每个非质数都有唯一的质因数分解。例如，54 的因数是 2、3、3 和 3。将这些值相乘，结果为 54。对于数字 54，质因数输出应为 2 和 3。

**15.26** **（质因数）** 修改练习 15.25，使得如果用户输入的数字不是质数，程序会显示该数字的质因数以及每个质因数在唯一质因数分解中出现的次数。例如，数字 54 的输出应为
The unique prime factorization of 54 is: 2 * 3 * 3 * 3

## 推荐阅读

Abrahams, D., and A. Gurtovoy. C++ 模板元编程：来自 Boost 及更远的概念、工具和技术. Boston: Addison-Wesley Professional, 2004.
Ammeraal, L. 面向 C++ 程序员的 STL. New York: John Wiley & Sons, 1997.
Austern, M. H. 泛型 C++ 编程与 STL：使用和扩展 C++ 标准模板库. Boston: Addison-Wesley, 2000.
Becker, P. C++ 标准库扩展：教程与参考. Boston: Addison-Wesley Professional, 2006.
Glass, G., and B. Schuchert. STL <入门>. Upper Saddle River, NJ: Prentice Hall PTR, 1995.
Heller, S., and Chrysalis Software Corp. C++ 对话：使用 C++ 标准库进行编程. New York, Prentice Hall PTR, 2002.
Josuttis, N. C++ 标准库：教程与参考（第 2 版）. Boston: Addison-Wesley Professional, 2012.
Josuttis, N. C++ 标准库：教程与手册. Boston: Addison-Wesley, 2000.
Karlsson, B. 超越 C++ 标准库：Boost 简介. Boston: Addison-Wesley Professional, 2005.
Koenig, A., and B. Moo. C++ 思考. Boston: Addison-Wesley, 1997.
Lippman, S., J. Lajoie, and B. Moo. C++ Primer（第 5 版）. Boston: Addison-Wesley Professional, 2012.
Meyers, S. Effective STL：改进标准模板库使用的 50 种具体方法. Boston: Addison-Wesley, 2001.
Musser, D. R., G. Derge and A. Saini. STL 教程与参考指南：使用标准模板库进行 C++ 编程，第 2 版. Boston: Addison-Wesley, 2010.
Musser, D. R., and A. A. Stepanov. “面向算法的通用库，” Software Practice and Experience, Vol. 24, No. 7, July 1994.
Nelson, M. C++ 程序员标准模板库指南. Foster City, CA: Programmer’s Press, 1995.
Pohl, I. C++ 浓缩：简明 ANSI/ISO 参考与风格指南. Boston: Addison-Wesley, 1997.
Reese, G. C++ 标准库实用技巧. Hingham, MA: Charles River Media, 2005.
Robson, R. 使用 STL：C++ 标准模板库，第 2 版. New York: Springer, 2000.
Schildt, H. 从零开始学 STL 编程，第 3 版. New York: McGraw-Hill Osborne Media, 2003.
Schildt, H. 从零开始学 STL 编程. New York: Osborne McGraw-Hill, 1999.
Stepanov, A., and M. Lee. “标准模板库，” Internet Distribution 31 October 1995 <www.cs.rpi.edu/~musser/doc.ps>.
Stroustrup, B. “C++11——新的 ISO C++ 标准” <www.stroustrup.com/C++11FAQ.html>.
Stroustrup, B. “使 vector 适合标准，” The C++ Report, October 1994.
Stroustrup, B. C++ 的设计与演化. Boston: Addison-Wesley, 1994.
Stroustrup, B. C++ 程序设计语言，第 4 版. Boston: Addison-Wesley Professional, 2013.
Stroustrup, B. C++ 程序设计语言，第 3 版. Boston: Addison-Wesley, 2000.
Vandevoorde, D., and N. Josuttis. C++ 模板：完全指南. Boston: Addison-Wesley, 2003.
Vliet, M. J. “标准模板库简介，” The C++ Report, Vol. 6, No. 8, October 1994.
Wilson, M. 扩展 STL，第 I 卷：集合与迭代器. Boston: Addison-Wesley, 2007.

> 历史学家是逆向的先知。
> —弗里德里希·冯·施莱格尔

> 尝试终点，永远不要怀疑。没有什么是搜索找不到的。
> —罗伯特·赫里克

## 学习目标

在本章中，你将：

- 使用标准库的几十种算法中的许多种进行编程。
- 将迭代器与算法结合使用，以访问和操作标准库容器的元素。
- 将函数指针、函数对象和 lambda 表达式传递给标准库算法。

![](img/0310f3cd20c160f0738f75124d000f05_725_0.png)

| 16.1 简介 | 16.3.7 swap, iter_swap and swap_ranges |
| 16.2 最小迭代器要求 | 16.3.8 copy_backward, merge, unique and reverse |
| 16.3 算法 | 16.3.9 inplace_merge, unique_copy and reverse_copy |
| 16.3.1 fill, fill_n, generate and generate_n | 16.3.10 集合操作 |
| 16.3.2 equal, mismatch and lexicographical_compare | 16.3.11 集合操作：upper_bound and equal_range |
| 16.3.3 remove, remove_if, remove_copy and remove_copy_if | 16.3.12 堆排序 |
| 16.3.4 replace, replace_if, replace_copy and replace_copy_if | 16.3.13 min, max, minmax and minmax_element |
| 16.3.5 数学算法 | 16.4 函数对象 |
| 16.3.6 基本搜索和排序算法 | 16.5 Lambda 表达式 |
| 16.6 标准库算法摘要 | |
| 16.7 总结 | |

摘要 | 自测练习 | 自测练习答案 | 练习

## 16.1 简介

本章继续讨论标准库的容器、迭代器和算法，重点介绍执行常见数据操作的算法，例如搜索、排序以及比较元素或整个容器。标准库提供了 90 多种算法，其中许多是 C++11 中的新内容。完整列表可在 C++ 标准文档的第 25 节和第 26.7 节中找到，还有各种在线参考资料可供你了解每种算法，例如 en.cppreference.com/w/cpp/algorithm。其中大多数使用迭代器来访问容器元素。如你将看到，各种算法将函数指针（指向函数代码的指针）作为参数。此类算法使用该指针来调用函数——通常以一个或两个容器元素作为参数。我们将在本章中更详细地介绍函数指针。本章后面我们将介绍函数对象的概念，它类似于函数指针，但实现为具有重载函数调用运算符（operator()）的类的对象，因此该对象可以像函数名一样使用。最后，我们将介绍 lambda 表达式——C++11 创建匿名函数对象（即没有名称的函数对象）的新简写机制。

## 16.2 最小迭代器要求

除少数例外外，标准库将算法与容器分离。这使得添加新算法变得容易得多。每个容器的重要组成部分是它支持的迭代器类型（图 15.7）。这决定了哪些算法可以应用于容器。例如，vector 和数组都支持随机访问迭代器，后者提供图 15.9 中显示的所有迭代器操作。所有标准库算法都可以作用于 vector，而那些不修改容器大小的算法也可以作用于数组。每个接受迭代器参数的标准库算法都要求这些迭代器提供最低级别的功能。例如，如果算法需要前向迭代器，则该算法可以作用于任何支持前向迭代器、双向迭代器或随机访问迭代器的容器。


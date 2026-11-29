

![](img/a731e61117de9fb6458a81831effc8ca_278_0.png)

## 技巧 21

### 向数组中添加项目

一旦你初始化了数组，通常希望向其中添加一些项目。由于这是一组项目，你需要向数组添加一个数字，以便具体选择要访问的项目。与其他语言一样，你在方括号 [i] 中追加一个数字。

- 我们已经练习过此技巧
- 此技巧不适合我们的操作
- 我们过去练习过此技巧，需要重新启动
- 我们应该实施此技巧

## 摘要

- 数组意味着集合。在 C++ 中，数组也是相似类型数据的集合。例如，int 数组只包含整数，double 数组只包含双精度浮点数，等等。
- 数组简单来说是一组由共同名称引用的相同数据类型的变量的集合。换句话说，当线性结构的元素通过连续内存位置在内存中表示时，这些线性结构称为数组。
- 基于数组的内存是一种不断发展的固态存储技术，类似于闪存，但潜在存储容量更大。
- 元素通过对数组名建立索引来访问。具体做法是在数组名后的方括号内放置元素的索引。
- 一维数组是一组具有相同数据类型和相同名称的元素。单个元素使用共同名称和元素的唯一索引来引用。
- 二维（2D）数组可以在 C++ 编程语言中通过使用两个 for 循环来创建，第一个是外层 for 循环，第二个是内层 for 循环。

### 知识检查

- 1. **以下哪项正确声明了数组？**
  - a. int array[10];
  - b. int array;
  - c. array{10};
  - d. array array[10];

- 2. **包含 9 个元素的数组中，最后一个元素的索引号是多少？**
  - a. 9
  - b. 8
  - c. 0
  - d. 程序员定义

- 3. **什么是数组？**
  - a. 数组是连续内存位置中同一类型的一系列元素
  - b. 数组是一系列元素
  - c. 数组是放置在非连续内存位置中的同一类型的一系列元素
  - d. 以上皆非

- 4. 以下哪项访问数组中存储的第七个元素？
  - a. array[6];
  - b. array[7];
  - c. array(7);
  - d. array;

- 5. 以下哪项给出数组中第一个元素的内存地址？
  - a. array[0];
  - b. array[1];
  - c. array(2);
  - d. array;

- 6. 此程序的输出是什么？

```
#include <stdio.h>
using namespace std;
int main()
{
    int a = 5, b = 10, c = 15;
    int arr[3] = {&a, &b, &c};
    cout << *arr[*arr[1] - 8];
    return 0;
}
```

  - a. 15
  - b. 18
  - c. 垃圾值
  - d. 编译时错误

- 7. 此程序的输出是什么？

```
#include <stdio.h>
using namespace std;
int main()
{

int array[] = {10, 20, 30};
cout << -2 [array];
return 0;
}
```

  - a. -15
  - b. -30
  - c. 编译时错误
  - d. 垃圾值

- 8. 以下哪项给出数组中第一个元素的内存地址？
  - a. array[0];
  - b. array[1];
  - c. array(2);
  - d. array;

- 9. 初始化数组的正确方式是什么？
  - a. int num[6] = { 2, 4, 12, 5, 45, 5 };
  - b. int n {} = { 2, 4, 12, 5, 45, 5 };
  - c. int n[6] = { 2, 4, 12 };
  - d. int n(6) = { 2, 4, 12, 5, 45, 5 };

- 10. 数组元素始终存储在 ______ 内存位置中。
  - a. 顺序
  - b. 随机
  - c. 顺序和随机
  - d. 以上都不是

## 复习问题

- 1. 你如何理解数组？解释其类型。
- 2. 描述 int a[5]; 和 a[4] 的含义差异。在这两种情况下，[5] 和 [4] 分别是什么意思？

- 3. 编写一个 C++ 程序来查找数组中最大和最小的元素。

- 4. 编写一个 C++ 程序来计算一维整数数组的和与平均值。

- 5. 假设 X、Y、Z 分别是大小为 M、N 和 M+N 的整数数组。数组 X 和 Y 中的数字分别按降序排列。编写一个 C++ 用户定义函数，通过按降序合并数组 X 和 Y 来生成第三个数组 Z。

## 检查你的结果

- 1. (a) 2. (b) 3. (a) 4. (a) 5. (d)
- 6. (d) 7. (b) 8. (d) 9. (a) 10. (a)

## 参考文献

1. Acquisti C, Poste G, Curtiss D, Kumar S: 零聚体：真的与自然选择有关吗？. PLoS ONE. 2007, 2 (10): e1022-10.1371/journal.pone.0001022.
2. Adams PD, Afonine PV, Bunkoczi G, Chen VB, Davis IW, Echols N, Headd JJ, Hung LW, Kapral GJ, Grosse-Kunstleve RW, 等: PHENIX：基于 Python 的宏观分子结构求解综合系统. Acta Crystallogr D. 2010, 66: 213-221.
3. Backus JW, Beeber RJ, Best S, Goldberg R, Haibt LM, Herrick HL, Nelson RA, Sayre D, Sheridan PB, Stern H, 等: FORTRAN 自动编码系统. 在《西部联合计算机会议论文集》中. 1957, 洛杉矶, 加利福尼亚, 188-198.
4. Belazzougui D, Cunial F, Kärkkäinen J, Mäkinen V: 双向 Burrows-Wheeler 变换的多功能简洁表示. ESA, 计算机科学讲义第 8125 卷. 编辑: Bodlaender H, Italiano GF. 2013, Springer, 索菲亚安提波利斯, 法国, 133-144.
5. Boost C++ 库. [http://boost.org/]
6. Chairungsee S, Crochemore M: 使用最小缺失词构建系统发育树. Theor Comput Sci. 2012, 450 (0): 109-116. 10.1016/j.tcs.2012.04.031.
7. 协作计算项目 N: 第 4 号: CCP4 套件——蛋白质晶体学程序. Acta Crystallogr D. 1994, 50: 760-763. 10.1107/S0907444994003112.
8. Crochemore M, Mignosi F, Restivo A: 自动机与禁忌词. Inform Process Lett. 1998, 67: 111-117. 10.1016/S0020-0190(98)00104-5.
9. David Sayre 获得第八届 Ewald 奖. [http://www.iucr.org/iucr-top/ewald08.html/8th-ewald-prize]
10. Domazet-Lošo M, Haubold B: 基因组间成对距离的高效估计. Bioinformatics. 2009, 25 (24): 3221-3227. 10.1093/bioinformatics/btp590.
11. F2CPP: 将 Fortran 77 转换为 C++ 代码的 Python 脚本. [http://sourceforge.net/projects/f2cpp/]
12. Feldman SI, Gay DM, Maimone MW, Schryer NL: Fortran 到 C 转换器. AT&T 贝尔实验室技术报告. 1990
13. Fici G: 最小禁忌词及其应用. 博士论文. 马恩拉瓦莱大学; 2006.
14. Fischer J: 诱导 LCP 数组. 算法与数据结构 - 第 12 届国际研讨会, 计算机科学讲义第 6844 卷. 编辑: Dehne F, Iacono J, Sack Jr. 2011, Springer, 纽约, 纽约, 美国, 374-385.
15. Garcia SP, Pinho AJ, Rodrigues JM, Bastos CA, Ferreira PJ: 原核和真核基因组中的最小缺失词. PLoS ONE. 2011, 6 (1): e16065-10.1371/journal.pone.0016065.
16. Garcia SP, Pinho AJ: 四个人类基因组组装中的最小缺失词. PLoS ONE. 2011, 6 (12): e29344-10.1371/journal.pone.0029344.
17. Grosse-Kunstleve RW, Sauter NK, Moriarty NW, Adams PD: 计算晶体学工具箱: 可重用软件框架中的晶体学算法. J Appl Crystallog. 2002; 35: 126-136. 10.1107/S0021889801017824.
18. Grosse-Kunstleve RW, Werlowiger TC, Adams PD: 将大型 Fortran-77 程序转换为 C++ 的经验. IUCr 晶体学计算委员会通讯. 2009, 10: 75-84.
19. Hampikian G, Andersen T: 缺失序列: 零聚体和素数. 太平洋生物计算研讨会. 编辑: Altman RB, Dunker AK, Hunter L, Murray T, Klein TE. 2007, World Scientific, 毛伊岛, 夏威夷, 美国, 355-366.
20. Haubold B, Pierstorff N, Möller F, Wiehe T: 使用最短唯一子串进行无比对基因组比较. BMC Bioinformatics. 2005, 6: 123. 10.1186/1471-2105-6-123.
21. Herold J, Kurtz S, Giegerich R: 基因组序列中缺失词的高效计算. BMC Bioinformatics. 2008, 9: 1-9. 10.1186/1471-2105-9-167.
22. LAPACK: 高性能计算机可移植线性代数库. [http://www.netlib.org/lapack/]
23. Leslie AGW, Brick P, Wonacott A: MOSFLM 软件包用于处理胶片和成像板数据的最近更改. Daresbury Lab Inf Q Protein Crystallogr. 1986, 18: 33-39.
24. Leslie AGW: 宏观分子衍射数据的积分. Acta Crystallogr D. 2006, 62: 48-57. 10.1107/S0907444905039107.
25. Manber U, Myers EW: 后缀数组: 在线字符串搜索的新方法. SIAM J Comput. 1993, 22 (5): 935-948. 10.1137/0222058.
26. Mignosi F, Restivo A, Sciortino M: 单词与禁忌因子. Theor Comput Sci. 2000, 273 (1–2): 99-117. 10.1016/S0304-3975(00)00436-9.
27. Nong G, Zhang S, Chan WH: 基于近乎纯诱导排序的线性后缀数组构建. 2009 年数据压缩会议论文集, DCC ’09, 2009, IEEE 计算机学会, 华盛顿特区, 美国, 193-202.
28. Pinho AJ, Ferreira PJSG, Garcia SP: 关于查找最小缺失词. BMC Bioinformatics. 2009, 10: 137. [http://dx.doi.org/10.1186/1471-2105-10-137]
29. Powell H: MOSFLM 中的 Rossmann 傅里叶自动索引算法. Acta Crystallographica Section D. 1999, 55: 1690-1695. 10.1107/S0907444999009506.
30. 编程语言 — C++. 1998, 国际标准化组织, 卷. ISO 14882:1998
31. 编程语言—FORTRAN: 书籍 编程语言—FORTRAN, 1980, 城市: 国际标准化组织, 卷. ISO 1539:1980
32. Python 编程语言. [http://python.org/]
33. Sauter NK, Grosse-Kunstleve RW, Adams PD: 自动数据的稳健索引


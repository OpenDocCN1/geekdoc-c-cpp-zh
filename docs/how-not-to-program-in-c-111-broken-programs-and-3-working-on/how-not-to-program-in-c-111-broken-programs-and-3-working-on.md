# C++ 编程错误指南：111 个错误程序与 3 个可用程序，或 2 + 2 为何等于 5986？ @Team LiB








## 封底

在这些有错误的程序中找出 Bug，成为更好的程序员。基于现实世界错误，这些谜题从简单（一个错误字符）到令人费解（多线程错误）不等。与作者较量，在尝试修复有错误的程序时磨练你的语言技能。沿途有线索提供帮助，书末提供答案。

## 关于作者

Steve Oualline 是一名拥有 35 年编程经验的程序员。他是许多畅销计算机书籍的作者，包括《实用 C 编程》和《实用 C++ 编程》（O'Reilly）。

## 献词

此书献给我的 Chi，没有她的灵感，本书便不会写成。

本书绝对不是献给我的妻子 Karen，因为我妻子不叫 Karen，我从未有过名叫 Karen 的妻子，也不知道 Karen 是谁。

## 引言

疼痛是一种极好的学习工具。这是大自然在说：“别那样做！”如果你是程序员，你一定尝过痛苦的滋味。它通常发生在凌晨 2 点左右，那时你终于找到了那个折磨你两周的最后一个 bug。

本书充满了有 bug 的程序。这让你能从他人的不幸中吸取教训。书中包含我发现的 bug、我朋友和其他程序员发现的 bug。每个程序都是一次学习经历。

此处展示的程序设计得尽可能接近现实世界中的程序。每个程序都试图完成一个简单任务或实现一个简单的 C++ 语言特性。坏消息是它们无法运行。好消息是每个程序都相对简短，因此你不必在 75 万行代码的程序中艰难寻找问题。

有些人认为，借助当今的新编译器技术，编译器可以捕获大多数这类错误。不幸的是，有很多错误是编译器捕获不到的。

打个比方，拼写检查器本应消除拼写错误。但你能在这单词中发现拼写错误吗：CAT [1]？Smelling cockers or a god think because other side this block would be fuel of arrows。（嘿，它通过了拼写检查。）

那么，享受找错的乐趣吧。如果遇到麻烦，我们提供了一些提示来帮助你（当然，也有一些完全没用的提示）。书后也有答案。

这与现实生活形成对比，现实中没有提示，答案也不在书后。

本书献给我的妻子，黄翠梅（Chi Mui Wong）。如果她没有修读 CS101 并发现自己不适合当程序员，这本书就不会存在（尽管本书中第一个出错的 "Hello World" 应归咎于她的老师）。

但真正的献词是献给所有那些日复一日、与复杂、充满 bug、糟糕透顶的代码打交道并不得不理清头绪的程序员们。祝你好运，玩得开心。

[1] 这个词是 "DOG"。

# 第一部分：程序

## 章节列表

- 第 1 章：起初
- 第 2 章：开局失误
- 第 3 章：一个字符的奇迹
- 第 4 章：日常问题
- 第 5 章：C 代码，C 代码崩溃
- 第 6 章：过早崩溃
- 第 7 章：没品的类
- 第 8 章：专家的困惑
- 第 9 章：通往地狱的移植
- 第 10 章：少数可运行的程序
- 第 11 章：多线程、嵌入式——令人生畏
- 第二部分：提示
- 第三部分：答案

## 第 1 章：起初

### 概述

起初，有 ENIAC Mark I。有一天，一名操作员碰巧注意到机器出现故障，并将问题追溯到一只飞进机器并被继电器触点打死的飞蛾。

她移除了飞蛾，把它贴在日志本上，并做了一个标注：“系统中发现了一只 bug。”于是，第一个计算机 bug 诞生了。[1]

我接触计算机 bug 是在很久以后。11 岁时我写了第一个程序。它只有一条汇编语言指令。程序把 2 + 2 相加。结果是 2。程序只有一条指令，但里面仍然有一个 bug。

本章包含几个“第一次”：我第一次熬夜到凌晨 2 点定位 bug（程序 3）、我主持的第一次 C 语言编程测试中的第一道题（程序 2），当然，还有任何编程书籍中的第一个程序，“Hello World。”

在 ATM 出现之前，你必须去银行手动存款。通常你会使用支票簿后面预印好的存款单之一。这些存款单底部用磁性墨水印有你的账号。

如果存款单用完了，银行会给你一张。它底部没有印写号码，因此当银行的自动设备处理它时，机器会将其退回，由职员手动输入账号。

一个歹徒印制了他自己的“通用”存款单版本。它看起来和普通的“通用”存款单一样，只是歹徒的账号用磁性墨水印在了底部。

然后他去银行，把这些存款单放入存放“通用”存款单的托盘中。

诈骗是这样进行的：一位顾客进入银行存款，拿到了一张被篡改的存款单。他填写并存款。由于存款单包含一个账号，计算机自动处理了它，并将款项存入底部写明的账户。存款单上手写的账号被忽略了。换句话说，我们的歹徒正在劫持存款。

负责此案的一名侦探感到困惑。存款在消失，没人知道怎么回事。他将范围缩小到在银行进行的存款。他决定尝试进行大量存款，看看会发生什么。由于他用的是自己的钱，存款金额必须非常小。非常非常小。事实上，每笔都是 6 美分。

侦探花了一周时间进行存款。他会去银行，填写一张存款单，排队，存入 6 美分，填写一张新单，排队，存入 6 美分，以此类推。职员们觉得他疯了。有一天，他的一笔存款消失了。于是他让银行检查记录，看当天是否有其他人也存了 6 美分。有人存了，歹徒被抓住了。

[1] 虽然人们认为这是“bug”一词首次与计算机联系使用，但事实并非如此。“bug”一词在此之前早已存在，用来描述各种机械故障。但为什么要让真相破坏一个好故事呢？

### 程序 1：Hello World

“Hello World”似乎是几乎每本编程书中的第一个程序，本书也不例外。但这个程序是坏的。

怎么可能把像“Hello World”这样简单的东西弄坏呢？看看吧：

```
1 /********************************************************************************
2 * The "Standard" hello world program. *
3 *********************************************************************************/
4 #include <iostream>
5
6 void main(void)
7 {
8     std::cout << "Hello world!\n";
9 }
```

(下一条提示 228。答案 6。)

用户：我今天无法登录系统。调制解调器无法连接。

助手：看看你的调制解调器，告诉我哪些灯亮着。

用户：我做不到。

助手：嗯，除非你能描述发生了什么，否则我无法帮你解决问题。你难道不能看看调制解调器并告诉我状态吗？

用户：不，我做不到。

助手：为什么？

用户：调制解调器在地下室。

助手：那你为什么不能下去看看呢？

用户：你在开玩笑吗？那里有六英尺深的水！

助手：电脑在水下无法工作。

用户（惊讶）：真的吗？

### 程序 2：老师的问题

我曾经教过 C 语言编程。这是我出过的第一次测试中的第一道题。

思路很简单：我想看看学生是否知道自动变量：

```
16 int i = 0;
```

和静态变量：

```
26 static int i = 0;
```

然而，考试后我不得不做一个令人尴尬的承认：如果我自己参加这次考试，我会答错这道题。所以我不得不当着所有人的面告诉他们：“第 1 题有两种拿满分的方法。第一种是给出正确答案；另一种是给出我认为正确的答案。”

那么正确答案是什么？

```
1 /********************************************************************
2 * Test question:
3 * What does the following program print? *
4 *
5 * Note: The question is designed to tell if *
6 * the student knows the difference between *
7 * automatic and static variables.
8 *********************************************************************/
9 #include <stdio.h>
10 /********************************************************************
11 * first -- Demonstration of automatic *
12 * variables.
13 *********************************************************************/
14 int first(void)
15 {
16 int i = 0; // Demonstration variable
17
18 return (i++);
19 }
```



20 /******************************************************************
21 * second -- Demonstration of a static
22 * variable.
23 *
24 ********************************************************************/
25 int second(void)
26 {
27 static int i = 0; // Demonstration variable
28
29 return (i++);
30 }
31
32 int main()
33 {
34 int counter; // Call counter
35
36 for (counter = 0; counter < 3; counter++)
37 printf("First %d\n", first());
38
39 for (counter = 0; counter < 3; counter++)
40 printf("Second %d\n", second());
41
42 return (0);

（下一提示 139。答案 102。）

一家教会刚买了第一台电脑，员工们正在学习如何使用它。教会秘书决定设置一份用于葬礼服务的模板信函。在需要填写人名的地方，她填入了词语 "<姓名>"。当发生葬礼时，她会将这个词改为逝者的真实姓名。

一天，有两场葬礼，第一场是为一位名叫 Mary 的女士举行，随后是另一场为名叫 Edna 的人举行。于是秘书使用全局替换将 "<姓名>" 改为 "Mary"。到目前为止一切顺利。接着，她通过将单词 "Mary" 改为 "Edna" 生成了第二场葬礼的服务文稿。这是一个错误。

想象一下，当牧师开始阅读包含使徒信经的部分，却看到“生于童贞女 Edna”时，会有多么惊讶。

### 程序 3：清晨的惊喜

这个程序是我大学时一个朋友写的，那时我们都在上大学。作业要求是编写一个矩阵乘法子程序。但是，该函数本身必须用汇编语言编写。为了让它运行得尽可能快，他使用了我设计的一种算法，该算法对矩阵进行了向量化。

为了测试系统，他在 SAIL [2] 中编写了一个简短的测试函数。当我们测试程序时，得到了错误的答案。我们两人从晚上 8:00 到次日凌晨 2:00，逐行检查了那段代码。当我们最终找到错误时，我们都忍不住大笑起来，因为这是一个如此愚蠢的错误。

下面的程序是那段著名代码的简化版本。它完全用一种语言（C）编写，并使用了一个更简单的乘法算法。但原始错误仍然存在。这是怎么回事？

```
1 /***************************************************************
2 * matrix-test -- Test matrix multiply *
3 ***************************************************************/
4 #include <stdio.h>

6 /***************************************************************
7 * matrix_multiply -- Multiply two matrixes *
8 ***************************************************************/
9 static void matrix_multiply(
10   int result[3][3], /* The result */
11   int matrix1[3][3], /* One multiplicand */
12   int matrix2[3][3] /* The other multiplicand */
13 )
14 {
15   /* Index into the elements of the matrix */
16   int row, col, element;

18   for(row = 0; row < 3; ++row)
19   {
20     for(col = 0; col < 3; ++col)
21     {
22       result[row][col] = 0;
23       for(element = 0; element < 3; ++element)
24       {
25         result[row][col] +=
26             matrix1[row][element] *
27             matrix2[element][col];
28       }
29     }
30   }
31 }
/******************************************************************/
* matrix_print -- Output the matrix *
*******************************************************************/
static void matrix_print(
int matrix[3][3] /* The Matrix to print */
)
{
int row, col; /* Index into the matrix */
for (row = 0; row < 3; ++row)
{
for (col = 0; col < 3; ++col)
{
printf("%o\t", matrix[row][col]);
}
printf("\n");
}
}
}
int main(void)
{
/* One matrix for multiplication */
int matrix_a[3][3] = {
{45, 82, 26},
{32, 11, 13},
{89, 81, 25}
};
/* Another matrix for multiplication */
int matrix_b[3][3] = {
{32, 43, 50},
{33, 40, 52},
{20, 12, 32}
};
/* Place to put result */
int result[3][3];
matrix_multiply(result, matrix_a, matrix_b);
matrix_print(result);
}
```

```
73       return (0);
74     }
```

（下一提示 34。答案 53。）

[2]SAIL 是一种用于 PDP-10 的旧系统编程语言。
调试器被称为 BAIL。
后来创建了该语言的一个与机器无关的版本，称为 MAIN SAIL。
它比 C 早出现几年。

## 第 2 章：开局失误

我们都曾是初学者程序员。那时，我们会花好几个小时才能让最简单的程序编译通过。但我们年轻愚蠢，犯了很多愚蠢的错误。现在我们是专业程序员，不会再犯低级错误了。我们会犯一些“高明”的错误（但我们称之为“专业错误”）。

本章介绍了一些程序，旨在让你想起早期的编程错误，从而让你重温那些你宁愿忘记的经历。

### 程序 4：典型的初学者问题

一个经典的数学问题是将 1 到 100 的数字相加。但这个程序似乎得出了错误的答案：

```
1 /******************************************************************
2  * A program to sum the numbers from 1 to 100                     *
3  * using a brute force algorithm.                                 *
4  ******************************************************************/
5 #include <iostream>
 
7 int main()
8 {
9     int sum;   // The running sum
10    int count; // The current number
 
12    for (count = 1; count <= 100; ++count)
13        sum += count;
 
15    std::cout <<
16        "The Sum of the numbers " <<
17        "between 1 and 100 is " <<
18        sum << '\n';
19    return (0);
20 }
```

（下一提示 116。答案 51。）

一家电子组装公司遇到了盗窃问题。成千上万的电子零件不翼而飞。公司采取了许多新的安全措施，但短缺问题依然存在。所有的零件都去哪里了？

最后，一名清洁工解开了这个谜团。他在屋顶椽子上换灯泡时，发现了三个鸟巢。鸟儿从车间地板上取走了零件，并用它们筑巢。估计每个鸟巢价值 10,000 美元。

### 程序 5：最初的错误

每个初学者程序员一开始都要学习简单的表达式以及如何打印它们。但下面的程序有点太简单了。问题出在哪里？

```
1 /********************************************************************
2 * A program to answer the question of a five *
3 * year old: *
4 * "What is 2 + 2?" *
5 *********************************************************************/
6 #include <iostream>
7
8 int main()
9 {
10 int result; // Result of the addition
11
12 result = 2+2;
13 std::cout << "The answer is " << result;
14 return (0);
15 }
```

（下一提示 251。答案 43。）

一位聪明的程序员想出了一种抢银行的方法。他从每个存款人那里偷了大约 1/2¢。当银行计算复利时，结果不总是整数。例如，利息可能是 3.2¢ 和 8.6¢。银行通常会对这个数字进行四舍五入，所以 3.2 变成 3，8.6 变成 9。结果是，大约一半的时间数字会被进位，另一半时间会被舍去。所以一切大致上都平衡了。

一个不法程序员将算法改为始终截断。因此 3.2 变成 3，8.6 变成 8。这留下了许多零头分在账户中。程序员收集了这些零头，并将它们加到账户列表中最后一个名字上。因为他以 ZZYMOCK 的名义开设了一个账户，所以那个账户是他的。

这个小偷非常聪明。他从每个人那里偷了不到一分钱。而且没有人注意到。毕竟，有多少人会检查利息直到最后一位小数？有多少人甚至会检查他们的利息？

但这个家伙还是被抓了。似乎 ZZYSKI 开设了一个账户。现在他的名字在列表中排在最后。当他收到第一份对账单时，他非常惊讶地发现，一个 200 美元的账户竟然有 38,238.83 美元的利息。





### 程序 6：我得有我的空间

这是某人学习编程第一周写的一个简短的体验式程序。它旨在打印一个简单的答案。但事情并不完全顺利。

```
1 /********************************************************************
2 * Double a number. *
3 ********************************************************************/
4 #include <iostream>
5 
6 int main(void)
7 {
8 int number; // A number to double
9 
10 std::cout << "Enter a number:";
11 std::cin >> number;
12 
13 std::cout << "Twice" << number << "is" <<
14 (number * 2) << '\n';
15 return (0);
16 }
```

(下一提示 247。答案 23。)

我教过一段时间编程。那时，我对教学不太了解，很难判断该给班级布置多少作业。有一次，因为我的作业太难，被沃斯堡警察拦下。这是真实的故事。

我正在沃斯堡的街道上开车，在红灯处停下。一辆警车停在我旁边。我看了看警官。他看了我一会儿，然后示意我把车窗摇下。我承认我有点担心。毕竟，我开着一辆未经修复的58年款雪佛兰，消音器已经掉了三次了。

我按指示摇下车窗，他探过身来对我喊道：“史蒂夫，你这周的作业太难了。”

这时我才知道，我的一个学生在沃斯堡警察局工作。不用说，我给了全班额外一周时间交作业。

### 程序 7：歪歪的正方形

这是一个用于计算并打印1到5的数字平方的简短程序。它足够简单，那问题出在哪里？

```
1 /********************************************************************
2 * squares -- Print the squares of the numbers *
3 * from 1 to 5. *
4 *********************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9     // An array for the squares
10    int array[5];
11
12    int i;          // Index into the array
13
14    for (i = 1; i <= 5; ++i) {
15        array[i] = i*i;
16    }
17
18    for (i = 1; i <= 5; ++i) {
19        std::cout << i << " squared is " <<
20            array[i] << '\n';
21    }
22    return (0);
23 }
```

(下一提示 103。答案 90。)

在一家美国公司的计算机房附近发现：

### ACHTUNG! ALLES LOOKENSPEEPERS!

这台计算机不得用手指戳弄和乱抓。很容易抓住弹簧件，吹熔保险丝和弹出软木塞，伴随着尖锐的火花。不适合笨蛋操作。围观的游客必须把手插在口袋里；放松并观看闪烁的灯光。

### 程序 8：疯狂字符

初学者程序员决定研究如何在char变量中使用if语句。下面的程序简单、显而易见，而且错了！

```
1 /******************************
2 * Check the flag. *
3 ********************************/
4 #include <iostream>
5
6 int main()
7 {
8 char ch; // The flag
9
10 ch = 0xFF; // Set the flag
11
12 // Check the flag
13 if (ch == 0xFF)
14 std::cout << "Success\n";
15 else
16 std::cout << "Fails\n";
17
18 return (0);
19 }
```

(下一提示 131。答案 8。)

在一家德国公司的计算机房附近发现：

### 注意

本房间配备特殊电子设备。只有专家才允许用手指抓取和按下计算机上的按钮！所以所有“左撇子”请远离，不要打扰这里工作的智能。否则你会被扔出去并踢到别处！另外：请保持安静，只惊讶地观看闪烁的灯光。

### 程序 9：无注释

这个程序计算三角形的面积。公式很简单，程序也很简单，一切看起来都正常。但这段代码里潜伏着一个惊喜：

```
1 /*********************************************************************
2 * triangle -- Compute the area of a triangle *
3 **********************************************************************/
4 #include <iostream>
5 int main()
6 {
7 int base = 0; /* Base of the triangle */
8 int height = 0; /* Height of the triangle */
9
10 base = 5; /* Set the base of the triangle */
11 height = 2; /* Set the height */
12
13 // Area of the triangle
14 int area = (base * height) / 2;
15
16 std::cout << "The area is " <<
17 area << std::endl;
18 return (0);
19 }
```

(下一提示 41。答案 62。)

一名系统管理员在网络路由器上遇到了很多麻烦。显示屏上出现了诸如“E6”和“B2”之类的奇怪错误代码。于是他打电话给制造商，转接到了现场服务。

Sysadmin: "你能告诉我错误代码E6是什么意思吗？"

Technician: "通信线路6短路了。"

Sysadmin: "这在哪里有文档？"

Technician: "在技术参考手册中。"

Sysadmin: "我们这里出了很多问题，你能传真给我一份那本手册的副本吗？"

Technician (不情愿地): "嗯。好吧。但这是我唯一的一份，所以你必须答应传真给我退回来。"

### 程序 10：不那么美妙的除法

这是一个简单的程序，旨在找出浮点数使用了多少位有效数字。想法很简单：选一个好的循环小数，比如1/3（0.333333），打印它，看看能得到多少位数字。

然而，结果让这位程序员感到困惑。他知道电脑不可能那么笨。那到底发生了什么？

```
1 /******************************
2 * divide -- Program to figure out how many *
3 * digits are printed in floating point *
4 * by print 1/3 or 0.333333. *
5 *******************************/
6 #include <iostream>
7
8 int main()
9 {
10 float result; // Result of the divide
11
12 result = 1/3; // Assign result something
13
14 std::cout << "Result is " << result << '\n';
15 return (0);
16 }
```

(下一提示 292。答案 27。)

某气象服务计算机要求气象学家以英寸输入降雨量。这些人习惯了处理英寸的百分之一，所以当你问他们今天下了多少雨时，他们会说“50”，意思是50/100英寸，即半英寸。

然而，要在计算机中输入这个数值，你必须输入“0.50”。有一个人忘了这一点，把当天的降雨量输入为“50”。50英寸是大量的雨水。大量的雨水。不过，计算机发现了这个错误，并发出了一条适当的消息：

建造一艘方舟。两两收集动物。. . .

### 程序 11：两个文件太多了

这是另一种搞“Hello World”并搞砸的方法。发生了什么？

### sub.cpp

```
// The string to print
char str[] = "Hello World!\n";
```

### main.cpp

```
/**********************************************************************
 * print string -- Print a simple string.                              *
 **********************************************************************/
#include <iostream>
extern char *str;         // The string to print
int main()
{
    std::cout << str << std::endl;
    return (0);
}
```

(下一提示 269。答案 7。)

我认识的一位程序员想出了一个永远不收到停车罚单的办法。他个性化车牌的三个选择是1) OOOOOO，2) OOOOOO，和3) l11111。他觉得，如果警察发现了这辆车，字母“O”和数字“0”长得太像，几乎不可能正确抄下车牌号。

不幸的是，他的计划没有成功。发放车牌的DMV职员搞混了，他最终得到的车牌上写着“OOOOOOO”。

### 程序 12：快点再等待

这个程序所基于的代码是很久以前我在一家公司工作时，由一位高级系统程序员编写的。

它旨在通过串行线路发送数据。虽然串行线路能够每秒传输960个字符，但我们很幸运能达到每秒300个字符。

为什么？

```
1 /***********************************************************************
2  * send_file -- Send a file to a remote link *
3  * (Stripped down for this example.) *
4 ************************************************************************/
5 #include <iostream>
6 #include <fstream>
7 #include <stdlib.h>
8
9 // Size of a block
10 const int BLOCK_SIZE = 256;
11
12 /***********************************************************************
13  * send_block -- Send a block to the output port *
14 ************************************************************************/
15 void send_block(
16     std::istream &in_file, // The file to read
17     std::ostream &serial_out // The file to write
18 )
19 {
20     int i; // Character counter
21
22     for (i = 0; i < BLOCK_SIZE; ++i) {
23         int ch; // Character to copy
24
25         ch = in_file.get();
26         serial_out.put(ch);
27         serial_out.flush();
28     }
29 }
30
31 int main()
32 {
33     // The input file
```



```cpp
std::ifstream in_file("file.in");
// The output device (faked)
std::ofstream out_file("/dev/null");
if (in_file.bad())
{
    std::cerr <<
    "Error: Unable to open input file\n";
    exit (8);
}
if (out_file.bad())
{
    std::cerr <<
    "Error: Unable to open output file\n";
    exit (8);
}
while ( ! in_file.eof())
{
    // The original program output
    // a block header here
    send_block(in_file, out_file);
    // The original program output a block
    // trailer here. It also checked for
    // a response and resent the block
    // on error
}
return (0);
}
```

(下一提示 183. 答案 65.)

一位系统管理员养成了这样的习惯：在实际安装升级之前至少两周就宣布升级已安装。通常，在宣布当天，会涌现一大堆抱怨，例如：“我的软件刚刚崩溃了，全都是因为你的升级。”管理员知道这不可能是升级造成的，因为他还没有真正安装。

当他实际安装升级时（他会偷偷进行），随后收到的任何抱怨可能都是合理的。

业余无线电爱好者也会用这个伎俩。他们会安装一个新的无线电塔，并让它断线几周。这样给了邻居两周时间，抱怨新天线造成的电视干扰。

### Program 13: 程序有点不靠谱

为什么这个程序对某些金额会失败？此外，这个程序除了它旨在说明的问题之外，还包含一个错误。另一个问题在哪里？

```cpp
1 /******************************************************************
2 * Billing -- Print out how much we owe *
3 * customers or they owe us. *
4 *
5 ********************************************************************/
6 #include <iostream>
7 // Number of pennies in a dollar
8 const int DOLLAR = 100;
9
10 /******************************************************************
11 * billing -- do the billing. *
12 * If the customer owes us money *
13 * -- output debt. *
14 * If we owe more than $100 *
15 * -- output credit. *
16 * Between $0 and $100 just ignore the *
17 * account. *
18 ********************************************************************/
19 int billing()
20 // Current balance (in cents)
21 const int balance
22 ) {
23 if (balance < 0)
24 if (balance < - (100*DOLLAR))
25 std::cout << "Credit " << -balance << endl;
26 else
27 std::cout << "Debt " << balance << endl;
28
29 return (0);
30 }
31
32 int main()
33 {
34 /* Test code */
35 billing(50);
36 billing(-10);
37       return (0);
38 }
```

(下一提示 44. 答案 31.)

### Program 14: 移位编程

程序员知道左移等同于乘以 2 的幂。换句话说：

- `x << 1` 与 `x * 2` 相同（2 = 2^1）
- `x << 2` 与 `x * 4` 相同（4 = 2^2）
- `x << 3` 与 `x * 8` 相同（8 = 2^3）

程序员使用这个技巧来快速执行一个简单的计算。但出了点问题：

```cpp
1 /************* ************* ************* *************
2 * Simple syntax testing. *
3 ****************************************************************/
4 #include <iostream>
5
6 int main(void)
7 {
8   int x,y;   // Two numbers
9
10  x = 1;
11
12  y = x<<2 + 1;   // x<<2 = 4 so y = 4+1 = 5
13  std::cout << "Y=" << y << std::endl;
14  return (0);
15 }
```

(下一提示 266. 答案 49.)

一名黑客接到任务，要编写一个模拟四则运算计算器的程序。任务要求程序能够执行加法、减法、乘法和除法。然而，任务没有指定数字类型，因此黑客的程序使用罗马数字（IV + III = VII）。还需要一份用户手册，但任务没有说明语言，于是程序员提供了一份详尽的手册——用拉丁语编写。

### Program 15: 无言

以下程序旨在检查一个单词是否为关键字。为什么程序无法工作？

```cpp
1 /**********************************************************************
2 * test the keyword finding function: "keyword" *
3 ************************************************************************/
4 #include <cstring>
5 #include <iostream>
6
7 /**********************************************************************
8 * keyword -- return true if a keyword found *
9 ************************************************************************/
10 bool keyword(
11 ) const char word[] // The word to look for
12
13 {
14 // A set of keywords
15 static const char *key_list[] = {
16 "bool",
17 "int",
18 "const",
19 NULL
20 };
21 int i; // Index into the list
22
23 // Look for the keyword
24 for (i = 0; key_list[i] != 0; ++i) {
25 if (std::strcmp(word, key_list[i]))
26 return (true);
27 }
28 return (false);
29 }
30
31 int main()
32 {
33 std::cout << "keyword(bool) = " <<
34 keyword("bool") << '\n';
35
36 std::cout << "keyword(sam) = " <<
37 keyword("sam") << '\n';
38 }
```

(下一提示 294. 答案 76.)

### Program 16: 慢但稳

为什么这个程序这么慢？在我的系统上，复制文件需要 1 分 34 秒，而 Linux 的 cp 命令只需不到半秒就能完成同样的操作。可以做些什么来加快程序速度？

```cpp
1 /**********************************************************************
2 * copy input file to output file. *
3 ***********************************************************************/
4 #include <iostream>
5 #include <unistd.h>
6 #include <fcntl.h>
7
8 int main() {
9 // The fd of the input file
10 int in_fd = open("file.in", O_RDONLY);
11
12 // The fd of the output file
13 int out_fd = open("file.out",
14 O_WRONLY|O_CREAT, 0666);
15
16 char ch; // Character to copy
17
18 if (in_fd < 0) {
19 std::cout <<
20 "Error could not open input file\n";
21 exit (8);
22 }
23
24 if (out_fd < 0) {
25 std::cout <<
26 "Error could not open output file\n";
27 exit (8);
28 }
29
30 while (1) {
31 if (read(in_fd, &ch, 1) != 1)
32 break;
33
34 write(out_fd, &ch, 1);
35 }
36
37 close(in_fd);
38 close(out_fd);
39 return (0);
40 }
```

(下一提示 6. 答案 96.)

## 第 3 章：单字符奇迹

本章中的程序都能正常工作，并完成它们应该做的事情——只是有一两个字符位置不对。当然，这些字符会导致真正的意外和彻底的失败。

### Program 17: 再次你好

我们又搞砸了。我们把 "Hello World" 弄坏了。哪里出了问题：

```cpp
1 #include <iostream>
2
3 int main()
4 {
5     std::cout << "Hello World!\n";
6     return (0);
7 }
```

(下一提示 172. 答案 69.)

- 真正的程序员不写 COBOL。COBOL 是给软弱的应用程序员写的。
- 真正的程序员的程序第一次绝不会运行正确。但如果把它们扔到机器上，可以在“仅仅”几个 30 小时的调试会话中打补丁使其工作。
- 真正的程序员从不朝九晚五。如果早上 9 点有真正的程序员在，那是因为他们通宵未眠。
- 真正的程序员不写文档。文档是给那些读不懂程序清单或目标代码的傻瓜准备的。
- 真正的程序员不写 Pascal、BLISS、Ada 或任何那些左派计算机科学语言。强类型是给记忆力差的人准备的。

### Program 18: 经典

如果你是程序员，你一定犯过这个程序里的错误。如果你正在成为程序员，你也会犯这个错误。而且这会让你抓狂，直到你弄明白问题出在哪里。

那么这个程序到底做什么：

```cpp
/********************************************************************
 * Test the logic for a simple accounting                           *
 * program.                                                         *
 ********************************************************************/
#include <iostream>

int main()
{
   // Amount owed (if any) by the user
   int amount;

   std::cout << "Enter current balance: ";
   std::cin >> amount;

   if (amount = 0)
      std::cout << "You owe nothing\n";
   else
      std::cout << "You owe " << amount << "\n";

   return (0);
}
```

(下一提示 155. 答案 47.)

我曾为一家主要软件制造商工作，参与我们文字处理器的国际化版本。启动屏幕上的发布日期格式为 mm/dd/yy，例如 09/20/83。但欧洲使用 dd/mm/yy 作为标准。需要指导，我问老板该用哪种格式。他把这事放在心上，花了大约一个月时间和他的经理们讨论。直到我发布软件后的一周，他才回复我。在此期间，我


通过将发布安排在11月11日解决了问题。
没错：11/11/83。

### 程序 19：头号嫌疑人

这个程序很简单，旨在检查 2 到 9 之间的数字是否为质数。所使用的算法有点简单粗暴，采用暴力破解法，但看起来应该能工作。那么实际会发生什么呢？

```
1 /**********************************************************************
2 * prime -- A very dumb program to check to see *
3 * if the numbers 2-9 are prime. *
4 ************************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9 int i; // Number we are checking
10
11 for (i = 2; i < 10; ++i) {
12 switch(i) {
13 case 2:
14 case 3:
15 case 5:
16 case 7:
17 std::cout << i << " is prime\n";
18 break;
19 default:
20 std::cout << i <<
21 " is not prime\n";
22 break;
23 }
24 }
25 return (0);
26 }
```

（下一条提示 354。答案 67。）

华盛顿州的社会福利计算机曾经用两位数字存储一个人的年龄。有一位女士年龄太大，系统无法容纳。当她年满 100 岁时，计算机将她的年龄记录为 00。101 岁被存储为 01。直到她年满 107 岁，政府才派一名逃学官到她家，查看她为什么没有上一年级。

### 程序 20：比预期更简单

这个程序本应输出 1 到 10 的平方列表。它确实输出了平方列表，但这并非程序员所期望的结果。

```
1 /********************************************************************
2 * Print out the square of the numbers
3 * from 1 to 10
4 ********************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9     int index; /* Index into the table */
10
11    for (index = 1; index <= 10; ++index);
12        std::cout << index << " squared " <<
13            (index * index) << '\n';
14
15    return (0);
16 }
```

（下一条提示 193。答案 34。）

- 真正的程序员不使用 PL/I 编写程序。PL/I 是为那些无法决定是使用 COBOL 还是 FORTRAN 的程序员准备的。
- 真正的程序员在玩《冒险》或《地下城》时思考得更清晰。
- 真正的程序员不使用 FORTRAN 编写程序。FORTRAN 是为管道应力狂热者和晶体学书呆子准备的。FORTRAN 是为穿白袜子的懦弱工程师准备的。
- 真正的程序不使用共享文本。否则，调用完函数后，它们如何能将函数用作临时空间呢？
- 真正的软件工程师不调试程序；他们验证正确性。这个过程不一定涉及在计算机上执行任何东西，也许只涉及正确性验证辅助包。

真正的软件工程师不喜欢这样一个想法：几个过道之外有一些莫名其妙且油腻的硬件，随时可能停止工作。他们非常不信任硬件人员，希望系统在所有层级都能虚拟化。他们喜欢个人电脑（你知道没人会被什么东西绊倒，在传输途中杀死你的 DFA），只是他们需要 8 兆字节来运行他们的正确性验证辅助包。

![](img/fd57250d9710af5904d77c59c6a6ff84_78_0.png)

### 程序 21：无注释

以下程序会打印什么？为什么？

```
1 /********************************************************************
2 * demonstrate how to do a divide. *
3 ********************************************************************/
4 #include <iostream>
5
6 /********************************************************************
7 * div -- Do a divide
8 *
9 * Returns: Result of the divide.
10 *
11 * divisor is reset to 1.
12 ********************************************************************/
13 static int div(
14     int *divisor    // Pointer to the divisor
15 )
16 {
17     int result = 5;    // Dividend
18
19     result=result/*divisor;    /* Do divide */;
20     *divisor=1;
21     return (result);
22 }
23
24 int main()
25 {
26     int num = 5;    // Divisor
27
28     std::cout << "Division " <<
29         div(&num) << std::endl;
30     return (0);
31 }
```

（下一条 [提示 168](https://example.com)。[答案 91](https://example.com)。）

最晦涩错误奖颁给：

Error: Success

我还在试图弄明白这个问题。

### 程序 22：参数过大

这段代码的想法很简单：通过将 size 限制在 MAX 以内，确保它不会太大。但事实并非如此。

```
/********************************************************************
 * Test the logic to limit the size of a *
 * variable. *
 ********************************************************************/
#include <iostream>

int main()
{
   int size = 20;   // Size to be limited
   const int MAX = 25; // The limit

   if (size > MAX)
      std::cout << "Size is too large\n";
      size = MAX;

   std::cout << "Size is " << size << '\n';
   return(0);
}
```

（下一条提示 304。答案 4。）

UNIX 命令 true 什么也不做。实际上，该程序的第一个版本是一个 0 行批处理文件（UNIX 称其为 shell 脚本）。多年来，各种源代码控制的废话和其他垃圾被添加到其中，直到这个 0 行程序增长到如下所示：

```
#! /bin/sh
#
###    @(###)true.sh 1.5 88/02/07 SMI; from UCB
#
exit 0
```

1.5 是一个版本号。这意味着在得出这个版本之前，他们不得不经历该程序的四个先前版本。为什么他们不得不四次重新发明一个空程序，这让我无法理解。

### 程序 23：长短之分

程序员想要测试他自己编写的 strlen 版本。这个函数足够简单，但也许太简单了。那么以下字符串的长度是多少？

```
Sam
This is a test
Hello World
```

```
1 /********************************************************************
2 * Compute the length of a string entered by *
3 * the user. *
4 *********************************************************************/
5 #include <iostream>
6
7 /********************************************************************
8 * length -- Find the length of a string *
9 * (strlen does a better job.) *
10 *
11 * Returns:
12 * length of the string.
13 *********************************************************************/
14 static int length(
15 const char string[] // String to check
16 )
17 {
18 int index; // index into the string
19
20 /*
21 * Loop until we reach the
22 * end of string character
23 */
24 for (index=0; string[index] != '\0';++index)
25 /* do nothing */
26
27 return (index);
28 }
29
30 int main()
31 {
32 char line[100]; // Input line from user
33
34 while (1) {
35     std::cout << "Enter a string: ";
36     std::cin.getline(line, sizeof(line));
37
38     std::cout << "Length is " <<
39             length(line) << '\n';
40     }
41     return (0);
42 }
```

（下一条提示 114。答案 97。）

一位客户致电服务中心：

- 客户：电脑有奇怪的气味。
- 服务人员：您能检查一下电脑背面吗？

在电话里，服务人员听到客户走到电脑旁。接着传来一声惊叫和撞击声。

- 客户（愤怒）：电脑咬我了！

服务人员必须亲眼看看，于是他安排了一次上门服务。当他到达时，他注意到从计算机机柜到调制解调器的扁平电缆已经熔化。所有绝缘层都消失了，只剩下一组裸电线。

服务人员掏出他信赖的电压欧姆表测试了电线。线路上有 110 伏特！（正常是五伏特。）几分钟后，他将问题追溯到墙上的插座。安装插座的电工将一组插座的火线和地线接反了。这种错误接线导致调制解调器的地线带有 110 伏特电压。当调制解调器和计算机连接时，结果是大量电流流过一些非常细的电线。这导致了绝缘层熔化。当客户触摸这些电线时，110 伏特电压导致电脑“咬”了他。




### 程序 24：过于简单的除法

该程序用于除以两个整数。虽然它简单到不会出错，但确实出错了。

```
1 /**********************************************************************
2 * Simple divide program. *
3 ************************************************************************/
4 #include <iostream>
5
6 int main()
7 {
8 int n1, n2; // Two integers
9
10 std::cout << "Enter two integers: ";
11 std::cin >> n1 >> n2;
12
13 if (n2 != 0)
14 std::cout << "Result is: " <<
15 (n1/n2) << '\n';
16 else
17 std::cout << "Can not divide by zero\n";
18
19 return (0);
20 }
```

(下一提示 70。答案 25。)

- 真正的用户害怕弄坏机器——但他们从不害怕打你的脸。
- 真正的用户会找到那一组奇怪的输入值，使系统宕机数天。
- 真正的用户讨厌真正的程序员。
- 真正的程序员不讨厌真正的用户。真正的程序员只是认为真正的用户完全无关紧要。
- 真正的用户知道你的家庭电话号码。
- 真正的用户永远不知道自己想要什么，但他们总是知道你的程序何时没有交付。
- 真正的用户从不使用帮助键。

### 程序 25：最大惊喜

该程序中的循环旨在打印十次问候语。但程序有不同的想法。那么会发生什么？

### 注意

该程序无法在GNU编译器和其他未按标准要求实现预处理器指令的系统上编译。（它们做得更好，不幸的是，这破坏了此程序。）

```
********************************************************************
* Print a bunch of greetings. *
********************************************************************
#include <iostream>

#define MAX =10

int main()
{
    int counter;       // Current greeting

    for (counter=MAX; counter > 0; --counter)
        std::cout <<"Hi there\n";

    return (0);
}
```

(下一提示 194。答案 112。)

一所大型大学的计算机中心位于一栋非常老旧的建筑中。他们遇到了一个相当烦人的问题。晚上，当操作员离开房间时，计算机会重新启动。

一名计算机服务技术人员被叫来，很快发现系统只有在操作员去洗手间时才会重新启动。当他出去喝水时，什么也没发生。

一系列服务技术人员被叫来检查问题。大量诊断设备被安装在计算机上。

他们最终发现了问题的原因。该建筑的接地连接到了水管上。操作员体重约300磅，当他坐在马桶上时，他将其向前弯曲了几英寸，刚好足以分离管道。这断开了接地连接，导致一个故障，使计算机重新启动。

### 程序 26：麻烦区域

该程序旨在确保宽度和高度不会太小。它对宽度有效，但高度有问题。

```
1 /**********************************************************************
2  * Test the logic to limit the width and height *
3  * of a rectangle. *
4  **********************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9   // The smallest legal value
10  // of width and height
11  const int MIN = 10;
12
13  int width = 5;   // Current width
14  int height = 50; // Current height
15
16  if (width < MIN) {
17    std::cout << "Width is too small\n";
18    width = MIN;
19  }
20
21  if (height < MIN)
22    std::cout << "Height is too small\n";
23    height = MIN;
24  }
25
26  std::cout << "area(" << width << ", " <<
27            height << ")=" <<
28          (width * height) << '\n';
29  }
```

## 第 4 章：日常问题

程序员每天都在创建新程序。这些程序员每天都会犯错。这些既不是新手的简单错误，也不够复杂到被视为高级问题。这些bug，嗯，就是你的日常bug。

### 程序 27："and"和"and and"

该程序旨在测试两个数字是否都非零。问题是程序员使用了太多简写，出了点问题：

```
1 /********************************************************************
2 * if_test -- Simple test of the if statement. *
3 ********************************************************************/
4 #include <iostream>
5
6 int main()
7 {
8     int i1 = 12; // A number
9     int i2 = 3; // Another number
10
11     if (i1 & i2)
12         std::cout << "Both numbers are non-zero\n";
13     else
14         std::cout << "At least one number is zero\n";
15     return (0);
16 }
```

(下一提示 351。答案 17。)

一名秘书刚完成一份备忘录，但在保存时遇到了问题。“你有足够的空间吗？”当地计算机专家问道。

“哦，当然有，”她回答说。“我收到一条消息，显示‘磁盘空间正常。’”

计算机专家探过她的肩膀看了看，果然显示了那条消息：

```
Disk space: OK.
```

然后他删除了几个文件，消息变成了“磁盘空间：4K”。再删除几个文件后，消息变成了“磁盘空间：32K”，她就能保存她的备忘录了。

### 程序 28：零错误

该程序旨在将数组清零。那么为什么它不起作用？memset坏了吗？

```
1 /********************************************************************
2  * zero_array -- Demonstrate how to use memset            *
3  *                                                                  *
4  *    to zero an array.                                             *
5  ********************************************************************/
6 #include <iostream>
7 #include <cstring>
8
9 int main()
10 {
11     // An array to zero
12     int array[5] = (1, 3, 5, 7, 9);
13
14     // Index into the array
15     int i;
16
17     // Zero the array
18     memset(array, sizeof(array), '\0');
19
20     // Print the array
21     for (i = 0; i < 5; ++i)
22     {
23         std::cout << "array[" << i << "]=" << "<"
24                 array[i] << std::endl;
25     }
26     return (0);
27 }
```

(下一提示 50。答案 20。)

摘自施乐计算机的FORTRAN手册：

> DATA语句的主要目的是为常量命名；而不是在每次出现时都将π称为3.141592653589793，可以使用DATA语句将变量PI赋予该值，并用它代替较长的常量形式。这也简化了修改程序，以防π的值发生变化。

### 程序 29：读者，这再简单不过了

以下程序旨在打印一个3x3矩阵。但结果不是矩阵的元素；而是别的东西。发生了什么？

```
1 /**********************************************************************
2  * print_element -- Print an element in a        *
3  *              matrix                           *
4  **********************************************************************/
5 #include <iostream>
6
7 // A simple matrix
8 int matrix[3][3] = {
9     {11, 12, 13},
10    {21, 22, 23},
11    {31, 32, 33}
12 };
13
14 int main()
15 {
16    std::cout << "Element[1,2] is " <<
17        matrix[1,2] << std::endl;
18    return (0);
19 }
```

(下一提示 89。答案 86。)

我知道的一个绘图程序有有史以来最谄媚的错误消息：

> 这个卑微且无价值的程序非常难过地向您报告，我无法接受您的比例值1000，因为编写我的那个卑鄙且粗心的程序员将该变量的值限制在1到100之间。

### 程序 30：一点麻烦

该程序使用一个变量来保存八个特权标志。程序员想要为给定用户设置管理（P_ADMIN）和备份主机（P_BACKUP）特权，然后验证位是否已正确设置。实际发生了什么？

```
1 /***********************************************************************
2 * print_privs -- Print some of the privilege *
3 * flags. *
4 ************************************************************************/
5 #include <iostream>
6
7 #define CI const int
8 CI P_USER = (1 << 1); // Normal user privileges
9 CI P_REBOOT = (1 << 2); // Can reboot systems
10 CI P_KILL = (1 << 3); // Can kill any process
11 CI P_TAPE = (1 << 4); // Can use tape devices
12 CI P_RAW = (1 << 5); // Can do raw io
13 CI P_DRIVER = (1 << 6); // Can load drivers
14 CI P_ADMIN = (1 << 7); // Can do administration
15 CI P_BACKUP = (1 << 8); // Can do backups
16
17 int main()
18 {
19 // The privileges
20 unsigned char privs = 0;
21
22 // Set some privs
23 privs |= P_ADMIN;
24 privs |= P_BACKUP;
25
26 std::cout << "Privileges: ";
27
28 if ((privs & P_ADMIN) != 0)
29 std::cout << "Administration ";
30
31 if ((privs & P_BACKUP) != 0)
32 std::cout << "Backup ";
33
34 std::cout << std::endl;
35 return (0);
36 }
```





(下一条提示 7. 答案 11。)

### 程序 31：极小数字

这位程序员很聪明。他决定使用位字段来存储标志，以避免程序 30 中出现的问题。但他自己制造了一套新的问题：

```
1 /********************************************************************
2 * printer status -- Print the status of the   *
3 *     printer.                                *
4 *********************************************************************/
5 #include <iostream>
6
7 /*
8  * Printer status information.
9  */
10 struct status {
11     // True if the printer is on-line
12     int on_line:1;
13
14     // Is the printer ready
15     int ready:1;
16
17     // Got paper
18     int paper_out:1;
19
20     // Waiting for manual feed paper
21     int manual_feed:1;
22 };
23
24 int main()
25 {
26     // Current printer status
27     status printer_status;
28
29     // Tell the world we're on-line
30     printer_status.on_line = 1;
31
32     // Are we on-line?
33     if (printer_status.on_line == 1)
34         std::cout << "Printer is on-line\n";
35     else
36         std::cout << "Printer down\n";
37     return (0);
38 }
```

(下一条提示 167. 答案 42。)

### 程序 32：双重麻烦

我们为什么永远找不到重复字符？

```
1 /********************************************************************
2  * test the find_double array.                                     *
3  *********************************************************************/
4 #include <iostream>
5 char test[] = "This is a test for double letters\n";
6 /********************************************************************
7  * find_double -- Find double letters in an                         *
8  * array.                                                            *
9  *                                                                   *
10 * Returns:                                                           *
11 *   number of double letters in a string.                           *
12 *********************************************************************/
13 static int find_double(
14     const char str[])      // String to check
15 ) {
16     int index;         // Index into the string
17
18     for (index = 0; str[index] != '\0'; ++index) {
19     /*
20     * Start prev_ch out with a strange value
21     * so we don't match on the first
22     * character of the string.
23     */
24     char prev_ch = '\0';
25
26     if (prev_ch == str[index])
27         return (index-1);
28     prev_ch = str[index];
29 }
30
31 return (-1);
32 }
33
34 int main() {
35     std::cout << "find_double= " <<
36         find_double(test) << std::endl;
37     return (0);
38 }
```

### 程序 33：错误字符

下面的程序应该输出 ABC。它实际上做了什么？

```
1 /**********************************************************************
2 * Toy program to print three characters. *
3 ************************************************************************/
4 #include <iostream>
5 
6 int main()
7 {
8 //A character to be printed
9 char ch = 'A';
10 
11 std::cout << ch; // Output A
12 std::cout << ch+1; // Output B
13 std::cout << ch+2; // Output C
14 std::cout << std::endl;
15 return (0);
16 }
```

(下一条提示 124. 答案 45。)

### 最小惊讶定律：

程序的行为应尽量不让用户感到惊讶。

### 程序 34：非分

这是一个简单的支票簿程序。程序一开始运行良好，但在添加大量条目后，总额会差几分钱。钱去哪了？

```
1 /**********************************************************************
2 * check -- Very simple checkbook program. *
3 * *
4 * Allows you to add entries to your checkbook *
5 * and displays the total each time. *
6 * *
7 * Restrictions: Will never replace Quicken. *
8 ***********************************************************************/
9 #include <iostream>
10 #include <fstream>
11 #include <string>
12 #include <vector>
13 #include <fstream>
14 #include <iomanip>
15 
16 /**********************************************************************
17 * check_info -- Information about a single *
18 * check *
19 ***********************************************************************/
20 class check_info {
21 public:
22 // Date the check was written
23 // std::string date;
24 
25 // What the entry is about
26 std::string what;
27 
28 // Amount of check or deposit
29 float amount;
30 
31 public:
32 check_info() :
33 date(""),
34 what(""),
35 amount(0.00)
36 {}
37 // Destructor defaults
38 // Copy constructor defaults
39 // Assignment operator defaults
40
41 void read(std::istream &in_file);
42 void print(std::ostream &out_file);
43 };
44
45 // The STL vector to hold the check data
46 typedef std::vector<check_info> check_vector;
47
48 /**********************************************************************
49 * check_info::read -- Read the check
50 *      Information from a file.
51 *
52 * Warning: Minimal error checking
53 ************************************************************************/
54 void check_info::read(
55     std::istream &in_file     // File for input
56 ) {
57     std::getline(in_file, date);
58     std::getline(in_file, what);
59     in_file >> amount;
60     in_file.ignore();     // Finish the line
61 }
62 /**********************************************************************
63 * check_info::print -- Print the check
64 *      Information to a report.
65 ************************************************************************/
66 void check_info::print(
67     std::ostream &out_file    // File for output
68 ) {
69     out_file <<
70         std::setiosflags(std::ios::left) <<
71         std::setw(10) << date <<
72         std::setw(50) << what <<
73         std::resetiosflags(std::ios::left) <<
74         std::setw(8) << std::setprecision(2) <<
75         std::setiosflags(std::ios::fixed) <<
76         amount << std::endl;
77 }
78
79 int main()
80 {
81     // Checkbook to test
82     check_vector checkbook;
83
84     // File to read the check data from
85     std::ifstream in_file("checks.txt");
86
87     if (in_file.bad()) {
88         std::cerr << "Error opening input file\n";
exit (8);
}
while (1) {
    check_info next_info; // Current check
    next_info.read(in_file);
    if (in_file.fail())
        break;
}
checkbook.push_back(next_info);
}
double total = 0.00; // Total in the bank
for (check_vector::iterator
    cur_check = checkbook.begin();
    cur_check != checkbook.end();
    cur_check++)
{
    cur_check->print(std::cout);
    total += cur_check->amount;
}
std::cout << "Total " << std::setw(62) <<
    std::setprecision(2) <<
    total << std::endl;
return (0);
}
```

### 程序 35：你想打印一百万

我不知道 C++ 常量中可以使用逗号。那么下面的程序为什么能编译？它做了什么？

```
/***********************************************
 * print the value on one million.            *
 ***********************************************/
#include <iostream>

int main()
{
   // Variable to hold a million
   long int one_million;

   // Set the variable
   one_million = 1,000,000;

   std::cout <<
      "One million " << one_million <<
      std::endl;
   return (0);
}
```

(下一条提示 55. 答案 44。)

Q: 要换一个灯泡，需要多少程序员？

Q: 要换一个灯泡，需要多少微软程序员？

答案

A：没有。这是硬件问题。

A：没有。微软刚刚宣布黑暗是尖端技术中最新的创新。

### 程序 36：堆得太高

为什么这个程序会耗尽栈空间？

```
1 /**********************************************************************
2 * test the data_holder class. *
3 ************************************************************************/
4 #include <iostream>
5 /**********************************************************************
6 * data_holder -- A class to hold a single *
7 * integer *
8 * *
9 * Member functions: *
10 * get -- Get value *
11 * *
12 * Note: By default the value of the data is 5. *
13 * *
14 * Warning: More member functions need to be *
15 * added to this to make it useful. *
16 ************************************************************************/
17 class data_holder {
18 private:
19 int data; // Data to store
20
21 public:
22 // Constructor -- Set value to default (5)
23 data_holder(void):data(5) {
24 }
25 // Destructor defaults
26 //
27 // Copy constructor
28 data_holder(const data_holder &old) {
29 *this = old;
30 }
31
32 // Assignment operator
33 data_holder operator = (
34 data_holder old_data_holder) {
35 data = old_data_holder.data;
36 return (*this);
37 }
38
39 // Get the data item
40 int get(void) {
41 return (data);
42 }
43 };
44
45 int main() {
46 // A data holder
47 data_holder var1;
48
49 // Copy of a data holder
50 data_holder var2(var1);
51 return (0);
52 }
```



## 来自 UNIX 文档：

设备名称 /dev/rmt0、/dev/rmt4、/dev/rmt8 和 /dev/rmt12 分别是倒带低密度、倒带高密度、非倒带低密度和非倒带高密度磁带驱动器。

## 来自 FED 命令的 UNIX 文档：

### 已知缺陷

运行此程序的终端已被盗。

## 来自 TUNEFS 命令（调整文件系统）的 UNIX 文档：

你可以调整文件系统，但无法调整一条鱼。

### 程序 37：这个程序有个要点

以下程序旨在将数组数据清零，但有时它会做些别的事情。

```
1 /********************************************************************
2 * Pointer demonstration. *
3 *********************************************************************/
4 #include <iostream>
5 
6 static int data[16]; // Data to be stored
7 static int n_data = 0; // Number of items stored
8 
9 int main()
10 {
11 int *data_ptr; // Pointer to current item
12 
13 // Zero the data array
14 for (data_ptr = data+16-1;
15 data_ptr >= data;
16 --data_ptr)
17 {
18 *data_ptr = 0;
19 }
20 
21 // Enter data into the array
22 for (n_data = 0; n_data < 16; ++n_data) {
23 std::cout <<
24 "Enter an item or 0 to end: ";
25 std::cin >> data[n_data];
26 
27 if (data[n_data] == 0)
28 break;
29 }
30 
31 // Index for summing
32 int index;
33 
34 // Total of the items in the array
35 int total = 0;
36 
37 // Add up the items in the array
38 for (index = 0; index < n_data; ++index)
39 total += data[index];
40 
41      // Print the total
42      std::cout << "The total is: " <<
43              total << std::endl;
44
45      return (0);
46 }
```

(下一提示 87。答案 21。)

我曾合作的一家公司有一条通信线路，每天下午 5:00 准时故障。每天早上大约 7:00 它会自动重新启动。对硬件进行了广泛检查，但一无所获。最后，指派一名工程师下班后留下来观察通信线路。那天晚上问题消失了。

第二天晚上通信如常中断。第二天晚上工程师留下来加班，问题又消失了。经过几个这样的周期后，确定除非有工程师在观察，否则通信线路会在下午 5:00 崩溃。

最后一天晚上，一名工程师决定在下班前对通信调制解调器进行最后一次检查。它工作正常。他关掉灯，碰巧回头瞥了一眼调制解调器。它没电了。打开灯，它又恢复了。他反复开关灯开关，发现调制解调器插在一个带开关的墙壁插座上。

谜团解开了。员工下班时关掉灯，切断了调制解调器的电源。第二天他们来上班时打开灯。工程师通宵加班时找不到问题，因为他为了观察设备而一直开着灯。

调制解调器插在普通墙壁插座上，所有通信问题都消失了。

### 程序 38：好价值

这是一段显而易见的代码。那么它到底打印什么？

### 文件：main.cpp

```
1 /********************************
2  * test the check_for_even function.
3  ********************************/
4 #include <iostream>
5 
6 int value = 21; // Value of the system size
7 
8 // Checks global value for even or not.
9 extern void check_for_even(void);
10 
11 int main(void)
12 {
13     check_for_even();
14     std::cout << "Value is " << value << '\n';
15     return (0);
16 }
```

### 文件：check.cpp

```
1 #include <iostream>
2 
3 // Value of the control system size
4 int value = 30;
5 
6 /************************************
7  * check_for_even -- Check to see if global
8  * value is even.
9  ************************************/
10 void check_for_even(void)
11 {
12     if ((value % 2) == 0)
13         std::cout << "Ok\n";
14     else
15         std::cout << "Value problem\n";
16 }
```

(下一提示 248。答案 57。)

### 程序 39：幼儿园算术修订版

我们都知道 1 + 1 = 2 且 1 + 1 + 1 = 3。

同样，1/3 + 1/3 + 1/3 等于 3/3 或 1。

以下计算机程序演示了这一点。但出于某种原因它无法工作。为什么？

```
1 /********************************************************************
2 * test out basic arithmetic that we learned in *
3 * first grade. *
4 *********************************************************************/
5 #include <iostream>
6
7 int main()
8 {
9 float third = 1.0 / 3.0; // The value 1/3
10 float one = 1.0; // The value 1
11
12 if ((third+third+third) == one)
13 {
14 std::cout <<
15 "Equal 1 = 1/3 + 1/3 + 1/3\n";
16 }
17 else
18 {
19 std::cout <<
20 "NOT EQUAL 1 != 1/3 + 1/3 + 1/3\n";
21 }
22 return (0);
23 }
```

(下一 [提示 113](https://example.com/hint113)。[答案 54](https://example.com/answer54)。)

一名学生刚刚输入了他的第一个 BASIC 程序，并使用 RUN 命令开始执行。计算机打印了一组数字，然后迅速将它们滚出屏幕，可怜的家伙还没来得及读完。

学生思考了一分钟，然后问道：“如果我输入 WALK，它会跑得慢一点吗？”

### 程序 40：难以置信的精度

此程序旨在计算浮点数的精度。思路很简单。在数值相等之前，计算以下内容：

| 1.0 == 1.5 | (1 + 1/2 或 1 + 1/2^1) | (1.1 二进制) |
| 1.0 == 1.25 | (1 + 1/4 或 1 + 1/2^2) | (1.01 二进制) |
| 1.0 == 1.125 | (1 + 1/8 或 1 + 1/2^3) | (1.001 二进制) |
| 1.0 == 1.0625 | (1 + 1/16 或 1 + 1/2^4) | (1.0001 二进制) |
| 1.0 == 1.03125 | (1 + 1/32 或 1 + 1/2^5) | (1.00001 二进制) |

这将给出精度的位数。

该程序在一台配备 32 位浮点数的 PC 级机器上运行。那么在 32 位浮点格式中，你期望有多少个二进制位？

该程序没有给出正确答案。为什么？

```
1 /********************************************************************
2 * accuracy test. *
3 * *
4 * This program figures out how many bits *
5 * accuracy you have on your system. It does *
6 * this by adding up checking the series: *
7 * *
8 * 1.0 == 1.1 (binary) *
9 * 1.0 == 1.01 (binary) *
10 * 1.0 == 1.001 (binary) *
11 * ... *
12 * *
13 * Until the numbers are equal. The result is *
14 * the number of bits that are stored in the *
15 * fraction part of the floating point number. *
16 *********************************************************************/
17 #include <iostream>
18
19 int main()
20 {
21 /* two numbers to work with */
22 float number1, number2;
23
24 /* loop counter and accuracy check */
25 int counter;
26 int counter;
number1 = 1.0;
number2 = 1.0;
counter = 0;
while (number1 + number2 != number1) {
    ++counter; // One more bit accurate
    // Turn numbers like 0.1 binary
    // into 0.01 binary.
    number2 = number2 / 2.0;
}
std::cout << counter << " bits accuracy.\n";
return (0);
}

}
```

(下一提示 352。答案 73。)

现代打字机使用所谓的 QWERTY 键盘（以键盘上第一排字母命名）。这是标准设计。你可能会好奇为什么会选择这种特定的布局。答案很简单：这是为了让打字变得困难。

在手动打字机时代，机器制造商遇到了一个问题。人们打字太快，导致按键卡顿。解决方案是安排键位来减慢人们的速度，从而防止卡顿。

一种名为 Dvorak 键盘的较新标准键盘布局已被创建，大大提高了打字速度，但由于许多人已经熟悉 QWERTY，其接受度有限。

### 程序 41：一点小麻烦

bit_out 遍历一个 16 位值并打印每个位的值。它生成工作的图形表示，但输出看起来有点奇怪。发生了什么？

```
1 /********************************************************************
2 * bit test -- Test the routine to print out
3 * the bits in a flag. *
4 ********************************************************************/
5 #include <iostream>
6
7 *********************************************************************
8 * bit_out -- print a graphical
9 * representation of each bit in a
10 * 16 bit word. *
11 *
12 * For example: *
13 * 0x55AF will print -X-X-X-XX-X-XXXX *
14 ********************************************************************/
15 void bit_out(
16 const short int value // Value to print
17 )
18 {
19 // The bit we are printing now
20 short int bit = (1<<16);
21
22 int count; // Loop counter
23
24 for (count = 0; count < 16; ++count)
25 {
26 if ((bit & value) != 0)
27 std::cout << "X";
28 else
29 std::cout << '-'; 
30 bit >>= 1;
31 }
32 std::cout << std::endl;
33 }
34
35 int main()
36 {
37 bit_out(0x55AF);
38 return (0);
39 }
```





### 程序 42：又添麻烦

我们通过修改第 19 行修复了程序 41。所以现在程序能工作了，对吧？当然不是。一个能正常工作的程序在这本书里会做什么呢？

```
1 /*********************************************************************
2 * bit test -- Test the routine to print out *
3 * the bits in a flag. *
4 **********************************************************************/
5 #include <iostream>
6 /*********************************************************************
7 * bit_out -- print a graphical *
8 * representation of each bit in a *
9 * 16 bit word. *
10 * *
11 * For example: *
12 * 0x55AF will print -X-X-X-XX-X-XXXX *
13 **********************************************************************/
14 void bit_out(
15     const short int value       // Value to print
16 )
17 {
18     // The bit we are printing now
19     short int bit = (1<<15);
20 int count;
21     // Loop counter
22 for (count = 0; count < 16; ++count)
23 {
24     if ((bit & value) != 0)
25         std::cout << "X";
26     else
27         std::cout << '-'; 
28     bit >>= 1;
29 }
30 std::cout << std::endl;
31 }
32 int main()
33 {
34     bit_out(0x55AF);
35     return (0);
36 }
37 }
```

(下一提示 332。答案 2。)

(下一提示 180。答案 19。)

### 程序 43：无根据

我们知道 2 是 int。那么为什么 C++ 认为它是 float 并调用了错误的函数？

```
1 /**********************************************************************
2 * demonstrate the use of derived classes. *
3 ************************************************************************/
4 #include <iostream>
5
6 /**********************************************************************
7 * base -- A sample base class. *
8 * Prints various values. *
9 ************************************************************************/
10 class base
11 {
12 // Constructor defaults
13 // Destructor defaults
14 // Copy constructor defaults
15 // Assignment operator defaults
16 public:
17 // Print a floating point number
18 void print_it(
19 float value // The value to print
20 )
21 {
22 std::cout <<
23 "Base (float=" << value << " )\n";
24 }
25 // Print an integer value
26 void print_it(
27 int value // The value to print
28 )
29 {
30 std::cout <<
31 "Base (int=" << value << " )\n";
32 }
33 };
34
35 class der
36 {
37 // Constructor defaults
38 // Destructor defaults
39 // Copy constructor defaults
40 // Assignment operator defaults
41 public:
42 // Print a floating point number
43 void print_it(
44 float value // The value to print
45 )
46 {
47 std::cout <<
48 "Der (float=" << value << "\n";
49 };
50 };
51 int main()
52 {
53 der a_var; // A class to play with
54 // Print a value using der::print_it(float)
55 a_var.print_it(1.0);
56 // Print a value using base::print_it(int)
57 a_var.print_it(2);
58 return (0);
59 }
```

(下一提示 330。答案 58。)

UNIX mt 命令的原始版本在无法理解某个命令时，会显示一个奇怪的错误消息：

```
mt -f /dev/rst8 funny
mt: Can't grok "funny"
```

对于不熟悉罗伯特·海因莱因（Robert Heinlein）的《异乡异客》（Stranger in a Strange Land）的人来说，grok 是一个火星语词汇，意思是“理解”。

这个术语在其他国家并不通用。一位德国程序员试图在英语/德语词典中查找“grok”，把自己搞疯了。

### 程序 44：顺序问题

下面的代码本应找出数组中相邻元素的差值。为什么它无法正常工作？

```
1 /********************************************************************
2 * diff elements -- Print the differences
3 * between adjacent elements of any array. *
4 *********************************************************************/
5 #include <iostream>
6 // Any array containing pairs of values.
7 // Ends with the sentinel -1
8 static int array[12] =
9 {
10 44, 8,
11 50, 33,
12 50, 32,
13 75, 39,
14 83, 33,
15 -1, -1
16 };
17 // Array to hold the differences
18 static int diff[6];
19 int main()
20 {
21 int i; // Index into the array
22 // Index into the diff results
23 int diff_index;
24 i = 0;
25 diff_index = 0;
26 // Difference adjacent elements of an array
27 while (array[i] != 0)
28 {
29 diff[diff_index++] =
30 array[i+1] - array[i++];
31 }
32 // Print the results
33 for (i = 0; i < 6; ++i)
34 {
41      std::cout << "diff[" << i << "] = " <<
42      diff[i] << std::endl;
43  }
44  return (0);
45  }
```

(下一提示 177。答案 26。)

- 真正的计算机科学家钦佩 ADA 那压倒性的审美价值，但他们发现用它实际编程很困难，因为它太庞大，难以实现。大多数计算机科学家没有注意到这一点，因为他们还在争论应该往 ADA 里添加什么。
- 真正的计算机科学家鄙视实际硬件的概念。硬件有局限性；软件没有。图灵机在 I/O 方面表现如此糟糕，真是令人遗憾。
- 真正的计算机科学家不给代码写注释。标识符太长，他们负担不起磁盘空间。
- 真正的计算机科学家不用汇编语言编程。他们不用任何比 2 号铅笔更不可移植的东西来编写程序。
- 真正的计算机科学家不写代码。他们偶尔会摆弄一下“编程系统”，但那些系统层次太高，几乎不算（而且也不怎么准确；精确度是应用程序的事）。
- 真正的计算机科学家只为可能在未来硬件上运行的语言编写规格说明。没有人信任他们为智人能在单个星球上容纳的任何东西编写规格说明。

### 程序 45：三重惊喜

a、b、c 是按降序排列的吗？程序是否同意你的看法？

```
1 /***************************************************************
2 * test to see if three variables are in order. *
3 ***************************************************************/
4 #include <iostream>
5
6 int main()
7 {
8     int a,b,c; // Three simple variables
9
10    a = 7;
11    b = 5;
12    c = 3;
13
14    // Test to see if they are in order
15    if (a > b > c)
16        std::cout << "a,b,c are in order\n";
17    else
18        std::cout << "a,b,c are mixed up\n";
19
20    return (0);
}
```

(下一提示 312。答案 80。)

所有 DEC 计算机的调试器都叫做 DDT。在 PDP-10 DDT 手册中，有一个关于该名称由来的脚注：

历史脚注：DDT 于 1961 年在 MIT 为 PDP-1 计算机开发。当时 DDT 代表“DEC 调试磁带”（DEC Debugging Tape）。从那以后，在线调试程序的想法已传播到整个计算机行业。现在所有 DEC 计算机都有 DDT 程序可用。由于现在经常使用非磁带介质，更具描述性的名称“动态调试技术”（Dynamic Debugging Technique）已被采用，保留了 DDT 缩写。DDT-10 与另一种著名的杀虫剂二滴滴涕（dichloro-diphenyl-trichloroethylene，C14 H9 Cl5）之间的混淆应当降到最低，因为它们攻击的是不同的、且显然互斥的错误类别。

### 程序 46：没有什么会出错

下面的程序为什么有时会核心转储？

```
1 /********************************************************************
2 * list -- Test out the command list decoder. *
3 * *
4 * Read a command from the input and check to *
5 * see if the command decoder can find it. *
6 **********************************************************************/
7 #include <iostream>
8 #include <cstring>
9
10 static inline void do_open() {
11 std::cout << "do_open called\n";
12 }
13
14 static inline void do_close() {
15 std::cout << "do_close called\n";
16 }
17
18 static inline void do_save() {
19 std::cout << "do_save called\n";
20 }
21
22 static inline void do_quit() {
23 exit(0);
24 }
25
26 /*
27 * The command as a string and
28 * as a function to execute
29 */
30 struct cmd_info {
31 char *const cmd;
32 void (*funct)();
33 };
34
35 /*
36 * List of all possible commands
37 */
38 static cmd_info cmd_list[] = {
39 {"open", do_open},
40 {"close", do_close},
41 {"save", do_save},
42 {"quit", do_quit},
43 {NULL, NULL}
44 };
```





```
42 /****************************************************************************
43  * do_cmd -- Decode a command and execute it.   *
44  *   If the command is not found, output an   *
45  *   error.   *
46  ****************************************************************************/
47 static void do_cmd(
48  const char *const cmd
49  ) {
50  struct cmd_info *cur_cmd;
51
52  cur_cmd = cmd_list;
53
54  while (
55   (std::strcmp(cur_cmd->cmd, cmd) != 0) &&
56   cur_cmd != NULL)
57  {
58   cur_cmd++;
59  }
60  if (cur_cmd == NULL) {
61   std::cout << "Command not found\n";
62  } else {
63   cur_cmd->funct();
64  }
65 }
66
67 /****************************************************************************
68  * main -- Simple test program.   *
69  ****************************************************************************/
70 int main()
71 {
72  char cmd[100];
73
74  while (1) {
75   std::cout << "Cmd: ";
76   std::cin.getline(cmd, sizeof(cmd));
77
78   do_cmd(cmd);
79  }
```

### 程序 47：微软的落后

为什么以下程序在 MS-DOS 下编译运行时无法打开文件？

```
1 /***********************************************************************
2 * read config file -- Open a configuration
3 * file and read in the data.
4 *
5 * Designed to work on both UNIX and MS-DOS.
6 *
7 * Note: Incomplete program.
8 ************************************************************************/
9 #include <iostream>
10 #include <fstream>
11
12 #ifdef MS_DOS
13
14 // DOS path
15 const char name[] = "\\root\\new\\table";
16
17 #else /* MS_DOS */
18
19 // UNIX path
20 const char name[] = "/root/new/table";
21
22 #endif /* MS_DOS */
23
24
25 int main() {
26 // The file to read
27 std::ifstream in_file(name);
28
29 if (in_file.bad())
30 {
31 std::cerr <<
32 "Error: Could not open " << std::endl;
33 std::cerr << name << std::endl;
34 exit (8);
35 }
36
37 return (0);
38 }
```

### 程序 48：文件怪事

以下程序一开始运行良好，但随后拒绝识别包含魔数的文件：

```
1 /**********************************************************************
2 * scan -- Scan a directory tree for files that *
3 * begin with a magic number. *
4 ************************************************************************/
5 #include <iostream>
6 #include <dirent.h>
7 #include <fcntl.h>
8 #include <unistd.h>
9
10 // Linux executable magic #
11 const long int MAGIC = 0x464c457f;
12
13 /**********************************************************************
14 * next_file -- find a list of files with
15 *    magic numbers that match the given *
16 *    number. *
17 * *
18 * Returns the name of the file or
19 *    NULL if no more files. *
20 ************************************************************************/
21 char *next_file(
22     DIR *dir // Directory we are scanning
23 )
24 {
25     // The current directory entry
26     struct dirent *cur_ent;
27
28     while (1) {
29         cur_ent = readdir(dir);
30         if (cur_ent == NULL)
31             return (NULL);
32
33         // Open the fd for the input file
34         int fd = open(cur_ent->d_name, O_RDONLY);
35         if (fd < 0) { // Can't get the file
36             continue; // so try again
37         }
38
39         int magic; // The file's magic number
40
41 // Size of the latest read
42 int read_size =
43 read(fd, &magic, sizeof(magic));
44
45 if (read_size != sizeof(magic))
46 continue;
47
48 if (magic == MAGIC)
49 {
50 close(fd);
51 return (cur_ent->d_name);
52 }
53 }
54
55 /**********************************************************************
56 * scan_dir -- Scan a directory for the
57 * files we want.
58 *
59 ************************************************************************/
60 void scan_dir(
61 const char dir_name[] // Directory name to use
62 )
63 {
64 // The directory we are reading
65 DIR *dir_info = opendir(dir_name);
66 if (dir_info == NULL)
67 return;
68
69 chdir(dir_name);
70
71 while (1) {
72 char *name = next_file(dir_info);
73 if (name == NULL)
74 break;
75
76 std::cout << "Found: " << name << '\n';
77 }
78 }
79
80 int main()
81 {
82 scan_dir(".");
83 return (0);
84 }
```

### 程序 49：像从链接上掉下来一样容易

为什么以下程序有时会核心转储？

```
1 #include <iostream>
2 #include <string>
/***********************************************************************
 * linked_list -- Class to handle a linked list *
 * containing a list of strings. *
 * *
 * Member functions: *
 * add -- Add an item to the list *
 * is_in -- Check to see if a string is *
 * in the list. *
 ***********************************************************************/
12 class linked_list {
13 private:
/*
 * Node in the list
 */
17 struct node {
19 std::string data;

21 // Pointer to next node
22 struct node *next;
23 };

25 // First item in the list
26 struct node *first;
27 public:
28 // Constructor
29 linked_list(void): first(NULL) {};
30 // Destructor
31 ~linked_list();
32 private:
33 // No copy constructor
34 linked_list(const linked_list &);

36 // No assignment operator
37 linked_list& operator = (const linked_list &);
38 public:
39 // Add an item to the list
40 void add(
41     // Item to add
42     const std::string &what
43 ) {
44     // Create a node to add
45     struct node *new_ptr = new node;

46     // Add the node
47     new_ptr->next = first;
48     new_ptr->data = what;
49     first = new_ptr;
50     }
51
52 };
/**********************************************************************
 * is_in -- see if a string is in a
 *     linked list.
 *
 * Returns true if string's on the list,
 * otherwise false.
 ************************************************************************/
60 bool linked_list::is_in(
61     // String to check for
62     const std::string &what
63 ) {
64     /* current structure we are looking at */
65     struct node *current_ptr;

66     current_ptr = first;

67     while (current_ptr != NULL) {
68     if (current_ptr->data == what)
69     return (true);

70     current_ptr = current_ptr->next;
71     }
72     return (false);
73 }

74 /**********************************************************************
75 * linked_list::~linked_list -- Delete the
76 *     data in the linked list.
77 ************************************************************************/
78 linked_list::~linked_list(void) {
79     while (first != NULL) {
80     delete first;
81     first = first->next;
82     }
83 }

84
85 int main() {
86     linked_list list; // A list to play with

87     list.add("Sam");
88     list.add("Joe");
89     list.add("Mac");

90     if (list.is_in("Harry"))
91         std::cout << "Harry is on the list\n";
92     else
93         std::cout << "Could not find Harry\n";

94     return (0);
}
```

(下一提示 186。答案 77。)

一位清洁女工发现机房地板上有个鞋印，决定把它清除掉。她先试了蜡，然后试了氨基清洁剂，最后不得已使用了钢丝绒。这一组合证明是致命的。不是对鞋印，而是对计算机。

第二天，计算机工作人员来上班时，发现所有机器都宕机了。打开机柜后，他们发现所有电路板都出现了严重短路。

发生了什么？清洁女工先在地板上涂了一层蜡。氨气使蜡汽化，被计算机的冷却风扇吸入机内。因此每块电路板都均匀覆盖了一层粘稠的蜡。这还不算太糟，但接下来是钢丝绒。钢纤维被吸入机器，粘在机器内部的蜡层上。

### 程序 50：到底什么是真理？

计算机已将“真理将使你自由”变成了“真理会让你彻底困惑”。

```
1 /********************************************************************
2  * test bool_name, a function turn booleans into*
3  * text.
4  ********************************************************************/
5 #include <iostream>
6 #include <string>
7
8 /********************************************************************
9  * bool_name -- given a boolean value, return *
10  *     the text version. *
11  * *
12 * Returns:    Strings "true" or "false" depending *
13  *     on value. *
14  * *
15 ********************************************************************/
16 static const std::string &bool_name(
17     const bool value   // The value to check
18 )
19 {
20     // The "true" value
21     const std::string true_name("true");
22
23     // The "false" value
24     const std::string false_name("false");
25
26     if (value == true)
27         return (true_name);
28
29     return (false_name);
30 }
31
32 int main()
33 {
34     std::cout << "True is " <<
35         bool_name(true) << std::endl;
36
37     std::cout << "False is " <<
38         bool_name(false) << std::endl;
39     return (0);
40 }
```



(下一提示 319。答案 30。)

### 程序 51: 加号过剩

程序员在定义 ++x 和 x++ 运算符时试图做正确的事情。以下程序会打印什么，为什么？

```
1 /**********************************************************************
2  * Demonstrate how to define and use increment  *
3  * operator.                                    *
4  ************************************************************************/
5 #include <iostream>
6
7 /**********************************************************************
8  * num -- Class to hold a single number
9  ************************************************************************/
10 class num
11 {
12   // Constructor defaults
13   // Destructor defaults
14   // Copy Constructor defaults
15   // Assignment operator defaults
16
17   public:
18   // Value stored in the function
19   int value;
20
21   // Increment operator (i++)
22   num operator ++(int)
23   {
24     num copy(*this); // Copy for return
25
26     value++;
27     return (copy);
28   }
29
30   // Increment operator (++i)
31   num &operator ++(void)
32   {
33     value++;
34     return (*this);
35   }
36 };
37
38 int main()
39 {
40   num i;   // A value to play with
41 i.value = 1;
42 ++++i;
43 std::cout << "i is " << i.value << std::endl;
44
45 i.value = 1;
46 i++++;
47 std::cout << "i is " << i.value << std::endl;
48 return (0);
49 }
```

### 程序 52: 消失的矩形之谜

我们的样例面积是多少？

```
1 /*********************************************************************
2  * Demonstration of the rectangle class. *
3  *********************************************************************/
4 #include <iostream>
5 
6 /*********************************************************************
7  * rectangle -- hold constant information about *
8  * a rectangle. *
9  * *
10  * Members: *
11  * area -- Area of the rectangle. *
12  * width -- width of the rectangle. *
13  * height -- length of the rectangle. *
14  *********************************************************************/
15 class rectangle
16 {
17  public:
18  const int area; // Rectangle's Area
19  const int width; // Rectangle's Width
20  const int height; // Rectangle's Height
21 
22  public:
23  // Create a rectangle and assign the
24  // initial values
25  rectangle(
26  const int i_width, // Initial width
27  const int i_height // Initial height
28  ) : width(i_width),
29  height(i_height),
30  area(width*height)
31 {
32 //
33 // Destructor defaults
34 // Copy constructor defaults
35 // Assignment operator defaults
36 };
37 
38 int main()
39 {
40 // Rectangle to play with
41  rectangle sample(10, 5);
42
43  std::cout << "Area of sample is " <<
44  sample.area << std::endl;
45  return (0);
46 }
```

(下一提示 210。答案 93。)

### 人机计算机

某大型大学的一名系统管理员负责让几百台 DEC 机器保持运行。他很快学会了如何诊断故障机器并找出哪块电路板出了问题。为了获得稳定的备件供应，他必须购买服务合同。这意味着 DEC 服务代表应该过来，诊断机器，找出哪块电路板出了问题并更换它。实际上，大学员工有严格的命令，绝不能让 DEC 服务代表靠近机器。

典型的服务流程是从管理员告诉 DEC 哪块电路板出了问题开始的。服务代表会过来，在管理员的桌子上找到坏掉的电路板，并用一块好的替换掉。无需运行诊断或其他工作，那些都已经替他做好了。

几年后，DEC 实施了“智能备件”（Smart Spares）计划。想法是现场有一名受过培训的人员，能够找出哪块电路板出了问题并从 DEC 订购替换件。当然这很适合大学，因为大学多年来一直是这样运作的。

问题是，你必须去 DEC 上课，学习如何诊断系统。系统管理员迫不及待地抓住了这个机会。他需要休假。两天的课他几乎是在睡觉中度过的。第三天用于实验课。教师设置了三台机器。学生被分成小组，应该花上午时间找出他们机器的问题所在。

我们的英雄打开他的机器，看了闪烁的指示灯一分钟，然后说：“坏的磁盘卡。”教师有点惊讶。“你怎么知道？”
“指示灯不正常。”

管理员走到下一台机器前，看了看，说：“坏的内存接口卡。”下一台机器，“坏的处理器卡。”

三台机器全搞定。这个练习原本应该让三个小组忙活整个上午，而这个家伙却在两分钟之内就诊断完了所有机器。（我之前跟他聊过，他说如果知道自己在计时，他会做得更快。）

教师不气馁，走到留给下午问题的那台机器前。这台机器是由现场服务设置的，应该有一个非常棘手的问题，几乎不可能找到。

教师知道问题不能通过看指示灯来识别，于是等着看我们的英雄会怎么做。那家伙打开机箱，甚至还没按下“开”关，就指着一块电路板说：“那块板子坏了；芯片 U18。它会导致间歇性数据总线奇偶校验错误。”

现在教师知道那家伙很厉害，但不开机就发现坏板子？不可能。

“你怎么知道它坏了？”他问道。

管理员指着角落里的一个小蓝色标签。“看到那个点吗？我贴在那里是为了确保 DEC 不会把我自己的板子还给我。这块板子来自大学。我是最初发现问题并将其展示给 DEC 现场服务的人。”

上午和下午的问题现在在大约 10 分钟内都解决了，班级决定是时候出去吃披萨喝啤酒了。

### 程序 53: 最大混淆

max 函数很简单，测试代码也很简单，答案是……嗯，你自己想吧。

```
1 /**********************************************************************
2  * test_max -- Test the max function.
3  ***********************************************************************/
4 #include <iostream>
5
6 /**********************************************************************
7  * max -- return the larger of two integers.
8  *
9  * Returns:
10  *   biggest of the two numbers.
11  ***********************************************************************/
12 const int &max(
13     const int &i1,       // A number
14     const int &i2        // Another number
15 )
16 {
17     if (i1 > i2)
18         return (i1);
19     return (i2);
20 }
21
22 int main()
23 {
24     // I is the biggest of the two expression
25     const int &i = max(1+2, 3+4);
26
27     std::cout <<
28         "The biggest expression is " <<
29         i << std::endl;
30
31     return (0);
32 }
```

(下一提示 289。答案 22。)

> 犯错是人之常情。要想真正搞砸，你需要一台计算机。

### 程序 54: 跳进深水区

为什么这个程序会泄漏内存？

```
1 /***********************************************************************
2  * Combine strings with a variable length
3  * string class.
4  ************************************************************************/
5 #include <setjmp.h>
6 #include <iostream>
7 #include <cstring>
8
9 // Place to store jump information
10 static jmp_buf top_level;
11
12 // Longest string combination allowed.
13 static const unsigned int MAX_LENGTH = 30;
14
15 /***********************************************************************
16  * combine -- Combine two strings with
17  * limit checking
18  ************************************************************************/
19 static std::string combine(
20     const std::string &first, // First string
21     const std::string &second // Second string
22 )
23 {
24     // Strings put together
25     std::string together = first + second;
26
27     if (together.length() > MAX_LENGTH) {
28         longjmp(top_level, 5);
29     }
30     return (together);
31 }
32
33 int main()
34 {
35     std::string first("First ");
36     int i;
37
38     for (i = 0; i < 10; i++) {
39





```cpp
40 // Save our place
41 if (setjmp(top_level) == 0)
42 {
43 first = combine(first,
44 std::string("second "));
45 } else {
46 std::cout <<
47 "Length limit exceeded\n";
48 break;
49 }
50 }
51 return (0);
52 }
```

(下一条提示 146. 答案 66。)

### 程序 55：羊群编程

布朗农夫是个养羊人，他有个邻居，只需看一眼羊群就能说出有多少只羊。他很好奇朋友怎么能数得那么快，于是问他。

> "伊恩，你怎么能这么快就知道你有多少只羊？"

> "很简单，"伊恩回答说。"我只需数腿的数量，然后除以 4。"

布朗农夫对此印象深刻，于是写了一个简短的 C++ 程序来验证伊恩的数羊算法。它对大型羊群不起作用。为什么？

```cpp
/**********************************************************************
 * sheep -- Count sheep by counting the
 *     number of legs and dividing by 4. *
 **********************************************************************/
#include <iostream>
/*
 * The number of legs in some different
 * size herds.
 */
const short int small_herd = 100;
const short int medium_herd = 1000;
const short int large_herd = 10000;
/**********************************************************************
 * report_sheep -- Given the number of legs,
 *     tell us how many sheep we have.
 **********************************************************************/
static void report_sheep(
    const short int legs    // Number of legs
)
{
    std::cout <<
        "The number of sheep is: " <<
        (legs/4) << std::endl;
}
int main() {
    report_sheep(small_herd*4); // Expect 100
    report_sheep(medium_herd*4); // Expect 1000
    report_sheep(large_herd*4); // Expect 10000
    return (0);
}
```

(下一条提示 165. 答案 1。)

### 程序 56：程序中的魔法消失了

以下程序旨在检查两个目录中的两个文件是否包含魔法数字。

在我们的测试用例中，我们有以下文件：

```
first/first
second/second
```

这两个文件都包含魔法数字。

程序输出什么？为什么？

```cpp
1 /********************************************************************
2 * scan_dir -- Scan directories for magic files *
3 * and report the results. *
4 * *
5 * Test on the directories "first" and "second". *
6 *********************************************************************/
7 #include <iostream>
8 #include <dirent.h>
9 #include <fcntl.h>
10 #include <unistd.h>
11 const long int MAGIC = 0x464c457f; // Linux executable magic #
12 /********************************************************************
13 * next_file -- find a list of files with magic *
14 * numbers that match the given number. *
15 * *
16 * Returns the name of the file or *
17 * NULL if no more files. *
18 *********************************************************************/
19 char *next_file(
20 DIR *dir // Directory to scan
21 ) {
22 // Current entry in the dir
23 struct dirent *cur_ent;
24
25 while (1) {
26 cur_ent = readdir(dir);
27 if (cur_ent == NULL)
28 return (NULL);
29
30
31	int fd = open(cur_ent->d_name, O_RDONLY);
32	if (fd < 0) {
33		// Can't get the file so try again
34		continue;
35	}
36
37	int magic;		// The file's magic number
38
39	// Size of the header read
40	int read_size =
41	read(fd, &magic, sizeof(magic));
42
43	if (read_size != sizeof(magic)) {
44		close(fd);
45		continue;
46	}
47
48	if (magic == MAGIC) {
49		close(fd);
50		return (cur_ent->d_name);
51	}
52	close(fd);
53	}
54}
55 /********************************************************************
56 * scan_dir -- Scan a directory for the files *
57 * we want. *
58 ********************************************************************/
59 char *scan_dir(
60	const char dir_name[] // Directory name to use
61 ) {
62	// Directory to scan
63	DIR *dir_info = opendir(dir_name);
64	if (dir_info == NULL)
65	return (NULL);
66
67	chdir(dir_name);
68
69	// Name of the file we just found
70	char *name = next_file(dir_info);
71	closedir(dir_info);
72
73	chdir("..");		// Undo the original chdir
74
75	return (name);
76}
77
78 int main() {
79 // Find a file in the directory "first"
80 char *first_ptr = scan_dir("first");
81
82 // Find a file in the directory "second"
83 char *second_ptr = scan_dir("second");
84
85 // Print the information about the dir first
86 if (first_ptr == NULL) {
87 std::cout << "First: NULL ";
88 } else {
89 std::cout << "First: " << first_ptr << " ";
90 }
91 std::cout << '\n';
92
93 // Print the information about the dir second
94 if (second_ptr == NULL) {
95 std::cout << "Second: NULL ";
96 } else {
97 std::cout << "Second: " << second_ptr << " ";
98 }
99 std::cout << '\n';
100 return (0);
101 }
```

(下一条提示 86. 答案 100。)

真正的软件工程师从早上 9 点工作到下午 5 点，因为这是正式规格中对工作的描述。加班会感觉像是在使用未记录的外部过程。

### 程序 57：如何不读取文件

以下代码中存在什么样的可移植性问题？

```cpp
1 #include <iostream>
2
3 /*
4  * A data structure consisting of a flag
5  * which indicates which long int parameter
6  * follows.
7  */
8 struct data
9 {
10     // Flag indicating what's to follow
11     char flag;
12
13     // Value of the parameter
14     long int value;
15 };
16
17 /********************************************************************
18  * read_data -- Read data from the given file *
19  ********************************************************************/
20 void read_data(
21     std::istream &in_file, // File to read
22     struct data &what // Data to get
23 )
24 {
25     in_file.read(
26         dynamic_cast<char *>(&what),
27         sizeof(what));
28 }
```

(下一条提示 161. 答案 71。)

一个电子考勤卡程序有个有趣的结束方式：

考勤卡录入完成
按“Enter”键退出程序。

### 程序 58：奇怪的名称

子程序 tmp_name 旨在返回临时文件的名称。其想法是每次调用时生成一个唯一的名称：/var/tmp/tmp.0, /var/tmp/tmp.1, /var/tmp/tmp.2，……

生成的名称当然是唯一的，但并非程序员所期望的那样。

```cpp
1 /********************************************************************
2 * tmp_test -- test out the tmp_name function. *
3 *
4 #include <iostream>
5 #include <cstdio>
6 #include <cstring>
7 #include <sys/param.h>
8 /********************************************************************
9 * tmp_name -- return a temporary file name *
10 *
11 * Each time this function is called, a new *
12 * name will be returned. *
13 *
14 * Returns: Pointer to the new file name. *
15 **********************************************************************/
16 char *tmp_name(void) {
17 // The name we are generating
18 char name[MAXPATHLEN];
19
20 // The base of the generated name
21 const char DIR[] = "/var/tmp/tmp";
22
23 // Sequence number for last digit
24 static int sequence = 0;
25
26 ++sequence; /* Move to the next file name */
27
28 sprintf(name, "%s.%d", DIR, sequence);
29 return (name);
30 }
31
32 int main() {
33 char *a_name = tmp_name(); // A tmp name
34 std::cout << "Name: " << a_name << std::endl;
35 return (0);
36 }
```

(下一条提示 176. 答案 18。)

### 程序 59：奇怪名称之子

此程序旨在每次调用 tmp_name 时生成唯一的名称。为了测试它，我们决定打印几个名称。然而，我们的测试不起作用。为什么？

```cpp
1 /**********************************************************************
2 * test the tmp_name function. *
3 ************************************************************************/
4 #include <iostream>
5 #include <cstdio>
6 #include <cstring>
7 #include <sys/param.h>
8 /**********************************************************************
9 * tmp_name -- return a temporary file name. *
10 *
11 * Each time this function is called, a new
12 * name will be returned.
13 *
14 * Returns
15 * Pointer to the new file name.
16 ************************************************************************/
17 char *tmp_name(void)
18 {
19 // The name we are generating
20 static char name[MAXPATHLEN];
21
22 // The directory to put the temporary file in
23 const char DIR[] = "/var/tmp/tmp";
24
25 // Sequence number for last digit
26 static int sequence = 0;
27
28 ++sequence; /* Move to the next file name */
29 std::sprintf(name, "%s.%d", DIR, sequence);
30 return(name);
31 }
32
33
34 int main()
35 {
36 // The first temporary name
37 char *a_name = tmp_name();
38
39 // The second temporary name
```



40 		char *b_name = tmp_name();
41
42 		std::cout << "Name (a): " << a_name << endl;
43 		std::cout << "Name (b): " << b_name << endl;
44 		return(0);
45 }
```

(下一提示 322. 答案 64.)

我被指派为一个新建的灯光面板编程。灯 #1 应该是“数据故障”，灯 #2“更换滤芯”，灯 #3“油压过低”，等等。

一次简短的测试发现面板接线错误。灯 #1 是“油压过低”，灯 #2 是“油压过低”，等等。

我仔细抄下了灯的编号，然后去找硬件设计师。

“伍迪，”我说，“灯接线错了。”

“你知道它们现在是怎么接线的吗？”

我把我的名单递给他。他从我手中接过，快速浏览了一下，走到复印机前复印了一份。然后他给了我一份复印件（甚至不是原件），并说：“这是新规格说明。”

### 程序 60：怪异名称之孙

所以我们又修复了程序，现在使用 C++ 字符串了。但事情仍然不太对劲。为什么？

```
1 #include <iostream>
2 #include <string>
3
4 /********************************************************************
5  * tmp_name -- return a temporary file name                       *
6
7  * Each time this function is called, a new                       *
8  * name will be returned.                                         *
9
10 * Returns *                                                       *
11 * String containing the name.                                    *
12 ********************************************************************/
13 std::string &tmp_name()
14 {
15   // The name we are generating
16   std::string name;
17
18   // Sequence number for last digit
19   static int sequence = 0;
20
21  ++sequence; // Move to the next file name
22
23  name = "tmp";
24
25  // Put in the sequence digit
26  name += static_cast<char>(sequence + '0');
27
28  return(name);
29 }
30
31 int main()
32 {
33   std::string namel = tmp_name ();
34
35  std::cout <<"Namel: " << namel << '\n';
36  return(0);
37 }
```

(下一提示 361. 答案 36.)

### 程序 61：缓慢查阅字典

我写下面这个程序时是加州理工学院的大三学生。（它最初是用 Pascal 编写的。）我拼写不好，所以需要某种东西来帮助我在字典中查找单词。

我决定编写一个程序，将字典读入二叉树（一种我刚学习的数据结构），并在其中查找单词。

二叉树应该是高效的数据结构，但这个程序执行起来花费了非常长的时间。

为什么？

```
1 /***********************************************************************
2 * find_word -- find a word in the dictionary. *
3 * *
4 * Usage: *
5 * find_word <word-start> [<word-start>...] *
6 *
7 ************************************************************************/
7 #include <iostream>
8 #include <fstream>
9 #include <iomanip>
10 #include <cctype>
11 #include <cstring>
12 #include <cstdlib>
13
14 /***********************************************************************
15 * tree -- A simple binary tree class *
16 * *
17 * Member functions: *
18 * enter -- Add an entry to the tree *
19 * find -- See if an entry is in the tree. *
20 *
21 ************************************************************************/
21 class tree
22 {
23 private:
24 // The basic node of a tree
25 class node {
26 private:
27 // tree to the right
28  node   *right;
29
30  // tree to the left
31  node   *left;
32  public:
33  // data for this tree
34  char   *data;
35
36  public:
37  node() :
38      right(NULL), left(NULL),
39      data(NULL) {}
40  // Destructor defaults
41  private:
42  // No copy constructor
43  node(const node &);
44
45  // No assignment operator
46  node & operator = (const node &);
47
48  // Let tree manipulate our data
49  friend class tree;
50  };
51
52  // the top of the tree
53  node *root;
54
55  // Enter a new node into a tree or
56  // sub-tree
57  void enter_one(
58  // Node of sub-tree to look at
59      node *&node,
60
61  // Word to add
62      const char *const data
63  );
64
65  // Find an item in the tree
66  void find_one(
67  // Prefix to search for
68      const char start[],
69
70  // Node to start search
71      const node *const node,
72
73  // Keep looking flag
74  const bool look
75 );
76 public:
77 tree(void) { root = NULL; }
78 // Destructor defaults
79
80 private:
81 // No copy constructor
82 tree(const tree &);
83
84 // No assignment operator
85 tree & operator = (const tree &);
86
87 public:
88 // Add a new data to our tree
89 void enter(
90 // Data to add
91 const char *const data
92 ) {
93 enter_one(root, data);
94 }
95
96 // Find all words that start
97 // with the given prefix
98 void find(
99 const char start[] // Starting string
100 )
101 {
102 find_one(start, root, true);
103 }
104 };
105 /**********************************************************************/
106 * tree::enter_one -- enter a data into
107 * the tree
108 ***********************************************************************/
109 void tree::enter_one(
110 node *&new_node, // Sub-tree to look at
111 const char *const data // Word to add
112 )
113 {
114 int result; // result of strcmp
115
116 // see if we have reached the end
117 if (new_node == NULL) {
118 new_node = new node;
119
120 new_node->left = NULL;
121 new_node->right = NULL;
122 new_node->data = strdup(data);
123 }
124
125 result = strcmp(new_node->data, data);
126 if (result == 0) {
127 return;
128 }
129
130 if (result < 0)
131 enter_one(new_node->right, data);
132 else
133 enter_one(new_node->left, data);
134 }
135
136 /********************************************************************
137 * tree::find_one -- find words that match this *
138 * one in the tree. *
139 ********************************************************************/
140 void tree::find_one(
141 const char start[], // Start of the work
142 const char *top, // Node top
143 const bool look // Keep looking
144 )
145 {
146 if (top == NULL)
147 return; // short tree
148
149 // Result of checking our prefix
150 // against the word
151 int cmp = strncmp(start,
152 top->data, strlen(start));
153
154 if ((cmp < 0) && (look))
155 find_one(start, top->left, true);
156 else if ((cmp > 0) && (look))
157 find_one(start, top->right, true);
158
159 if (cmp != 0)
160 return;
161
162 /*
163 * We found a string that starts this one.
164 * Keep searching and print things.
165 */
166 find_one(start, top->left, false);
167 std::cout << top->data << '\n';
168 find_one(start, top->right, false);
169 }
170
171
172 int main(int argc, char *argv[])
173 {
174     // A tree to hold a set of words
175     tree dict_tree;
176
177     // The dictionary to search
178     std::ifstream dict_file("/usr/dict/words");
179
180     if (dict_file.bad()) {
181         std::cerr <<
182             "Error: Unable to open "
183             "dictionary file\n";
184         exit (8);
185     }
186
187     /*
188     * Read the dictionary and construct the tree
189     */
190    while (1) {
191        char line[100]; // Line from the file
192
193        dict_file.getline(line, sizeof(line));
194
195        if (dict_file.eof())
196            break;
197
198        dict_tree.enter(strdup(line));
199    }
200
201    /*
202    * Search for each word
203    */
204    while (argc > 1) {
205        std::cout << "------ " << argv[1] << "\n";
206        dict_tree.find(argv[1]);
207        ++argv;
208        --argc;
209    }
210    return (0);
211 }
```

(下一提示 206. 答案 15.)

### 程序 62：飞快前行

给两个常量赋值并打印出来，还有什么比这更简单的呢？然而，在如此简单的事情中却存在一个问题。为什么其中一个邮编是错的？

```
1 /**********************************************************************
2 * print_zip -- Print out a couple of zip codes. *
3 ***********************************************************************/
4 #include <iostream>
5 #include <iomanip>
6
7 int main()
8 {
9 // Zip code for San Diego
10 const long int san_diego_zip = 92126;
11
12 // Zip code for Boston
13 const long int boston_zip = 02126;
14
15 std::cout << "San Diego " << std::setw(5) <<
16 std::setfill('0') <<
17 san_diego_zip << std::endl;
18
19 std::cout << "Boston " << std::setw(5) <<
20 std::setfill('0') <<
21 boston_zip << std::endl;
22
23 return (0);
24 }
```

## 奥林计算机定律

- 1. 计算机科学中没有什么比牢牢掌握显而易见的事物更重要的了。
- 2. 计算机中没有什么是显而易见的。




## 第 5 章：C 代码，C 代码休息

尽管语言设计者努力，仍然有大量的 C 代码存在。C 是它自己的语言，并有自己的一组问题。这里有一些只有 C 程序员才能犯的独特和特殊的错误。

### 第 63 个程序：名字游戏

这个程序应该将你的名和姓组合并打印出来。

示例运行应如下所示：

```
First: John
Last: Smith
Hello: John Smith
Thank you for using Acme Software.
```

但程序实际上做什么？

```
1 /**********************************************************************
2 * Greetings -- Ask the user for his first
3 * name and his last name.
4 * Then issue a greeting.
5 ***********************************************************************/
6 #include <stdio.h>
7 #include <string.h>
8
9 int main()
10 {
11     char first[100]; /* The first name */
12     char last[100]; /* The last name */
13     char full_name[201];/* The full name */
14
15     /* Get the first name */
16     printf("First: ");
17     fgets(first, sizeof(first), stdin);
18
19     /* Get the last name */
20     printf("Last: ");
21     fgets(last, sizeof(last), stdin);
22
23     /* Make full_name = "<first> <last>" */
24     strcpy(full_name, first);
25     strcat(full_name, " ");
26     strcat(full_name, last);
27
28     /* Greet the user by name */
29     printf("Hello %s\n", full_name);
30     printf("Thank you for "
31         "using Acme Software.\n");
32 return (0);
33 }
```

(下一提示 340。答案 33。)

### 第 64 个程序：π 在你眼中

文件 math.h 定义了常量 M_PI。当我们打印这个常量时会得到什么？

```
1 /**************************
2 * PI -- Test program to see verify that
3 *     the value of "pi" in math.h is
4 *     correct.
5 **************************/
6 /* math.h defines M_PI */
7 #include <math.h>
8 #include <stdio.h>
9
10 int main()
11 {
12     printf("pi is %d\n", M_PI);
13     return (0);
14 }
```

(下一提示 198。答案 10。)

加州理工学院的某人编写了一个程序，在你登录时给你一个友好的问候。这是一个非常聪明的程序；部分逻辑查看作者的账户，以查看程序是否发布了新版本。如果有，程序会用较新版本替换自身。

有一天作者毕业了，他的账户被删除了。程序将其检测为错误条件，并立即发出了一条消息：

> ?LGNPFB 程序摔倒了，然后爆炸了。

### 第 65 个程序：暂时性精神错乱

有时会返回一个虚假的文件名。有时程序会核心转储。为什么？

```
1 /**********************************************************************
2 * full_test -- Test the full_name function *
3 ************************************************************************/
4 #define PATH "/usr/tmp"
5
6 /**********************************************************************
7 * full_name -- Given the name of a file,
8 * return a full path name.
9 *
10 * Returns: Absolute path to the file name.
11 ************************************************************************/
12 char *full_name(
13     const char name[] /* Base file name */
14 )
15 {
16     /* Full file name */
17     static char file_name[100];
18
19     strcpy(file_name, PATH);
20     strcat(file_name, "/");
21     strcat(file_name, name);
22     return (file_name);
23 }
24
25 int main()
26 {
27     /* Test the full_name function */
28     printf("Full name is %s\n",
29         full_name("data"));
30     return (0);
31 }
```

### 第 66 个程序：缓冲区通向虚无

程序员决定通过增大缓冲区大小来加速缓冲 I/O。通常这会使事情变得更快，但在这种情况下它使事情变得奇怪。为什么？

```
1 /********************************************************************
2 * buffer demo. Show how big buffers can speed *
3 * up I/O. *
4 **********************************************************************/
5 #include <stdio.h>
6
7 /* Nice big buffer */
8 #define BUF_SIZE (50 * 1024)
9
10 *********************************************************************
11 * print_stuff -- Print a bunch of stuff in a *
12 * big buffer. *
13 **********************************************************************/
14 void print_stuff(void)
15 {
16 // Buffer to hold the data
17 char buffer[BUF_SIZE];
18
19 // Printing counter.
20 int i;
21
22 /* Things go much faster with this */
23 setbuf(stdout, buffer);
24
25 for (i = 0; i < 10; ++i)
26 printf("Hello world\n");
27 }
28
29 int main()
30 {
31 print_stuff();
32 printf("That's all\n");
33 return (0);
34 }
```

### 第 67 个程序：让我们玩“藏问题”游戏

以下程序在 UNIX 上因浮点除法错误而核心转储。这令人困惑，因为我们没有执行浮点运算。

为了找到问题，我们插入了一些 printf 语句，并发现它发生在函数调用之前的某个位置。我们可以从中看出这一点，因为我们从未看到“starting”消息。

```
1 /**********************************************************************
2  * Compute a simple average. Because this
3  * takes a long time (?) we output some
4  * chatter as we progress through the system.
5  ***********************************************************************/
6 #include <stdio.h>
7
8 /**********************************************************************
9  * average -- Compute the average given the
10  *     total of the series and the number
11  *     of items in the series.
12  *
13  * Returns:
14  *
15  *     The average.
16 ***********************************************************************/
17 int average(
18     const int total,// The total of the series
19     const int count // The number of items
20 )
21 {
22     return (total/count);
23 }
24
25 int main()
26 {
27     int ave; // Average of the number
28
29     printf("Starting...");
30     ave = average(32, 0);
31     printf("...done\n");
32     printf("The answer is %d\n", ave);
33     return (0);
34 }
```

(下一提示 108。答案 68。)

### 第 68 个程序：计算错误

这里的任务是制作一个四功能计算器。用户应该输入一个运算符和一个数字，计算器就会开始工作。例如：

```
Enter operator and value: + 10
Total: 10
```

但事情并不如预期。

```
1 /********************************************************************
2  * calc -- Simple 4 function calculator.
3  *
4  * Usage:
5  *   $ calc
6  *   Enter operator and value: + 5
7  *
8  * At the end of each operation the accumulated
9  * results are printed.
10 *********************************************************************/
11 #include <stdio.h>
12 int main() {
13   char oper; /* Operator for our calculator */
14   int result; /* Current result */
15   int value; /* Value for the operation */
16
17   result = 0;
18   while (1) {
19     char line[100]; // Line from the user
20
21     printf("Enter operator and value:");
22
23     fgets(line, sizeof(line), stdin);
24     sscanf(line, "%c %d", oper, value);
25
26     switch (oper) {
27     case '+':
28       result += value; break;
29     case '-':
30       result -= value; break;
31     case '*':
32       result *= value; break;
33     case '/':
34        if (value == 0)
35            printf("Divide by 0 error\n");
36        else
37            result /= value;
38        break;
39    case 'q':
40        exit (0);
41    default:
42        printf("Bad operator entered\n"); break;
43    }
44    printf("Total: %d\n", result);
45    }
46 }
```

(下一提示 73。答案 95。)

一家公司遇到了一个问题。一些客户正在从其软件中删除公司名称和版权。程序员被要求想出一种方法来防止这种情况。因此，他们加入了一些代码来对版权进行校验和，如果结果不正确，他们就会发出一条错误消息：

> 致命错误：
> 水牛需要立即喂食
> 拨打 1-800-555-1234 寻求技术支持。

其想法是，这条错误消息会如此奇怪，以至于恶意者会打电话给技术支持来查明其含义。（它真正的意思是，“我非法修改了你的程序。”)




### 程序 69：求和问题

该程序旨在将三个数字 1、2 和 3 相加。但当我们运行它时，程序产生的结果是：

Sum is 1343432864

为什么？

```
1 /******************************************************************
2 * sum_test -- Test the sum function
3 ******************************************************************/
#include <stdio.h>

/******************************************************************
* sum -- Sum up three numbers
*
* Returns: The sum of the numbers.
******************************************************************/
int sum(i1, i2, i3)
{
    int i1;    /* The first number */
    int i2;    /* The second number */
    int i3;    /* The third number */

    return (i1 + i2 + i3);
}

int main()
{
    printf("Sum is %d\n", sum(1, 2, 3));
    return (0);
}
```

（下一提示 69。答案 94。）

"Yacc" 在很大程度上得益于一群极具启发性的用户，他们不断地推动我，超出了我的意愿，甚至常常超出我的能力，在他们无休止地寻求“又一个功能”的过程中。他们令人恼火地不愿意学习按我的方式做事，这
> 通常导致我按他们的方式行事；大多数时候，他们是对的。
>
> - S. C. Johnson，《Yacc 指南致谢》

### 程序 70：两个简单

为什么 2 + 2 = 5986？

```
1 /*************************************************************
2 * two_plus_two -- So what is 2+2 anyway?                   *
3 *************************************************************/
#include <stdio.h>

int main()
{
    /* Result of the addition */
    int answer = 2 + 2;

   printf("The answer is %d\n");
    return (0);
}
```

（下一提示 164。答案 85。）

在你的银行支票底部有一串数字，指示你的银行和账户号码。一个骗子在纽约开立了一个存有 5 美元的账户。然后他制作了自己的支票。这些支票与他的真实支票相同，只是银行号码被修改了，使其指向洛杉矶的一家银行。

接着，他在纽约又开立了另一个账户，并用一张 10,000 美元的支票作为初始存款。该支票进入自动分拣设备，计算机看到了洛杉矶的银行号码，并将支票送往洛杉矶。洛杉矶的银行发现这张支票不是给它的，于是将支票退回纽约的清算所。它再次进入自动分拣设备，计算机看到了洛杉矶银行的号码，并将其再次送回洛杉矶。

支票现在在纽约和洛杉矶之间来回循环，陷入了无尽的循环。当支票不断循环时，骗子去了他最初存入支票的银行，要求取出所有钱款。出纳员查询了最后一笔存款，发现是两周前的事，并假设支票已经兑现。毕竟，纽约支票只需几天就能送到正确的银行。于是出纳员给了骗子 10,000 美元，他便消失了。

几周后，支票磨损得太厉害，无法再放入自动分拣设备。于是它被人工分拣，最终送到了正确的银行。

（这被称为“大规模套利浮动资金”。）

### 程序 71：不同步

这里的任务是制作一个四功能计算器。用户应该输入一个运算符和一个数字，计算器就开始工作。例如：

```
Enter operator and value: + 10
Total: 10
```

但事情并不如预期。

```
1 /******************************************************************
2 * calc -- Simple 4 function calculator.
3 *
4 * Usage:
5 *   $ calc
6 * Enter operator and value: + 5
7 *
8 * At the end of each operation the accumulated
9 * results are printed.
******************************************************************/
#include <stdio.h>
#include <stdlib.h>
int main() {
  char oper; /* Operator for our calculator */
  int result; /* Current result */
  int value; /* Value for the operation */

  result = 0;
  while (1) {
  {
    printf("Enter operator and value:");
    scanf("%c %d", &oper, &value);

    switch (oper) {
    case '+':
      result += value;
      break;
    case '-':
      result -= value;
      break;
    case '*':
      result *= value;
      break;
case '/':
    if (value == 0)
        printf("Divide by 0 error\n");
    else
        result /= value;
    break;
case 'q':
    exit(0);
default:
    printf("Bad operator entered\n"); break;
}
printf("Total: %d\n", result);
}
}
```

（下一提示 224。答案 28。）

真正的程序员鄙视结构化编程。结构化编程是为那些强迫性神经质、过早如厕训练的人准备的。那些人戴着领带，在原本空荡荡的办公桌上仔细排列铅笔。

真正的程序员不带棕色纸袋午餐。如果自动售货机不卖，他们就不吃。自动售货机不卖蛋派。

### 程序 72：无尽之路

这个简单的程序用于将标准输入复制到标准输出。这是学生编写的第一个与 I/O 相关的程序之一。

```
1 /**********************************************************************
2 * copy -- Copy stdin to stdout. *
3 ***********************************************************************/
#include <stdio.h>

int main()
{
// Character to copy
char ch;

while ((ch = getchar()) != EOF)
{
putchar(ch);
}
return (0);
}
```

（下一提示 15。答案 63。）

> “构建软件设计有两种方法。一种是使其简单到显然没有缺陷，另一种是使其复杂到没有明显缺陷。”
>
> — C. A. R. Hoare

## 第 6 章：过早破损

C++ 预处理器为你提供了更多的语言灵活性。它也为你提供了许多全新的搞砸方式。

### 程序 73：无意义

sam 和 joe 的变量类型是什么？

```
1 /**********************************************************************
2  * Toy program that declares two variables                    *
3 ************************************************************************/
#define CHAR_PTR char *

int main()
{
    CHAR_PTR sam, joe;

   return (0);
}
```

（下一提示 298。答案 78。）

我曾参与研发第一台商用水射流切割机。这台机器本质上是一把巨大的水枪，利用高压水流切割网球鞋鞋垫。

由于这是有史以来制造的第一台，我们花了大量时间对其进行调试，大约一年。我们与购买它的网球鞋制造商达成协议：如果我们将切割好的零件寄回给他们，他们就会提供免费的原材料供我们测试。

大约一年里，我们一直在测试。为了获得一致的结果，我们几乎总是使用相同的测试尺寸：9 只右鞋。我们恭恭敬敬地将切割好的零件装箱寄给网球鞋制造商，以便他们用来制作鞋子。或者我们是这么想的。

在我们计划发货机器前大约一周，网球鞋工厂的某人给我们打来了电话。

网球鞋工厂：“你们就是那些不停给我们寄来全是‘9只右鞋’的人吗？”

我们：“是的。”

工厂：“终于找到你们了。我找你们找了一年。采购部没有你们任何切割件订单的记录，而且很难找到你们。”

我们：“有问题吗？”

工厂：“是的。你们知道吗？你们给我们寄来了 10,000 只右鞋，却没有一只左鞋？”

### 程序 74：总数错误

为什么下面的程序在第 16 行报告语法错误？第 16 行有什么问题？

```
1 /***********************************************************************
2 * gross -- Print out a table of 1 to 10 gross. *
3 ***********************************************************************/
// A gross is a dozen - dozen
#define GROSS (12 ** 2)

#include <iostream>

int main()
{
int i; // Index into the table

for (i = 1; i <= 10; ++i)
{
std::cout << i << " gross is " <<
(GROSS * i) << '\n';
}

return (0);
}
```

（下一提示 275。答案 79。）

编写无错误程序有两种方法。只有第三种方法有效。





### 程序 75：快速退出

ABORT 宏旨在发出错误消息并退出。
当出现问题时，程序应中止。

当有错误时，程序确实会退出。当没有错误时，它也会退出。事实上，无论发生什么，它都会退出。

为什么？

```
1 /********************************************************************
2 * Test the square_root function. *
3 ********************************************************************/
#include <iostream>
#include <math.h>

/********************************************************************
* ABORT -- print an error message and abort. *
********************************************************************/
#define ABORT(msg) \
std::cerr << msg << std::endl;exit(8);
/********************************************************************
* square_root -- Find the square root of the *
* value. *
* *
* Returns: *
* The square root. *
********************************************************************/
static int square_root(
const int value
) {
if (value < 0)
ABORT("Illegal square root");

return ((int(sqrt(float(value)))));
}

int main() {
int square; // A number that's square
int root; // The square root of the number

square = 5 * 5;
root = square_root(square);
}
    std::cout << "Answer is: " << root << '\n';
    return (0);
    }
```

(下一提示 33。答案 105。)

### 程序 76：双重麻烦

DOUBLE 宏旨在将其参数的值加倍。
测试程序打印出 1 到 5 的数字的 DOUBLE 值。然而出了问题。发生了什么？

```
1 /********************************************************************
2 * Double -- Print double table. *
3 * *
4 * Print the numbers 1 through 5 and their *
5 * doubles. *
6 ********************************************************************/
#include <iostream>

/********************************************************************
* DOUBLE -- Given a number return its double. *
********************************************************************/
#define DOUBLE(x) (x * 2)

int main()
{
int i; // Number to print and to double

for (i = 0; i < 5; ++i) {
std::cout << "The double of " << i+1 <<
" is " << DOUBLE(i+1) << std::endl;
}

return (0);
}
```

(下一提示 133。答案 46。)

> "C 编程语言——一种将汇编语言的灵活性与汇编语言的能力相结合的语言。"

### 程序 77：无值

以下程序无法编译，因为值未定义。我们从未使用变量 value，那么问题出在哪里？

```
1 /********************************************************************
2 * double -- Print a double table for the
3 * numbers 1 through 10.
4 ********************************************************************/
#include <iostream>

/********************************************************************
* DOUBLE -- Macro to double the value of a
* number.
********************************************************************/
#define DOUBLE (value) ((value) + (value))

int main()
{
    // Counter for the double list
    int counter;

    for (counter = 1; counter <= 10; ++counter)
    {
        std::cout << "Twice " << counter << " is " <<
            DOUBLE(counter) << '\n';
    }

    return (0);
}
```

(下一提示 118。答案 113。)

### 程序 78：误差范围

如果我们有一张宽 8.5 英寸的纸，并用 1 英寸作为页边距（每侧 1/2 英寸），我们还剩下多少可用空间？任何人都能看出结果是 7.5 英寸。但这个程序看待问题的方式不同。发生了什么？

```
1 /**********************************************************************
2 * paper_size -- Find the usable width on
3 * a page.
4 ***********************************************************************/
#define PAPER_WIDTH 8.5; // Width of the page
#define MARGIN 1.0; // Total margins
// Usable space on the page
#define USABLE PAPER_WIDTH -MARGIN;

#include <iostream>

int main()
{
// The usable width
double text_width = USABLE;

std::cout << "Text width is " <<
text_width << '\n';
return (0);
}
```

(下一提示 45。答案 82。)

在我的业余时间，我将冒险游戏移植到公司电脑上，并花了不少业余时间玩我的游戏。一天早上，我的经理把我叫到他的办公室。

"你把冒险游戏放到系统里了吗？"他问。

"我在业余时间做的，"我回答。

"哦，我不是在批评你，"他向我保证。"事实上，我想表扬你。自从这个项目开始以来，比尔（市场部负责人）每天都来拜访。他每天进来，摆弄软件，然后坚持要求更改。但在过去的一周里，他把所有时间都花在玩冒险游戏上，没有时间提出更改请求。我只是想感谢你让他别烦我。"

### 程序 79：平方交易

C++ 没有幂运算符，因此我们定义了自己的宏来计算 X^2。我们决定通过打印 1 到 10 的数字的平方来测试这个宏。但我们实际上打印了什么？

```
1 /**********************************************************************
2 * Print out the square of the numbers *
3 * from 1 to 10. *
4 ***********************************************************************/
#include <iostream>

/**********************************************************************
* macro to square a number. *
**********************************************************************/

10

#define SQR(x) ((x) * (x))

int main()
{
int number; // The number we are squaring

number = 1;

while (number <= 10) {
std::cout << number << " squared is " <<
SQR(++number) << std::endl;
}

return (0);
}
```

(下一提示 200。答案 88。)

### 程序 80：区域轰炸

我们需要计算矩形的面积。我们将顶部分为两部分，并有边长。但为什么下面的宏会报告错误的面积？

```
1 /***********************************************************************
2 * Find the area of a rectangle.  The top of   *
3 * the rectangle consists of two parts,        *
4 * cleverly called PART1 and PART2.            *
5 * The side is called SIDE.                    *
6 *                                           *
7 * So our rectangle looks like:                *
8 * <- TOP_PART1 ->|<--- TOP_PART2 -> |        *
9 * +--------------+------------------+ ^      *
10 * |              |                  |       *
11 * |              |                  |       *
12 * |              |                  |       *
13 * |              |                  | SIDE  *
14 * |              |                  |       *
15 * |              |                  |       *
16 * +--------------+------------------+ v      *
17 ***********************************************************************/
18

// First leg of top is 37 feet
#define TOP_PART1 37

// Second part of the top is 33 feet
#define TOP_PART2 33

// Total top size
#define TOP_TOTAL TOP_PART1 + TOP_PART2

#define SIDE 10      // 10 Feet on a side

// Area of the rectangle
#define AREA TOP_TOTAL * SIDE

#include <iostream>

int main() {
  std::cout << "The area is " <<
    AREA << std::endl;
  return (0);
}
```

(下一提示 28。答案 29。)

## 第 7 章：不成体统的类

当 Bjarne Stroustrup 发明 C++ 时，他不仅创造了一门伟大的编程语言，还创造了一门赋予程序员巨大能力的伟大语言。他还给程序员带来了一套全新的搞砸方式。多亏了他的努力，本章中的所有程序都成为可能。




### 程序 81：谢谢你，内存

为什么这个程序会泄漏内存？

```
1 /**********************************************************************
2 * play with a variable size stack class. *
3 ***********************************************************************/
4
5 /**********************************************************************
6 * stack -- Simple stack class *
7 *
8 * Member functions: *
9 * push -- Push data on to the stack *
10 * pop -- remove an item from the stack. *
11 ***********************************************************************/
12 class stack
13 {
14 private:
15 int *data; // The data
16 const int size; // The size of the data
17
18 // Number of items in the data
19 int count;
20 public:
21 // Create the stack
22 stack(
23 // Max size of the stack
24 const int _size
25 ):size(_size), count(0)
26 {
27 data = new int[size];
28 }
29 ~stack(void) {}
30 private:
31 // No copy constructor
32 stack(const stack &);
33
34 // No assignment operator
35 stack & operator = (const stack &);
36 public:
37 // Push something on the stack
38 void push(
39 // Value to put on stack
40 const int value
41 )
42 {
43     data[count] = value;
44     ++count;
45 }
46     // Remove an item from the stack
47     int pop(void)
48     {
49         --count;
50         return (data[count]);
51     }
52 };
53
54 int main()
55 {
56     stack a_stack(30);
57
58     a_stack.push(1);
59     a_stack.push(3);
60     a_stack.push(5);
61     a_stack.push(7);
62     return (0);
63 }
```

(下一提示 56。答案 32。)

### 程序 82：消失数组之谜

我们有一个简单的数组类和一个更简单的测试例程。然而不知何故，内存被损坏了。

```
1 /********************************************************************
2 * var_array -- Test variable length array *
3 * class. *
4 ********************************************************************/
5 #include <memory.h>
6 
7 /********************************************************************
8 * var_array -- Variable length array *
9 * Member functions: *
10 * operator [] -- Return a reference to *
11 * the item in the array. *
12 ********************************************************************/
13 
14 
15 class var_array
16 {
17 private:
18 int *data; // The data
19 const int size; // The size of the data
20 public:
21 // Create the var_array
22 var_array(const int _size):
23 size(_size)
24 {
25 data = new int[size];
26 memset(data, '\0',
27 size * sizeof(int));
28 }
29 // Destroy the var_array
30 ~var_array(void) {
31 delete []data;
32 }
33 public:
34 // Get an item in the array
35 int &operator [] (
36 // Index into the array
37 const unsigned index
38 )
39     {
40         return (data[index]);
41     }
42 };
43
44 /**********************************************************************
45  * store_it -- Store data in the var_array *
46 ***********************************************************************/
47 static void store_it(
48     // Array to use for storage
49     var_array test_array
50 )
51 {
52     test_array[1] = 1;
53     test_array[3] = 3;
54     test_array[5] = 5;
55     test_array[7] = 7;
56 }
57
58 int main()
59 {
60     var_array test_array(30);
61
62     store_it(test_array);
63     return (0);
}
```

(下一提示 189。答案 59。)

## 奥利文文档定律

90% 的时间，文档会丢失。在剩下的 10% 中，有 9% 的时间它是针对程序早期版本的，因此完全无用。那 1% 的时间你既有文档又有正确的文档修订版，它会用日语写成。

我把这个笑话讲给一位在摩托罗拉工作的同事听，他笑了几分钟，然后掏出他那本日文写的 Hitachi FORTRAN 手册。

### 程序 83：狂野输出

一名 C++ 学生想看看构造函数和析构函数是如何被调用的，于是他写了下面的程序。然而他学到的比预想的要多。问题出在哪里？

```
1 /********************************************************************
2 * Class tester. Test constructor / destructor *
3 * calling. *
4 *********************************************************************/
5 #include <iostream>
6
7 /********************************************************************
8 * tester -- Class that tells the world when *
9 * it's created and destroyed. *
10 *********************************************************************/
11 class tester {
12 public:
13 tester(void) {
14 std::cout <<
15 "tester::tester() called\n";
16 }
17 ~tester(void) {
18 std::cout <<
19 "tester::~tester() called\n";
20 }
21 };
22
23 static tester a_var; // Variable to test with
24
25 int main()
26 {
27 std::cout << "In main\n";
28 return (0);
29 }
```

(下一提示 157。答案 111。)

### 程序 84：构造工程

该学生想看看拷贝构造函数和 operator = 是何时被调用的，于是他写了这个程序。但结果让他惊讶。发生了什么？

```
1 #include <iostream>
2 /**********************************************************************
3 * trouble -- A class designed to store a
4 * single data item.
5 *
6 * Member function:
7 * put -- put something in the class
8 * get -- get an item from the class
9 ************************************************************************/
10 class trouble {
11 private:
12 int data; // An item to be stored
13 public:
14 trouble(void) { data = 0; }
15
16 trouble(const trouble &i_trouble) {
17 std::cout << "Copy Constructor called\n";
18 this = i_trouble;
19 }
20
21 trouble operator = (const trouble &i_trouble) {
22 std::cout << "= operator called\n";
23 data = i_trouble.data;
24 return (*this);
25 }
26
27 public:
28 // Put an item in the class
29 void put(const int value) {
30 data = value;
31 }
32
33 // Get an item from the class
34 int get(void) {
35 return (data);
36 }
37 };
38
39 int main() {
40 trouble first; // A place to put an item
41 first.put(99);
42 trouble second(first); // A copy of this space
43
44 std::cout << "Second.get " << second.get() << '\n';
45
46 return (0);
47 }
```

(下一提示 291。答案 109。)

真正的程序员不给代码写注释。如果写起来很难，理解起来也应该很难。

真正的程序员不画流程图。毕竟，流程图是文盲的文档形式。穴居人画流程图；看看这对他们有多大好处。

真正的程序员不打网球，也不做任何需要换衣服的运动。攀山可以，真正的程序员会穿着登山靴去上班，以防机房中间突然冒出一座山。

真正的程序员不用 BASIC 编写程序。事实上，没有程序员在青春期后还用 BASIC 写程序。

真正的程序员不写规格说明——用户应该觉得能拿到任何程序都已经很幸运了，并且接受他们得到的一切。

真正的程序员不给代码写注释。如果写起来很难，理解起来也应该很难。

真正的程序员不写应用程序；他们直接在裸机上编程。应用程序编程是给那些做不了系统编程的弱者准备的。

真正的程序员不吃奶油蛋卷。事实上，真正的程序员甚至不会拼写 quiche。他们吃 Twinkies 和四川菜。

### 程序 85：排队太久

这个程序创建了一个非常简单、结构良好的队列类。然而当我们使用它时，内存会被损坏。为什么？

```
1 /**********************************************************************
2 * test the variable length queue class. *
3 ************************************************************************/
4 #include <iostream>
5
6 /**********************************************************************
7 * queue -- Variable length queue class. *
8 *
9 * Member functions:
10 * queue(size) -- Create a queue that can *
11 * hold up to size elements. *
12 *
13 * get -- Return an item from the queue. *
14 * (Elements are gotten in First *
15 * In First Out (FIFO) order.) *
16 *
17 * put -- Add an item to the queue. *
18 *
19 * WARNING: No safety check is made to make *
20 * sure something is in the queue before *
21 * it is removed. *
22 ************************************************************************/
23 class queue
24 {
25 private:
26 int *data; // The data
27 int in_index; // Input index
28 int out_index; // Output index
29 int size; // # items in the queue
30
31 // Copy data from another queue to me.
32 void copy_me(
33 // Stack to copy from
34 const queue &other
35 )
36 {
37 int i; // Current element
38
39 for (i = 0; i < size; ++i) {
40 data[i] = other.data[i];
```




```cpp
}
//
// Inc_index -- Increment an
// index with wrapping
void inc_index(int &index)
{
++index;
if(index == size)
{
// Wrap
index = 0;
}
}

// Create a queue of the given size
queue(const int _size):
in_index(0), out_index(0), size(_size)
{
data = new int[size];
}

// Destructor
~queue(void) {}

// Copy constructor
queue(const queue &other):
in_index(other.in_index),
out_index(other.out_index),
size(other.size)
{
data = new int[size];
copy_me(other);
}
// Assignment operator
queue & operator = (const queue &other)
{
copy_me(other);
return (*this);
};

// Put an item on the queue
void put(
// Value to Put on the queue
const int value
)
{
data[in_index] = value;
inc_index(in_index);
}
// Return first element from the queue
int get(void)
{
    // Value to return
    int value = data[out_index];

    inc_index(out_index);
    return (value);
};

int main()
{
    // Queue to play around with
    queue a_queue(30);

    // Loop counter for playing with the queue
    int i;

    for (i = 0; i < 30; ++i)
        a_queue.put(i);

    // Create a new queue, same as the current one
    queue save_queue(20);
    save_queue = a_queue;

    std::cout << "Value is " <<
        a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    return (0);
}
```

### 程序 86：缺乏自我意识

以下程序旨在测试我们的简单数组。然而，存在一个问题，导致程序以意外的方式失败。

```cpp
1 /***********************************************************************
2 * array_test -- Test the use of the array class*
3 ************************************************************************/
4 #include <iostream>
5
6 /***********************************************************************
7 * array -- Classic variable length array class.*
8 *
9 * Member functions:
10 * operator [] -- Return an item
11 * in the array.
12 ************************************************************************/
13 class array {
14 protected:
15 // Size of the array
16 int size;
17
18 // The array data itself
19 int *data;
20 public:
21 // Constructor.
22 // Set the size of the array
23 // and create data
24 array(const int i_size):
25 size(i_size),
26 data(new int[size])
27 {
28 // Clear the data
29 memset(data, '\0',
30 size * sizeof(data[0]));
31 }
32 // Destructor -- Return data to the heap
33 virtual ~array(void)
34 {
35 delete []data;
36 data = NULL;
37 }
38 // Copy constructor.
39 // Delete the old data and copy
40     array(const array &old_array)
41     {
42         delete []data;
43         data = new int[old_array.size];
44
45         memcpy(data, old_array.data,
46                 size * sizeof(data[0]));
47     }
48     // operator =.
49     // Delete the old data and copy
50     array & operator = (
51             const array &old_array)
52     {
53         delete []data;
54         data = new int[old_array.size];
55
56         memcpy(data, old_array.data,
57                 size * sizeof(data[0]));
58         return (*this);
59     }
60     public:
61     // Get a reference to an item in the array
62     int &operator [](const unsigned int item)
63     {
64         return data[item];
65     }
66 };
67
68 /**********************************************************************
69  * three_more_elements --
70  *      Copy from_array to to_array and
71  *      put on three more elements.
72 ************************************************************************/
73 void three_more_elements(
74     // Original array
75     array to_array,
76
77     // New array with modifications
78     const array &from_array
79 )
80 {
81     to_array = from_array;
82     to_array[10] = 1;
83     to_array[11] = 3;
84     to_array[11] = 5;
85 }
86 int main()
87 {
array an_array(30); // Simple test array
an_array[2] = 2; // Put in an element
// Put on a few more
three_more_elements(an_array, an_array);
return(0);
}
```

(下一提示 8. 答案 75.)

IBM 约克敦高地研究中心的一位程序员遇到了一个问题。当他坐下时，一切正常。当他站起来时，计算机就失败了。这个问题很有趣，因为它完全可重复。当他站起来时，机器总是失败，而当他坐下时，它总是正常工作。这个问题毫无不稳定之处。

计算机办公室的人们感到困惑。毕竟，计算机怎么可能知道这个人是在站着还是坐着呢？各种理论被提出，例如静电、磁场，甚至是顽皮上帝的作为。

最可能的理论是地毯下有东西松动了。这是个不错的理论，但不幸的是，它不符合事实。松动的电线往往会导致间歇性问题，但这个问题却是 100% 可重复的。

最后，一位眼尖的工程师注意到了什么。当程序员坐下时，他盲打。当他站起来时，他使用找键敲击法。对键盘的仔细检查发现，两个键被调换了。当这位家伙坐下并盲打时，这没关系。但当他站起来并使用找键敲击法时，他被调换的键误导，输入了错误的数据。

当键帽被调换时，问题就消失了。

### 程序 87：异常中的异常

这个栈类设计得更加健壮，如果栈出现任何问题就会抛出异常。然而，测试程序仍然中止并核心转储。为什么？

```cpp
1 /**********************************************************************
2 * stack_test -- Yet another testing of a
3 * stack class.
4 ************************************************************************/
5 #include <iostream>
6
7 /**********************************************************************
8 * problem -- Class to hold a "problem". Used
9 * for exception throwing and catching.
10 *
11 * Holds a single string which describes the
12 * error.
13 ************************************************************************/
14 class problem
15 {
16 public:
17 // The reason for the exception
18 char *what;
19
20 // Constructor.
21 // Create stack with messages.
22 problem(char *_what):what(_what) {}
23 };
24
25 // Max data we put in a stack
26 // (private to the stack class)
27 const int MAX_DATA = 100;
28 /**********************************************************************
29 * stack -- Classic stack.
30 *
31 * Member functions:
32 * push -- Push an item on the stack.
33 * pop -- Remove an item from the stack.
34 *
35 * Exceptions:
36 * Pushing too much data on a stack or
37 * removing data from an empty stack
38 * causes an exception of the "problem"
39 * class to be thrown.
40 *
41 * Also if you don't empty a stack
42 * before you're finished, an exception
43 * is thrown.
44 ************************************************************************/
45 class stack {
46 private:
47 // The stack's data
48 int data[MAX_DATA];
49 // Number of elements
50 // currently in the stack
51 int count;
52
53 public:
54 // Constructor
55 stack(void) : count(0) {};
56
57 // Destructor -- Check for non
58 ~stack(void)
59 {
60 if (count != 0)
61 {
62 throw(
63 problem("Stack not empty"));
64 }
65 }
66
67 // Push an item on the stack
68 void push(
69 const int what // Item to store
70 )
71 {
72 data[count] = what;
73 ++count;
74 }
75
76 // Remove an item from the stack
77 int pop(void)
78 {
79 if (count == 0)
80 throw(
81 problem("Stack underflow"));
82 --count;
83 return (data[count]);
84 }
85 };
86
87 /**********************************************************************
88  * push_three -- Push three items onto a stack    *
89  *                                                *
90  * Exceptions:                                    *
91  *   If i3 is less than zero, a "problem"           *
92  *   class exception is thrown.                     *
93  ****************************************************/
94  static void push_three(
95      const int i1,      // First value to push
96      const int i2,      // Second value to push
97      const int i3       // Third value to push
98  )
99  {
100     // Stack on which to push things
101     stack a_stack;
102
103     a_stack.push(i1);
104     a_stack.push(i2);
105     a_stack.push(i3);
106
107     if (i3 < 0)
108         throw (problem("Bad data"));
109 }
110
111 int main(void)
112 {
113     try {
114         push_three(1, 3, -5);
115     } catch (problem &info) {
116
117         std::cout << "Exception caught: " <<
118             info.what << std::endl;
119
120         exit(8);
121     } catch (...) {
122
123         std::cout <<
124             "Caught strange exception " <<
125             std::endl;
126
127         exit(9);
128     }
129     std::cout << "Normal exit" << std::endl;
130     return (0);
131 }
```




### 程序 88：把文件归档！

由于某些脑残的程序要求，以下函数必须从 FILE 复制到 ostream。为什么它无法工作？

```
1 /********************************************************************
2 * copy -- Copy the input file to the output *
3 * file. *
4 ********************************************************************/
5 #include <cstdio>
6 #include <iostream>
7 #include <fstream>
8
9 /********************************************************************
10 * copy_it -- Copy the data *
11 * *
12 void copy_it(
13 FILE *in_file, // Input file
14 std::ostream &out_file // Output file
15 )
16 {
17 int ch; // Current char
18
19 while (1) {
20 ch = std::fgetc(in_file);
21 if (ch == EOF)
22 break;
23 out_file << ch;
24 }
25 }
26
27 int main()
28 {
29 // The input file
30 FILE *in_file = std::fopen("in.txt", "r");
31
32 // The output file
33 std::ofstream out_file("out.txt");
34
35 // Check for errors
36 if (in_file == NULL) {
37 std::cerr <<
38 "Error: Could not open input\n";
39 exit (8);
40 if (out_file.bad()) {
41     std::cerr <<
42     "Error: Could not open output\n";
43     exit (8);
44     }
45     // Copy data
46     copy_it(in_file, out_file);
47      
48     // Finish output file
49     std::fclose(in_file);
50     return (0);
51     }
```

(下一提示 10。答案 99。)

- "符号表已满 - 致命堆错误；请去当地 Apple 经销商处购买 RAM 升级"
- "字符串字面量过长（我允许你有 512 个字符，这比 ANSI 说的我应该允许的多 3 个）"
- "强制类型转换（cast）必须是标量；ANSI 3.3.4；第 39 页，第 10-11 行（我知道你不在乎，我只是想惹你）"
- "一行中错误太多（减少一些）"
- "不能将 void 类型强制转换为 void 类型（因为 ANSI 规范就是这么说的，就是这样）"
- "... 并且主说，‘看啊，switch 语句内部只能有 case 或 default 标签’""
- "在你程序的这个位置，typedef 名称完全让我感到惊讶"
- "‘Volatile’ 和 ‘Register’ 不可混合"
- "你不能修改常量、逆流而上、与美国国税局争论获胜，或让这个编译器满意"
- "这个联合体已经有一个完美的定义了"
- "嗯？"
- "不能随便摆弄 'void *'"
- "这个结构体已经有一个完美的定义了"
- "我们已经做过这个函数了"
- "这个标签是来自包含该标签的块之外的 goto 的目标，且该块带有初始化器的自动变量，而且你的窗口不够宽，无法读完这条完整的错误消息"
- "管我多疑吧，但在注释中发现 '/*' 让我感到可疑"

### 程序 89：就算我多疑，也不代表程序不是在针对我

为了说明 setjmp 库函数的一个问题，我创建了一个 v_string 类。此函数的测试代码（不包括 setjmp 问题）如下所示。

我现在总是尽量小心编码，以避免错误和内存泄漏。然而，这个程序却因为我太小心而失败。这是怎么回事？

```
1 /**********************************************************************
2 * Combine strings with a variable length
3 * string class.
4 ************************************************************************/
5 #include <iostream>
6 #include <cstring>
7
8 /**********************************************************************
9 * v_string -- variable length C style string
10 *
11 * Member functions:
12 * set -- set the value of the string.
13 * get -- get the data from the string.
14 *
15 ************************************************************************/
16 class v_string
17 {
18 public:
19 const char *data; // The data
20 // Default constructor
21 v_string(): data (NULL) {}
22 v_string(const char *const i_data) :
23 data (strdup(i_data))
24 {}
25 // Destructor
26 ~v_string(void)
27 {
28 // Note: delete works
29 // even if data is NULL
30 delete [] data;
31 data = NULL;
32 }
33 // Copy constructor
34 v_string(const v_string &old)
35 {
36 if (data != NULL)
37 {
38 delete[] data;
39 data = NULL;
40 }
41 data = strdup(old.data);
42 }
43 // operator =
44 v_string & operator = (
45 const v_string &old)
46 {
47 if (this == &old)
48 return (*this);
49
50 if (data != NULL)
51 {
52 delete[] data;
53 data = NULL;
54 }
55 if (old.data == NULL)
56 {
57 data = NULL;
58 return (*this);
59 }
60
61 data = strdup(old.data);
62 return (*this);
63 }
64 public:
65 // Set a value
66 void set(
67 // New string value
68 const char *const new_data
69 )
70 {
71 if (data != NULL)
72 {
73 delete [] data;
74 data = NULL;
75 }
76 data = strdup(new_data);
77 }
78
79     // Returns the value of the string
80     const char * const get(void) const
81     {
82         return (data);
83     }
84 };
85 /**********************************************************************
86  * operator + -- Combine two  v_strings                                *
87  ************************************************************************/
88 v_string operator + (
89     const v_string &first,    // First string
90     const v_string &second    // Second string
91 )
92 {
93     char tmp[100];        // Combined string
94
95     strcpy(tmp, first.get());
96     strcat(tmp, second.get());
97
98     // Strings put together
99     v_string together(tmp);
100    return (together);
101 }
102
103 /**********************************************************************
104  * combine -- Combine two strings and                                  *
105  *     print the result.                                               *
106  ************************************************************************/
107 static void combine(
108     const v_string &first,  // First string
109     const v_string &second  // Second string
110 )
111 {
112     v_string together; // Strings put together
113     together = first + second;
114
115     std::cout << "Combination " <<
116         together.get() << '\n';
117 }
118
119 int main()
120 {
121     // Strings to combine
122     v_string first("First:");
123     v_string second("Second:");
124     combine(first, second);
125     return (0);
126 }
```

(下一提示 65。答案 115。)

### 程序 90：像从圆木上滚下来一样容易

为了追踪内存泄漏，我们聪明的程序员决定通过重新定义全局函数，在 new 和 delete 中加入日志信息。虽然 C++ 允许这样做，但他的程序仍然会崩溃。为什么？

```
1 /******************************************************************
2 * simple debugging library that overrides the *
3 * standard new and delete operators so that we *
4 * log all results. *
5 ********************************************************************/
6 #include <iostream>
7 #include <fstream>
8 #include <cstdlib>
9
10 // Define the file to write the log data to
11 std::ofstream log_file("mem.log");
12
13 /******************************************************************
14 * operator new -- Override the system new so
15 * that it logs the operation. This is
16 * useful for debugging. *
17 *
18 * Note: We have verified that the real new
19 * calls malloc on this system. *
20 *
21 * Returns a pointer to the newly created area. *
22 ********************************************************************/
23 void *operator new(
24     // Size of the memory to allocate
25     const size_t size
26 )
27 {
28     // Result of the malloc
29     void *result = (void *)malloc(size);
30
31     log_file <<
32         result << " =new(" <<
33         size << ")" << std::endl;
34
35     return (result);
36 }
37 /********************************************************************
38 * operator delete -- Override the system
39 * delete to log the operation. This is
40 * useful for debugging.
41 *
42 * Note: We have verified that the real delete
43 * calls free on this system.
44 ********************************************************************/
45 void operator delete(
46 void *data // Data to delete
47 )
48 {
49 log_file << data << " Delete" << std::endl;
50 free (data);
51 }
52
53 // Dummy main
54 int main()
55 {
56 return (0);
57 }
```

(下一提示 212。答案 110。)

> 高级编程语言定律：让程序员能够用英语编写代码，你会发现程序员无法用英语写作。





### 程序 91：堆叠出错

在下面的程序中，我们定义了一个不安全的类 stack，以及它的更安全版本 safe_stack。我们的测试程序创建了一个包含五个栈的数组，并压入一些测试数据。它打印栈的大小。但结果并不符合我们的预期。

```
1 /**********************************************************************
2  * stack_test -- Test the use of the classes                           *
3  *     stack and safe_stack.                                           *
4  ************************************************************************/
5 #include <iostream>
6
7 // The largest stack we can use
8 // (private to class stack and safe_stack)
9 const int STACK_MAX = 100;
10
11 /**********************************************************************
12  * stack -- Class to provide a classic stack.                          *
13  *
14  * Member functions:                                                   *
15  *     push -- Push data on to the stack.                              *
16  *     pop -- Return the top item from the                             *
17  *            stack.                                                   *
18  *
19  * Warning: There are no checks to make sure                           *
20  *     that stack limits are not exceeded.                             *
21 ************************************************************************/
22 class stack {
23  protected:
24   int count; // Number of items in the stack
25   int *data; // The stack data
26  public:
27   // Initialize the stack
28   stack(void): count(0)
29   {
30    data = new int[STACK_MAX];
31   }
32   // Destructor
33   virtual ~stack(void) {
34    delete data;
35    data = NULL;
36   }
37  private:
38   // No copy constructor
39   stack(const stack &);
40   // No assignment operator
41   stack & operator = (const stack &);
42  public:
43   // Push an item on the stack
44   void push(
45   const int item    // Item to push
46   ) {
47   data[count] = item;
48   ++count;
49   }
50   // Remove the an item from the stack
51   int pop(void) {
52   --count;
53   return (data[count]);
54   }
55   // Function to count things in
56   // an array of stacks
57   friend void stack_counter(
58   stack stack_array[],
59   const int n_stacks
60   );
61 };
62
63 /**********************************************************************
64 * safe_stack -- Like stack, but checks for
65 * errors.
66 *
67 * Member functions: push and pop
68 * (just like stack)
69 ************************************************************************/
70 class safe_stack : public stack {
71 public:
72 const int max; // Limit of the stack
73 public:
74 safe_stack(void): max(STACK_MAX) {};
75 // Destructor defaults
76 private:
77 // No copy constructor
78 safe_stack(const safe_stack &);
79 // No assignment operator
80 safe_stack & operator =
81 (const safe_stack &);
82 public:
83 // Push an item on the stack
84 void push(
85     // Data to push on the stack
86     const int data
87     ) {
88     if (count >= (STACK_MAX-1)) {
89     std::cout << "Stack push error\n";
90     exit (8);
91     }
92     stack::push(data);
93     }
94     // Pop an item off the stack
95     int pop(void) {
96     if (count <= 0) {
97     std::cout << "Stack pop error\n";
98     exit (8);
99     }
100     return (stack::pop());
101     }
102 };
103
104 /**********************************************************************
105 * stack_counter -- Display the count of the
106 * number of items in an array of stacks. *
107 ************************************************************************/
108 void stack_counter(
109 // Array of stacks to check
110 stack *stack_array,
111
112 // Number of stacks to check
113 const int n_stacks
114 )
115 {
116 int i;
117
118 for (i = 0; i < n_stacks; ++i)
119 {
120 std::cout << "Stack " << i << " has " <<
121 stack_array[i].count << " elements\n";
122 }
123 }
124
125 // A set of very safe stacks for testing
126 static safe_stack stack_array[5];
127
128 int main()
129 {
130
131 stack_array[0].push(0);
132
133         stack_array[1].push(0);
134         stack_array[1].push(1);
135
136         stack_array[2].push(0);
137         stack_array[2].push(1);
138         stack_array[2].push(2);
139
140         stack_array[3].push(0);
141         stack_array[3].push(1);
142         stack_array[3].push(2);
143         stack_array[3].push(3);
144
145         stack_array[4].push(0);
146         stack_array[4].push(1);
147         stack_array[4].push(2);
148         stack_array[4].push(3);
149         stack_array[4].push(4);
150
151         stack_counter(stack_array, 5);
152         return (0);
153 }
```

(下一提示 296。答案 72。)

> 没有什么是通过足够运用蛮力和无知无法解决的。

### 程序 92：名字游戏

下面的程序会打印什么？

文件：first.cpp

```
#include <string>

// The first name of the key person
std::string first_name = "Bill";
```

文件：last.cpp

```
/********************************************************************
 * print_name -- Print the name of a person.                      *
 ********************************************************************/

#include <iostream>
#include <string>

// The first name
extern std::string first_name;

// The last name
std::string last_name = "Jones";

// The full name
std::string full_name =
    first_name + " " + last_name;

int main()
{
    // Print the name
    std::cout << full_name << std::endl;
    return (0);
}
```

(下一提示 244。答案 3。)

小数点后若干位，没人在乎了。

### 程序 93：无魔法

类 info 出现了奇怪的情况。你勇敢的作者被指派找出发生了什么。在摆弄了一番之后，我断定可能发生的情况是：某人得到了一个坏指针，并正在覆盖整个类。

为了试图找出类在哪里被覆盖，我在类数据的开头和结尾放置了几个魔数。我原本期望这些魔数在出错时会被修改。但我惊讶地发现，事情出错的时间比预期的要早得多。

那么，为什么类中的魔法会失效呢？

```
1 #include <stdlib.h>
2 #include <iostream>
3 #include <cstring>
4
5 /**********************************************************************
6 * info -- A class to hold information.                               *
7 *                                                                    *
8 * Note:                                                              *
9 *   Because someone is walking all over our                          *
10 *   memory and destroying our data, we                               *
11 *   have put two guards at the beginning                             *
12 *   and end of our class.  If someone                                *
13 *   messes with us these numbers will                                *
14 *   be destroyed.                                                    *
15 *                                                                    *
16 * Member functions:                                                  *
17 *   set_data -- Store a string in our data.                          *
18 *   get_data -- Get the data string.  *                              *
19 *   check_magic -- Check the magic numbers.  *                       *
20 **********************************************************************/
21 // Magic numbers for the start and end of the
22 // data in the class info
23 const int START_MAGIC = 0x11223344;
24 const int END_MAGIC = 0x55667788;
25 class info
26 {
27     private:
28     // Magic protection constant
29     const int start_magic;
30
31     // String to be stored
32     char data[30];
33
34     // Magic protection constant
35     const int end_magic;
36     public:
37     info(void):
38     start_magic(START_MAGIC),
39     end_magic(END_MAGIC)
40     {}
41
42     // Copy constructor defaults
43     // Assignment operator defaults
44     // Destructor defaults
45
46     // Store some data in the class
47     void set_data(
48     // Data to be stored
49     const char what[]
50     )
51     {
52     strcpy(data, what);
53     }
54
55     // Get the data from the class
56     char *get_data(void)
57     {
58     return (data);
59     }
60
61     // Verify that the magic
62     // numbers are correct
63     void check_magic(void)
64     {
65     if ((start_magic != START_MAGIC) ||
66     (end_magic != END_MAGIC))
67     {
68     std::cout <<
69     "Info has lost its magic\n";
70     }
71     };
72     };
73
74 /********************************************************************
```





```
75 * new_info -- Create a new version of the
76 * info class.
77 *
78 ************************************************************************/
79 struct info *new_info(void)
80 {
81 struct info *result; // Newly created result.
82 result = (struct info *)
83 malloc(sizeof(struct info));
84
85 // Make sure the structure is clear
86 memset(result, '\0', sizeof(result));
87
88 return (result);
89 }
90 int main()
91 {
92 // An info class to play with
93 class info *a_info = new_info();
94
95 a_info->set_data("Data");
96 a_info->check_magic();
97
98 return (0);
99 }
```

(下一提示 153。答案 98。)

脏话是所有程序员都懂的唯一语言。

### 程序 94：速度致死

new 和 delete 函数调用的代价很高。如果你想加速你的程序并且知道自己在做什么，可以重载它们并创建自己类特定的 new 和 delete。这位程序员就是这么做的。分配算法出奇地简单，但不知何故内存被损坏了。为什么？

```
1 /**********************************************************************
2 * bit_test -- Test out our new high speed
3 * bit_array.
4 ************************************************************************/
5 #include <iostream>
6 #include <memory.h>

7 // The size of a fast bit_array.
8 // (Private to fast bit_array)
9 const int BIT_ARRAY_MAX = 64; // Size in bits

10 // Number of bits in a byte
11 const int BITS_PER_BYTE = 8;

12 /**********************************************************************
13 * fast_bit_array -- A bit array using fast
14 * allocate technology.
15 *
16 * Member functions:
17 * get -- Get an element from the
18 * array.
19 * set -- Set the value of an element
20 * in the array.
21 * new -- used to quickly allocate a bit
22 * array.
23 * delete -- used to quickly deallocate
24 * a bit array.
25 ************************************************************************/
26 class fast_bit_array
27 {
28 protected:
29 // Array data
30 unsigned char
31 data[BIT_ARRAY_MAX/BITS_PER_BYTE];

32 public:

33 fast_bit_array(void)
34 {
35 memset(data, '\0', sizeof(data));
36 }
37 // Destructor defaults
38 private:
39 // No copy constructor
40 fast_bit_array(const fast_bit_array &);

41 // No assignment operator
42 fast_bit_array & operator =
43 (const fast_bit_array &);
44 public:
45 // Set the value on an item
46 void set(
47 // Index into the array
48 const unsigned int index,

49 // Value to put in the array
50 const unsigned int value
51 )
52 {
53 // Index into the bit in the byte
54 unsigned int bit_index = index % 8;

55 // Byte in the array to use
56 unsigned int byte_index = index / 8;

57 if (value)
58 {
59 data[byte_index] |=
60 (1 << bit_index);
61 }
62 else
63 {
64 data[byte_index] &=
65 ~(1 << bit_index);
66 }
67 }
68 // Return the value of an element
69 int get(unsigned int index)
70 {
71 // Index into the bit in the byte
72 unsigned int bit_index = index % 8;
73 // Byte in the array to use
74 unsigned int byte_index = index / 8;

75 return (
76 (data[byte_index] &
77 (1 << bit_index)) != 0);
78 }
79 // Allocate a new fast_bit_array
80 void *operator new(const size_t);

81 // Delete a fast bit array.
82 void operator delete(void *ptr);
83 };
84
85 /**********************************************************************
86 * The following routines handle the local *
87 * new/delete for the fast_bit_array. *
88 ************************************************************************/
89

90 // Max number of fast_bit_arrays we can use at once
91 const int N_FAST_BIT_ARRAYS = 30;

92 // If True, the bit array slot is allocated
93 // false indicates a free slot
94 static bool
95 bit_array_used[N_FAST_BIT_ARRAYS] = {false};

96 // Space for our fast bit arrays.
97 static char
98 bit_array_mem[N_FAST_BIT_ARRAYS]
99 [sizeof(fast_bit_array)];

100 // Handle new for "fast_bit_array".
101 // (This is much quicker than the
102 // system version of new)
103 /**********************************************************************
104 * fast_bit_array -- new *
105 * This is a high speed allocation routine for *
106 * the fast_bit_array class. The method used *
107 * for this is simple, but we know that only *
108 * a few bit_arrays will be allocated. *
109 * Returns a pointer to the new memory. *
110 ************************************************************************/
111

112 void *fast_bit_array::operator new(const size_t)
113 {
114 int i; // Index into the bit array slots

115 // Look for a free slot
116 for (i = 0; i < N_FAST_BIT_ARRAYS; ++i)
117 {
118 if (!bit_array_used[i])
119 {
120 // Free slot found, allocate the space
121 bit_array_used[i] = true;
122 return(bit_array_mem[i]);
123 }
124 }
125 std::cout << "Error: Out of local memory\n";
126 exit (8);
127 }

128 /**********************************************************************
129 * fast_bit_array -- delete
130 *
131 * Quickly free the space used by a
132 * fast bit array.
133 ************************************************************************/
134 void fast_bit_array::operator delete(
135 void *ptr // Pointer to the space to return
136 )
137 {
138 int i; // Slot index

139 for (i = 0; i < N_FAST_BIT_ARRAYS; ++i)
140 {
141 // Is this the right slot
142 if (ptr == bit_array_mem[i])
143 {
144 // Right slot, free it
145 bit_array_used[i] = false;
146 return;
147 }
148 }
149 std::cout <<
150 "Error: Freed memory we didn't have\n";
151 exit (8);
152 }

153 /**********************************************************************
154 * safe_bit_array -- A safer bit array.
155 *
156 * Like bit_array, but with error checking.
157 ************************************************************************/

158 class safe_bit_array : public fast_bit_array
159 {
160 public:
161 // Sequence number generator
162 static int bit_array_counter;

163 // Our bit array number
164 int sequence;

165 safe_bit_array(void)
166 {
167     sequence = bit_array_counter;
168     ++bit_array_counter;
169 };
170 // Destructor defaults
171 private:
172 // No copy constructor
173 safe_bit_array(const safe_bit_array &);

174 // No assignment operator
175 safe_bit_array & operator = (
176     const safe_bit_array &);

177 public:
178 // Set the value on an item
179 void set(
180 // Where to put the item
181     const unsigned int index,
182 // Item to put
183     const unsigned int value
184 )
185 {
186     if (index >= (BIT_ARRAY_MAX-1))
187     {
188         std::cout <<
189         "Bit array set error "
190         "for bit array #"
191         << sequence << "\n";
192         exit (8);
193     }
194     fast_bit_array::set(index, value);
195 }
196 // Return the value of an element
197 int get(unsigned int index)
198 {
199     if (index >= (BIT_ARRAY_MAX-1))
200     {
201         std::cout <<
202         "Bit array get error "
203         "for bit array #"
204         << sequence << "\n";
205         exit (8);
206     }
207 return (fast_bit_array::get(index));
229             }
230         };
231
232         // Sequence information
233         int safe_bit_array::bit_array_counter = 0;
234
235         int main()
236         {
237             // Create a nice new safe bit array
238             safe_bit_array *a_bit_array =
239                 new safe_bit_array;
240
241             a_bit_array->set(5, 1);
242             /* Return the bit_array to the system
243             delete a_bit_array;
244             return (0);
245         }
```

(下一提示 305。答案 56。)

> 足够高级的技术与魔法无法区分。
>
> —— 阿瑟·C·克拉克

### 程序 95：发送了错误的消息

为什么这个程序会产生奇怪的结果？

```
1 /**********************************************************************
2 * hello -- write hello using our message system *
3 * to the log file and the screen. *
4 ***********************************************************************/
5 #include <iostream>
6 #include <fstream>

7 // The log file
8 std::ofstream log_file("prog.log");

9 /**********************************************************************
10 * print_msg_one -- Write a message to the *
11 * given file. *
12 ***********************************************************************/
13 void print_msg_one(
14 // File to write the message to
15 std::ostream out_file,

16 // Where to send it
17 const char msg[]
18 ) {
19 out_file << msg << std::endl;
20 }

21 /**********************************************************************
22 * print_msg -- send a message to the console *
23 * and to the log file. *
24 ***********************************************************************/
25 void print_msg(
26 const char msg[] // Message to log
27 ) {
28 print_msg_one(std::cout, msg);
29 print_msg_one(log_file, msg);
30 }

31 int main()
32 {
33 print_msg("Hello World!");
34 return (0);
35 }
```



(下一提示 328。答案 40。)

### 程序 96：纯粹的乐趣

这个程序基于一个简单的想法。让 list 类处理链表，派生类处理数据。

但运行时它会崩溃。为什么？

```
1 /********************************************************************
2  * simple linked list test.
3  ********************************************************************/
4 #include <iostream>
5 #include <malloc.h>
6 #include <string>
//********************************************************************
8  * list -- Linked list class.
9  *     Stores a pointer to void so you can
10  *     stick any data you want to in it.
11  *
12  * Member functions:
13  *     clear -- clear the list
14  *     add_node -- Add an item to the list
15 ********************************************************************/
16 class list {
17 private:
18 /*
19  * Node -- A node in the linked list
20  */
21 class node {
22 private:
23 // Data for this node
24 void *data;
25
26 // Pointer to next node
27 class node *next;
28
29 // List class does the work
30 friend class list;
31
32 // Constructor defaults
33 // Destructor defaults
34
35 // No copy constructor
36 node(const node &);
37
38 // No assignment operator
39 node &operator = (const node &);
public:
    node(void) :
        data(NULL), next(NULL) {}
};
//--------------------------------
node *first;   // First node in the list

/*
 * Delete the data for the node.
 * Because we don't know what type of
 * data we have, the derived class does
 * the work of deleting the data
 * through the delete_data function.
 */
virtual void delete_data(void *data) = 0;
public:
// Delete all the data in the list
void clear(void) {
    while (first != NULL)
    {
        // Pointer to the next node
        class node *next;

        next = first->next;
        delete_data(first->data);
        delete first;
        first = next;
    }
}

// Constructor
list(void): first(NULL) {};

// Destructor. Delete all data
virtual ~list(void) {
    clear();
}

// Add a node to the list
void add_node(
    void *data   // Data to be added
) {
    class node *new_node;

    new_node = new node;
    new_node->data = data;
    new_node->next = first;
87             first = new_node;
88             }
89         };
90 /**********************************************************************
91  * string_list -- A linked list containing
92  *              strings.
93  *
94  * Uses the list class to provide a linked list
95  * of strings.
96  *
97  * Member functions:
98  *     add_node -- Adds a node to the list.
99  ************************************************************************/ 
100 class string_list : private list
101 {
102     private:
103         // Delete a node
104         void delete_data(
105             void *data        // Data to delete
106         ) {
107             free(data);
108             data = NULL;
109         }
110     public:
111         // Add a new node to the list
112         void add_node(
113             // String to add
114             const char *const data
115         ) {
116             list::add_node((void *)strdup(data));
117         }
118 };
119
120 int main()
121 {
122     // List to test things with
123     string_list *the_list = new string_list;
124
125     the_list->add_node("Hello");
126     the_list->add_node("World");
127
128     delete the_list;
129     the_list = NULL;
130
131     return (0);
132 }
```

## 第 8 章：专家困惑

欢迎来到本书最艰难的部分之一。本节中的几个程序旨在难倒即使是最资深的 C 或 C++ 程序员。你可能以为自己了解编程的一切，但接下来提出的问题都是最艰难、最困难的问题。

本章只有三个问题。如果你解出一个，可以自称专家。解出两个，我会感到惊讶。解出全部三个，你可以自称冠军。

### 程序 97：再次问候

下面的程序打印什么？

```
1 /********************************************************************
2 * Normally I would put in a comment explaining *
3 * what this program is nominally used for. *
4 * But in this case I can figure out no *
5 * practical use for this program. *
6 *********************************************************************/
7 #include <stdio.h>
8 #include <unistd.h>
9 #include <stdlib.h>
10
11 int main()
12 {
13 printf("Hello ");
14 fork();
15 printf("\n");
16 exit(0);
17 }
```

(下一提示 214。答案 50。)

莎士比亚给我们留下了古老的问题：“生存还是毁灭？”计算机科学给出了答案：“FF”。

```
0x2B | ~0x2B == 0xFF
```

### 注意

大多数时候，当我向非技术人员讲这个笑话时，他们只是奇怪地看着我。技术人员倾向于思考一分钟，然后说：“你说得对。”大约一百人中只有一个人会真的笑。

### 程序 98：抗调试

程序员有一个巧妙的想法。他会把一堆代码放在一个：

```
if (debugging)
```

语句中。然后他会运行程序，当他想要调试输出时，他会使用交互式调试器将 debugging 从 0 改为 1。但他的代码即将让他大吃一惊。

```
1 /********************************************************************
2 * Code fragment to demonstrate how to use the *
3 * debugger to turn on debugging. All you *
4 * have to do is put a breakpoint on the "if" *
5 * line and change the debugging variable. *
6 ********************************************************************/
7 extern void dump_variables(void);
8
9 void do_work()
10 {
11 static int debugging = 0;
12
13 if (debugging)
14 {
15 dump_variables();
16 }
17 // Do real work
18 }
```

(下一提示 147。答案 84。)

在 UNIX 操作系统下，创建文件很容易。
因此，用户倾向于创建大量文件，占用大量
文件空间。据说，所有 UNIX 系统中唯一标准的
东西就是每日消息，告诉用户清理他们的文件。

> — Early UNIX administrator's guide
> ——早期 UNIX 管理员指南

### 程序 99：幽灵文件

我们的目录中没有名为 `delete.me` 的文件。那么为什么这个程序一直告诉我们要删除它？

```
/********************************************************************
 * delete_check -- Check to see if the file                           *
 * delete.me exists and tell the user                                 *
 * to delete it if it does.                                           *
 ********************************************************************/

#include <iostream>
#include <unistd.h>
#include <cstdio>

int main()
{
    // Test for the existence of the file
    if (access("delete.me", F_OK)) {
        bool remove = true;
    }
    if (remove) {
        std::cout <<
            "Please remove 'delete.me'\n";
    }
    return (0);
}
```

(下一 [提示 98.](https://example.com/hint98). [答案 35.](https://example.com/answer35).)

> Wherein I spake of most disastrous changes,
> Of moving accidents by flood and field,
> Of hair-breath 'scapes i' the imminent deadly breath.
> 
> - Shakespeare, on porting programming
>
> Bloody instruction which, being learned, return to plague the inventor.
> 
> - Shakespeare, on maintenance programming
> 
> 我谈及最灾难性的变化，
> 水陆之上的惊险意外，
> 惊险逃亡于致命气息之中。
> 
> ——莎士比亚，论移植编程
>
> 血腥的教导，一旦学会，便会回头困扰发明者。
> 
> ——莎士比亚，论维护编程

## 第 9 章：移植之路通向地狱

C++ 应该是一种可移植语言。“应该是”这个词很美妙：它解释了我们如何能够找到本章的所有程序。

### 程序 100：前往里约

Rio 是一款 MP3 音乐播放器。我为这个设备编写了一些 Linux 软件。
每个数据块以一个 16 字节的控制结构结束。
我仔细布局了 struct 语句，以确保块结构正确，但当我测试程序时，我的 Rio 却不断
丢失块。

到底发生了什么？

```
/********************************************************************
* A small part of a set of routines to
* download music to a RIO mp3 player.
*
* Full sources for the original can be found
* at http://www.oualline.com.
*
* This just tests the writing of the end of
* block structure to the device.
********************************************************************/
#include <stdio.h>
/*
* The 16 byte end of block structure for a Rio.
* (We'd label the fields if we knew what they
* were.)
*/
struct end_block_struct
{
    unsigned long int next_512_pos;    // [0123]
    unsigned char next_8k_pos1;        // [4]
    unsigned char next_8k_pos2;        // [5]
    unsigned long int prev_251_pos;    // [6789]
    unsigned char prev_8k_pos1;        // [10]
    unsigned char prev_8k_pos2;        // [11]
    unsigned short check_sum;          // [12,13]
    unsigned short prev_32K_pos;       // [14,15]
};
*/
```



33 * Macro to print offset of the
34 * field in the structure
35 */
36 #define OFFSET(what) \
37 printf(#what " %d\n", (int)&ptr->what);
38
39 int main()
40 {
41 // A structure for debugging the structure
42 struct end_block_struct *ptr = NULL;
43
44 printf("Structure size %d\n",
45 sizeof(end_block_struct));
46 OFFSET(next_512_pos);
47 OFFSET(next_8k_pos1);
48 OFFSET(next_8k_pos2);
49
50 OFFSET(prev_251_pos);
51 OFFSET(prev_8k_pos1);
52 OFFSET(prev_8k_pos2);
53
54 OFFSET(check_sum);
55 OFFSET(prev_32K_pos);
56 return (0);
57 }

(下一提示 343。答案 103。)

某所大型大学将其课程安排计算机化。一些课程标题必须缩写，以符合计算机施加的长度限制。大多数课程缩写得不错，然而“人类性学，中级课程”变成了“性学中级课程”。

### 程序 101：无返回点

为什么下面的程序在 UNIX 上写出正确的文件，而在 Microsoft Windows 上写出错误的文件？该程序写出 128 个字符，但 Microsoft Windows 中包含 129 个。为什么？

```
1 /***************************************************************
2 * Create a test file containing binary data. *
3 ****************************************************************/
4 #include <iostream>
5 #include <fstream>
6 #include <stdlib.h>
7
8 int main()
9 {
10 // current character to write
11 unsigned char cur_char;
12
13 // output file
14 std::ofstream out_file;
15
16 out_file.open("test.out", std::ios::out);
17 if (out_file.bad())
18 {
19 std::cerr << "Can not open output file\n";
20 exit (8);
21 }
22
23 for (cur_char = 0;
24 cur_char < 128;
25 ++cur_char)
26 {
27 out_file << cur_char;
28 }
29 return (0);
30 }
```

(下一提示 349。答案 5。)

人难免犯错；要想真正搞砸，你需要一台电脑。要想让事情持续搞砸，你需要一个官僚体系。

### 程序 102：飞速前行

在大多数 UNIX 系统上，该程序可正常工作。在 MS-DOS 上，则不行。为什么？

```
1 /********************************************************************
2  * Check a couple of zip codes. *
3  *********************************************************************/
4 #include <iostream>
5 
6 int main()
7 {
8   // A couple of zip codes
9   const int cleveland_zip = 44101;
10  const int pittsburgh_zip = 15201;
11 
12  if (cleveland_zip < pittsburgh_zip)
13  {
14   std::cout <<
15   "Cleveland < Pittsburgh (Wrong)\n";
16  }
17  else
18  {
19   std::cout <<
20   "Pittsburgh < Cleveland (Right)\n";
21  }
22 
23   return (0);
24 }
```

(下一提示 104。答案 104。)

一位程序员曾为一家银行开发过一封信生成程序。银行想要向其最富有的 1,000 名客户发送一封特殊的个性化信件。不幸的是，该程序员没有充分调试他的代码。更糟糕的是，银行没有检查第一批信件。

结果：最富有的 1,000 名客户都收到了一封以“亲爱的富有的混蛋”开头的信。

## 第 10 章：一些可用程序

程序员喜欢技巧。在本章中，我们将看看一些使用极其巧妙技巧来完成工作的可用程序。

关于这些算法的一个有趣之处是，在实际中，它们全部完全没有注释，从而给所有后来的程序员一个自己琢磨的机会。现在轮到你了。

### 程序 103：快速切换

以下操作的最快方法是什么：

```
The variable i has the value 2 or 1. If i is 2 change it to 1. If i is 1 change it to 2.
```

(下一提示 134。答案 48。)

每年都有一个名为“混淆 C 竞赛”的比赛。参赛者试图想出如何编写尽可能困难和难以阅读的程序。毕竟，他们是程序员，并且知道即使在最好的情况下，程序也很难理解。这个比赛给了他们一个在最糟糕的情况下理解程序的机会。

一些奖项有有趣的标题：

- 以复杂方式完成简单任务最佳奖。
- 以复杂方式完成非简单任务最佳奖。
- 最难读代码奖。
- 最令人困惑的全面奖。
- 最像键盘随机敲击奖。
- 最滥用规则奖。
- 最奇怪源代码布局奖。
- 最滥用 ANSI C 奖。

### 程序 104：无特殊之处

下面子程序中那个奇怪的 if 语句有什么用途？它看起来完全没用：

```
1 /**********************************************************************
2 * sum_file -- Sum the first 1000 integers in 
3 * a file.
4 ***********************************************************************/
5 #include <iostream>
6 #include <fstream>
7 /**********************************************************************
8 * get_data -- Get an integer from a file.
9 *
10 * Returns: The integer gotten from the file
11 ***********************************************************************/
12 int get_data(
13 // The file containing the input
14 std::ifstream &in_file
15 ) {
16 int data; // The data we just read
17 static volatile int seq = 0; // Data sequence number
18
19 ++seq;
20 if (seq == 500)
21 seq = seq; // What's this for?
22
23 in_file.read(&data, sizeof(data));
24 return (data);
25 }
26
27 int main() {
28 int i; // Data index
29 int sum = 0; // Sum of the data so far
30
31 // The input file
32 std::ifstream in_file("file.in");
33
34 for (i = 0; i < 1000; i++) {
35 sum = sum + get_data(in_file);
36 }
37
38 std::cout << "Sum is " << sum << '\n';
39 return (0);
40 }
```

(下一提示 175。答案 81。)

### 程序 105：挥动旗帜

巧妙技巧的问题之一是，太多程序员不加任何注释来告诉你发生了什么。下面是我在 UNIX stty 命令中发现的一些代码的重现。发生了什么？

```
1 #include <stdio.h>
2 
3 int main()
4 {
5     int flags = 0x5;    // Some sample flags
6 
7     printf("-parity\n" + ((flags & 0x1) != 0));
8     printf("-break\n"   + ((flags & 0x2) != 0));
9     printf("-xon\n"     + ((flags & 0x4) != 0));
10    printf("-rts\n"     + ((flags & 0x8) != 0));
11    return (0);
12 }
```

(下一提示 301。答案 108。)

### 维护程序员之歌

我再次踏上那条孤独的黑暗之路
进入他人那无法理解的代码
穿过 "if" 和 "switch" 和 "do" 和 "while"
它们蜿蜒曲折绵延数英里
充满陷阱和技巧的巧妙代码
你必须发现它如何运转
然后我浮现出来，再次问道，
“这他妈的程序到底做什么？”

## 第 11 章：多线程、嵌入式——令人生畏

### 概述

当 NASA 试图发射第一架航天飞机时，他们将航天飞机推出到发射台，让宇航员上船，并开始倒计时。然后计算机报告自检失败。他们一遍又一遍地试图找出问题所在。最终，他们不得不取消发射。

问题最终被追溯到一个竞态条件，每次系统启动时发生的概率为 64 分之 1。

不得不处理多进程和嵌入式系统的程序员有自己的一套需要担心的问题。这些问题通常比普通错误更难找到，因为错误是随机发生的，而且 bug 可能会抵御测试的发现。此外，看起来完全良好合理的代码可能包含隐藏错误。

本章专门讨论困扰嵌入式程序员的那些晦涩、随机和恶劣的 bug。

### 程序 106：清理垃圾

我们有一个由 in_port_ptr 指向的内存映射输入端口。该设备最多可以缓冲三个字符。为了初始化设备，我们需要清空缓冲区并清除任何旧垃圾。这就是这个函数应该做的事情。但有时它不起作用。为什么？

```
1 /**********************************************************************
2 * clear_port -- Clear the input port. *
3 ***********************************************************************/

5 // Input register
6 char *in_port_ptr = (char *)0xFFFFFEE0;
7
8 // Output register
9 char *out_port_ptr = (char *)0xFFFFFEE1;
10
11 /**********************************************************************
12 * clear_input -- Clear the input device by *
13 * reading enough characters to empty the *
14 * buffer. (It doesn't matter if we read *
15 * extra, just so long as we read enough.) *
16 ***********************************************************************/
17 void clear_input(void)
18 {
19 char ch; // Dummy character
20
21 ch = *in_port_ptr; // Grab data
22 ch = *in_port_ptr; // Grab data
23 ch = *in_port_ptr; // Grab data
24 }
```

(下一提示 129。答案 9。)

程序优化的第一条规则：

不要做。

程序优化的第二条规则：

暂时不要做。





### Program 107: 更好的垃圾收集器

We've fixed Program 106 by adding the keyword "volatile." But things still don't work right.

```c
/**********************************************************************
 * clear_port -- Clear the input port. *
 **********************************************************************/
// Input register
const char *volatile in_port_ptr =
(char *)0xFFFFFFE0;

// Output register
// const char *volatile out_port_ptr =
(char *)0xFFFFFFE1;

/**********************************************************************
 * clear_input -- Clear the input device by *
 * reading enough characters to empty the *
 * buffer. (It doesn't matter if we read *
 * extra, just so long as we read enough.) *
 ***********************************************************************/
void clear_input(void)
{
char ch; // Dummy character

ch = *in_port_ptr; // Grab data
ch = *in_port_ptr; // Grab data
ch = *in_port_ptr; // Grab data
}
```

(下一个提示 336。答案 61。)

A user called up technical support with a big problem. The technician tried for several hours to fix the problem over the phone but failed, so he asked the user to send him a copy of his disk. The next day, by Federal Express a letter arrived for the technician containing a photocopy of the disk. The user wasn't completely dumb: He knew that he had a two-sided disk, so he copied both sides.

Oddly enough, the technician was able to figure out what the problem was from the photocopy. Turns out the user had the wrong version of the software.

### Program 108: 短时间

The programmer needed to create a precise short delay in his program. He discovered that if he did 1,863 multiplies, that would create the correct delay. This fact has been turned into the following subroutine. But in some circumstances, the function fails. Why?

```c
/******************************
 * bit_delay -- Delay one bit time for
 * serial output.
 *
 * Note: This function is highly system
 * dependent. If you change the
 * processor or clock it will go bad.
 ********************************/
void bit_delay(void)
{
int i; // Loop counter
int result; // Result of the multiply

// We know that 1863 multiplies delay
// the proper amount
for (i = 0; i < 1863; ++i)
{
result = 12 * 34;
}
}
```

(下一个提示 342。答案 16。)

A real comment from one of my first programs.

> C----------------------------------------
> C 这个程序的工作方式与 PLOT10 类似，只不过它处理的是
> C 公制数据文件（MDF）。我之所以没有在 PLOT10 中添加新
> C 格式，是因为 PLOT10 过于复杂，我
> C 看不懂它。
> C
> C 我完全不知道输入单位是什么，也不知道
> C 输出单位是什么，但我知道如果除以
> C 3，绘图的大小看起来差不多合适。
> C----------------------------------------

### Program 109: 再谈短时间

The programmer attempted to fix Program 108 by changing the multiplication factors to variables. But the loop is still too short. What's happening?

```c
/********************************************************************
 * bit_delay -- Delay one bit time for
 * serial output.
 *
 * Note: This function is highly system
 * dependent. If you change the
 * processor or clock it will go bad.
 ********************************************************************/
void bit_delay(void)
{
int i; // Loop counter
int result; // Result of the multiply

// Factors for multiplication
int factor1 = 12;
int factor2 = 34;

// We know that 1863 multiplies
// delay the proper amount
for (i = 0; i < 1863; ++i)
result = factor1 * factor2;
}
```

(下一个提示 107。答案 89。)

I once received a cross-referencing program written in German. I had a translator work on it who knew German, but not programming. She translated "is called by" as "is shouted at."

### Program 110: 短时间 III

Program 109 has been fixed. Now the delay is closer to what we expect. Not exactly what we expect, but close. What's happening now?

```c
/********************************************************************
 * bit_delay -- Delay one bit time for
 *     serial output,
 *
 * Note: This function is highly system
 * dependent. If you change the
 * processor or clock it will go bad.
 ********************************************************************/
void bit_delay(void)
{
    int i;     // Loop counter
    volatile int result;// Result of the multiply

    // Factors for multiplication
    int factor1 = 12;
    int factor2 = 34;

    // We know that 1863 multiplies
    // delay the proper amount
    for (i = 0; i < 1863; ++i)
    {
        result = factor1 * factor2;
    }
}
```

(下一个提示 95。答案 39。)

n is equal to 2 for sufficiently large values of n.

### Program 111: 赛道上的颠簸

This program starts two threads. One reads data into a buffer, and one writes the data to a file.

But the data gets corrupted sometimes. Why?

```c
/**********************************************************************
 * Starts two threads
 *
 * 1) Reads data from /dev/input and puts
 *    it into a buffer.
 *
 * 2) Takes data from the buffer and
 *    writes the data to /dev/output.
 *
 ***********************************************************************/
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <unistd.h>
#include <sys/fcntl.h>

static const int BUF_SIZE = 1024; // Buffer size
static char buffer[BUF_SIZE]; // The data buffer

// Pointer to end of buffer
static char *end_ptr = buffer + BUF_SIZE;

// Next character read goes here
static char *in_ptr = buffer;

// Next character written comes from here
static char *out_ptr = buffer;

static int count = 0; // Number of characters in the buffer

/***********************************************************************
 * reader -- Read data and put it in the global *
 * variable buffer. When data is *
 * installed the variable count is *
 * incremented and the buffer pointer *
 * advanced. *
 ***********************************************************************/
static void *reader(void *) {
// File we are reading
int in_fd = open("/dev/input", O_RDONLY);

while (1) {
char ch; // Character we just got
while (count >= BUF_SIZE)
    sleep(1);

read(in_fd, &ch, 1);
++count;
*in_ptr = ch;
++in_ptr;
if (in_ptr == end_ptr)
    in_ptr = buffer;
}
}

/************************************************************************
 * writer -- Write data from the buffer to *
 * the output device. Gets the data *
 * from the global buffer. Global variable *
 * count is decrement for each character *
 * taken from the buffer and the buffer *
 * pointer advanced. *
 ************************************************************************/
static void writer(void)
{
// Device to write to
int out_fd = open("/dev/output", O_RDONLY);
while (1) {
    char ch;         // Character to transfer
    while (count <= 0)
        sleep(1);
    ch = *out_ptr;
    --count;
    ++out_ptr;
    if (out_ptr == end_ptr)
        out_ptr = buffer;
    write(out_fd, &ch, 1);
}
}

int main() {
int status; /* Status of last system call */
/* Information on the status thread */
pthread_t reader_thread;
status = pthread_create(&reader_thread, NULL, reader, NULL);
if (status != 0) {
    perror("ERROR: Thread create failed:\n ");
99         exit (8);
100     }
101
102     writer ();
103     return (0);
104 }
```

(下一个提示 222。答案 92。)

Over the years system installers have developed many different ways to string cables above false ceilings. One of the more innovative is the "small dog" method. One person takes a small dog, ties a string to its collar, and puts the dog in the ceiling. The owner then goes to the spot where they want the cable to come out and calls the dog. Dog runs to owner. They attach a cable to the string and pull it through, and the cable is installed.





### 程序 112：赶紧等待

出于某种原因，这个程序运行一段时间后就停止了：

```c
1 #include <cstdio>
2 #include <stdlib.h>
3 #include <pthread.h>
4 #include <sys/fcntl.h>
5
6 // Resource protection mutexes
7 static pthread_mutex_t resource1 =
8 PTHREAD_MUTEX_INITIALIZER;
9
10 static pthread_mutex_t resource2 =
11 PTHREAD_MUTEX_INITIALIZER;
12
13 /*********************************************************************
14 * A couple of routines to do work. Or they *
15 * would do work if we had any to do. *
16 *********************************************************************/
17 static void wait_for_work(void) {} // Dummy
18 static void do_work(void) {} // Dummy
19
20 /*********************************************************************
21 * process_1 -- First process of two. *
22 * *
23 * Grab both resources and then do the work *
24 *********************************************************************/
25 static void *process_1(void *)
26 {
27 while (1) {
28 wait_for_work();
29
30 pthread_mutex_lock(&resource1);
31 pthread_mutex_lock(&resource2);
32
33 do_work();
34
35 pthread_mutex_unlock(&resource2);
36 pthread_mutex_unlock(&resource1);
37 }
38 }
39
40 /*********************************************************************
41 * process_2 -- Second process of two. *
42 *
43 * Grab both resources and then do the work.
44 *     (but slightly different work from
45 *     process_1)
46 *
47 ****************************************************************************************/
48 static void process_2(void)
49 {
50     while (1) {
51         wait_for_work();
52         pthread_mutex_lock(&resource2);
53         pthread_mutex_lock(&resource1);
54         do_work();
55         pthread_mutex_unlock(&resource1);
56         pthread_mutex_unlock(&resource2);
57     }
58 }
59 
60 int main()
61 {
62     int status; /* Status of last system call */
63
64 /* Information on the status thread */
65 pthread_t thread1;
66
67 status = pthread_create(&thread1,
68                     NULL, process_1, NULL);
69
70 if (status != 0) {
71     perror
72         "ERROR: Thread create failed:\n ");
73     exit (8);
74 }
75
76 process_2();
77 return (0);
78 }
```

### 程序 113：旗帜飘扬

这个程序包含 UNIX 终端驱动程序的一小部分。（UNIX 终端驱动程序使用大量的标志。）

当这段代码被移植到 Celerity C1000 计算机时，我们开始遇到问题。大约每周一次，标志会神秘地被设置或清除。你能发现发生了什么吗？

```c
1 /***********************************************************************
2  * flag -- Demonstrate the use of flag setting   *
3  *   and clearing.  This is a demonstration    *
4  *   program that does not run in real life.   *
5  *   But it is a good example of a very tiny   *
6  *   part of the code in a terminal driver.    *
7  ************************************************************************/
8 #include <cstdio>
9 #include <stdlib.h>
10 #include <pthread.h>
11
12 const char XOFF = 'S' - '@';// Turns off output
13 const char XON = 'Q' - '@'; // Turns on output
14
15 static int flags = 0; // State flags
16
17 // ^
18 // ^S in effect
19 const int STOP_OUTPUT = (1 << 0);
20
21 // CD is present
22 const int CD_SIGNAL = (1 << 1);
23
24 /***********************************************************************
25  * read_ch -- read a single character.   *
26  * Returns the character read.   *
27  ************************************************************************/
28 static char read_ch(void)
29 {
30   // Dummy function
31   return ('x');
32 }
33
34 /***********************************************************************
35
36  * write_ch -- write a character to the output  *
37  *  (Whatever that is.)                                    *
38  ***************************************************************************/
39 static void write_ch(const char ch)
40 {
41    // Dummy function
42 }
43 /***************************************************************************/
44  * do_input -- handle the reading and                                    *
45  *  processing of characters.                                            *
46  ***************************************************************************/
47 static void *do_input(void *)
48 {
49   while (1)
50   {
51     char ch;         // Character we just read
52
53     ch = read_ch();
54
55     switch (ch) {
56     case XOFF:
57       flags |= STOP_OUTPUT;
58       break;
59     case XON:
60       flags &= ~STOP_OUTPUT;
61       break;
62     default:
63       write_ch(ch);
64       break;
65     }
66   }
67 }
68 /***************************************************************************/
69  * wait_for_cd_change -- wait for the CD signal                          *
70  *  to change and return the value of the                                *
71  *  signal.                                                                *
72  ***************************************************************************/
73 static int wait_for_cd_change(void)
74 {
75   // Dummy
76   return (1);
77 }
78 /***************************************************************************/
79  * do_signals -- Monitor signals and set flags                            *
80  *  based on the signal changes.                                           *
81  ***************************************************************************/
82 void do_signals(void)
83 {
84     while (1) {
85         // The current cd level
86         int level = wait_for_cd_change();
87         if (level) {
88             flags |= CD_SIGNAL;
89         } else {
90             flags &= ~CD_SIGNAL;
91         }
92     }
93 }
94
95 int main()
96 {
97     int status; // Status of last system call
98
99     // Information on the status thread
100     pthread_t input_thread;
101
102     status = pthread_create(&input_thread,
103                            NULL, do_input, NULL);
104
105     if (status != 0) {
106         perror(
107             "ERROR: Thread create failed:\n ");
108         exit(8);
109     }
110
111     do_signals();
112     return(0);
113 }
```

(下一提示 22。答案 52。)

> 问题的主要根源是解决方案。

### 程序 114：进度缓慢

这个程序由两个线程组成。第一个，sum，执行耗时较长的工作。第二个，status_monitor，每当用户按下回车键时就显示一次进度报告。但在多次测试运行后，程序员开始怀疑状态报告不正确。为什么？

```c
1 /*********************************************************************
2  * Sum -- This program sums the sine of the
3  *        numbers from 1 to MAX.  (For no good
4  *        reason other than to have something
5  *        to do that takes a long time.)
6  *
7  * Since this takes a long time, we have a
8  * second thread that displays the progress of
9  * the call.
10 *********************************************************************/
11 #include <stdio.h>
12 #include <cmath>
13 #include <pthread.h>
14 #include <stdlib.h>
15
16 /* Counter of what we've summed so far */
17 static int count;
18
19 /*********************************************************************
20  * status_monitor -- Monitor the status and
21  *                   tell the user how far things have
22  *                   progressed.
23  *
24  * This thread merely waits for the user to
25  * press <enter> and then reports the current
26  * value of counter.
27 *********************************************************************/
28 static void *status_monitor(void *)
29 {
30     /* Buffer to stuff that comes in */
31     char buffer[3];
32
33     while (1) {
34         fgets(buffer, sizeof(buffer), stdin);
35         printf("Progress: %d\n", count);
36         fflush(stdout);
37     }
38 }




37 }
38
39 /**********************************************************************
40 * sum -- Sum the sines of the numbers from 0 to *
41 * 0x3FFFFFFF. Actually we don't care *
42 * about the answer, all we're trying to *
43 * do is create some sort of compute *
44 * bound job so that the status_monitor *
45 * can be demonstrated. *
46 ************************************************************************/
47 static void sum(void) {
48 static double sum = 0; /* Sum so far */
49
50 for (counter = 0;
51 counter < 0x3FFFFFFF;
52 ++counter)
53 {
54 sum += sin(double(counter));
55 }
56
57 printf("Total %f\n", sum);
58 exit (0);
59 }
60
61 int main() {
62 // Status of last system call
63 int status;
64
65 // Information on the status thread
66 pthread_t status_thread;
67
68 status = pthread_create(&status_thread, NULL,
69 status_monitor, NULL);
70
71 if (status != 0) {
72 perror(
73 "ERROR: Thread create failed:\n ");
74 exit (8);
75 }
76
77 sum();
78
79 return(0);
80 }

# 第二部分：提示

提示 1：在铁路早期，铁路交叉口经常发生列车相撞的问题。因此他们通过了一项法律：

- 当两列火车在铁路交叉口相遇时，两者都应停车，并保持停车，直到另一列通过它。

(答案 24。)

提示 2：UNIX 使用 <line-feed> 结束行。Microsoft Windows 使用 <carriage-return><line-feed>。 (答案 5。)

提示 3：下面的语句：

```
if (n2 != 0)
```

并没有在做它的工作，除非它的工作是让你困惑，如果是这样，那它做得非常出色。 (下一条提示 82。答案 25。)

提示 4：构造函数正确地初始化了魔法数字。或者说，如果它被调用的话就会正确初始化。但每个人都知道，不调用构造函数就无法创建变量。嗯，几乎每个人都知道。 (下一条提示 300。答案 98。)

提示 5：简单宏和参数化宏有什么区别？ (答案 113。)

提示 6：操作系统调用代价高昂。 (答案 96。)

提示 7：unsigned char privs

(下一条提示 313。答案 11。)

提示 8：树木外科医生定律：不要砍掉你站立的树枝。 (下一条提示 317。答案 75。)

提示 9：该程序在诸如 80x86 CPU 之类的复杂指令集机器上不会失败，但在诸如 Sparc 之类的 RISC 机器上会失败。它在 Celerity 1000 [1] 上也会失败，问题就是在那里被发现的。 (下一条提示 143。答案 52。)

提示 10：该程序一次读取一个字符的数据。它应该一次写入一个字符的数据。 (下一条提示 102。答案 99。)

提示 11：当程序员尝试设置调试变量时，他会收到错误消息：

```
debugging -- no such variable or class
```

(下一条提示 105。答案 84。)

提示 12：检查预处理器输出。 (答案 82。)

提示 13：g++ 编译器发出以下警告：

```
var.cpp: In function 'int main()':
var.cpp:14: warning: unused variable 'bool remove'
var.cpp:16: warning: the address of 'int remove(const char*)', will always be
'true'
```

(答案 35。)

提示 14：优化器可以随意对你的代码玩弄花招。 (答案 114。)

提示 15：结果取决于系统。 (下一条提示 278。答案 63。)

提示 16：M_PI 是正确的，但打印的结果是错误的。 (下一条提示 170。答案 10。)

提示 17：逗号运算符返回第二个表达式的结果。因此表达式 5,9 的值为 9。 (下一条提示 348。答案 86。)

提示 18：你不能。 (下一条提示 344。答案 80。)

提示 19：printf 函数会迷失并开始编造内容。 (下一条提示 31。答案 85。)

提示 20：循环体执行的次数可能比你想象的要少。 (下一条提示 36。答案 89。)

提示 21：如果你使用 MS-DOS，结果取决于内存模型。 (下一条提示 130。答案 21。)

提示 22：失败取决于系统。 (下一条提示 9。答案 52。)

提示 23：true_name 的析构函数何时被调用？字符串何时被使用？ (答案 30。)

提示 24：在调用 tmp_name 和使用结果之间调用的函数越多，就越可能得到错误的结果。 (下一条提示 85。答案 18。)

提示 25：C++ 只是部分类型安全。 (下一条提示 63。答案 7。)

提示 26：静态数据很危险。 (答案 100。)

提示 27：所需资源：资源 1，资源 2 - 还是说是 resource2，resource1？ (下一条提示 1。答案 24。)

提示 28：将程序通过预处理器运行。 (下一条提示 327。答案 29。)

提示 29：循环执行多少次？ (下一条提示 20。答案 89。)

提示 30：Borland 编译器允许你在编译时定义字符变量的默认值是 signed 还是 unsigned。 (下一条提示 60。答案 8。)

提示 31：C 语言不对 printf 调用进行参数检查。 (下一条提示 277。答案 85。)

提示 32：答案取决于谁编写了你的堆管理库。 (答案 77。)

提示 33：将程序通过预处理器运行并查看结果。 (下一条提示 179。答案 105。)

提示 34：结果如下：

(下一条提示 158。答案 53。)

提示 35：预处理器语法不是 C++ 语法。 (下一条提示 284。答案 82。)

提示 36：计算 result 之后我们要对它做什么？ (下一条提示 152。答案 89。)

提示 37：任何敢于编写 i++++ 的人都应该被枪毙。 (下一条提示 272。答案 87。)

提示 38：下面的语句：

```
counter == 10;
```

是一个有效的 C++ 语句。它不执行任何操作，但它是有效的。 (下一条提示 205。答案 112。)

提示 39：你能精确地将 1/3 表示为十进制数吗？计算机能精确地将 0.1 表示为浮点数吗？（两者的答案相同。） (答案 107。)

提示 40：问题在更早的行，而不是第 16 行。 (下一条提示 346。答案 79。)

提示 41：height 永远不会被赋值为 2。 (下一条提示 78。答案 62。)

提示 42：词典文件按字母顺序排列。 (下一条提示 311。答案 74。)

提示 43：an_array.operator = (an_array) 执行什么操作？ (答案 75。)

提示 44：缩进不正确。 (下一条提示 156。答案 31。)

提示 45：g++ 编译器输出以下警告：

```
semi.cpp: In function 'int main()':
semi.cpp:15: warning: statement with no effect
```

(下一条提示 35。答案 82。)

提示 46：所见即所得——字面意义上。 (下一条提示 307。答案 69。)

提示 47：输出是：

```
One million 1
```

(下一条提示 59。答案 44。)

提示 48：函数调用结束时缓冲区会发生什么？ (答案 83。)

提示 49：编译器可以决定某些多部分语句的执行顺序。 (答案 26。)

提示 50：该程序不会产生任何编译器警告。 (下一条提示 318。答案 20。)

提示 51：两个问题与放入 struct 数据的内容有关。（我知道这变成了四个，但有一个同时属于两个类别。） (答案 71。)

提示 52：你知道这条提示应该是什么，对吧？ (下一条提示 207。答案 42。)

提示 53：我们有两个函数互相调用，导致无限递归。因为只有三个成员函数，找出是哪些函数导致问题不应该太难。 (下一条提示 125。答案 12。)

提示 54：运算符优先级。 (答案 49。)

提示 55：我不知道可以在 C++ 数字中加逗号。 (下一条提示 335。答案 44。)

提示 56：delete 在哪里被调用？ (答案 32。)

提示 57：双精度是 64 位。C 标准规定所有浮点运算都使用 double。

所有这些与问题无关。（顺便说一句，从 64 位浮点格式中提取 64 位小数部分是个巧妙的技巧。） (下一条提示 94。答案 73。)

提示 58：0d 是回车符的 ASCII 码。 (下一条提示 234。答案 5。)

提示 59：g++ 编译器发出以下警告：

```
comma.cpp: In function 'int main()':
comma.cpp:12: warning: left-hand operand of comma expression has no effect
```

(下一条提示 126。答案 44。)

提示 60：g++ 编译器发出以下警告：

```
chff.cpp: In function 'int main()':
chff.cpp:13: warning: comparison is always 0 due to limited range of data type
```

(答案 8。)

提示 61：未捕获的异常是 problem 类。真的！ (下一条提示 339。答案 55。)

提示 62：字符 "A" 的整数值为 65。"A" + 1 的整数值为 66。这与以下输出有关：

```
A6667
```

(答案 45。)

提示 63：C++ 中的 extern 不是类型安全的。 (答案 7。)

提示 64：fork 系统调用创建具有重复内存的重复进程。 (下一条提示 252。答案 50。)

提示 65：程序会转储核心。 (下一条提示 282。答案 115。)

提示 66：缩进不正确。 (答案 97。)

提示 67：不要指望缩进是正确的。 (答案 13。)

提示 68：该程序返回给操作系统的退出代码是什么？ (答案 6。)

提示 69：结果取决于系统。 (下一条提示 279。答案 94。)




**Hint 70: 示例运行:**

输入两个整数：100 3
结果是：100

输入两个整数：37 0
结果是：37

（下一个提示 3。答案 25。）

**Hint 71:** \n 字符出现在不需要的地方。（答案 33。）

**Hint 72:** C++ 字符串为我们处理一切。但它们在我们背后做的一件事会引起麻烦。（下一个提示 162。答案 36。）

**Hint 73:** 程序运行时会转储核心。（下一个提示 182。答案 95。）

**Hint 74:** 在大多数系统上，命令：

$ program

将正常工作，而命令：

$ program >output.txt

将失败。（下一个提示 197。答案 83。）

**Hint 75:** out_file 是什么类型的参数？（下一个提示 159。答案 40。）

**Hint 76:** 二进制中，3 是 0011。二进制中，12 是 1100。（下一个提示 218。答案 17。）

**Hint 77:** 当 open 失败时发生错误。（下一个提示 288。答案 60。）

**Hint 78:** 语句

int height = 2;

不是可执行语句；它只是看起来像。（下一个提示 287。答案 62。）

**Hint 79:** a_var 何时初始化并调用构造函数？（下一个提示 137。答案 111。）

**Hint 80:** 计算机不懂基本数学。（下一个提示 268。答案 1。）

**Hint 81:** 没有原型——没有参数检查。（下一个提示 174。答案 41。）

**Hint 82:** g++ 编译器生成警告：

not_z.cpp: In function `int main()':
not_z.cpp:13: warning: suggest parentheses around assignment used as truth value

（下一个提示 262。答案 25。）

**Hint 83:** 两个声明中只声明了一个变量。（下一个提示 148。答案 57。）

**Hint 84:** 0x8000 >> 1 是多少？（答案 19。）

**Hint 85:** 指向什么？谁拥有它？拥有多久？（答案 18。）

**Hint 86:** 每个指针所指向的数据由谁拥有。（下一个提示 26。答案 100。）

**Hint 87:** 结果取决于系统。（下一个提示 21。答案 21。）

**Hint 88:** 该语句的数据放在哪里：

```
printf("That's all\n");
```

（下一个提示 48。答案 83。）

**Hint 89:** 这是正确、合法、标准的 C++，尽管有些人可能不这么认为。（下一个提示 211。答案 86。）

**Hint 90:** 将输出通过预处理器运行。（下一个提示 273。答案 88。）

**Hint 91:** g++ 编译器给出警告：

```
hbit.cpp: In function 'void bit_out(short int)':
hbit.cpp:19: warning: overflow in implicit constant conversion
```

（答案 2。）

**Hint 92:** 很明显问题必须在第 28 行之前，因为我们看不到 Starting.... 消息。（下一个提示 111。答案 68。）

**Hint 93:** 输出是：

```
i is 3
i is 2
```

（答案 87。）

**Hint 94:** 这取决于实现。在一些旧系统上，你会得到适当的位精度。一般来说，模拟浮点的系统会报告准确结果，而带有浮点协处理器的系统会报告夸大结果。（答案 73。）

**Hint 95:** 结果取决于编译时开关。（下一个提示 331。答案 39。）

**Hint 96:** gcc 警告如下：

```
sum.c: In function 'sum':
sum.c:13: warning: declaration of 'i1' shadows a parameter
sum.c:14: warning: declaration of 'i2' shadows a parameter
sum.c:15: warning: declaration of 'i3' shadows a parameter
```

（答案 94。）

**Hint 97:** 竞态条件。平局会导致死停。（下一个提示 27。答案 24。）

**Hint 98:** remove 是一个标志。remove 不是一个标志。（下一个提示 221。答案 35。）

**Hint 99:** 人类将波士顿的邮政编码打印为 02126。C++ 看待事物的方式不同。（下一个提示 108。答案 15。）

**Hint 100:** 示例输出：
样本区域为 0
（下一个提示 326。答案 93。）

**Hint 101:** 这是一个由老 C 程序员移植到 C++ 的旧 C 程序。（下一个提示 120。答案 98。）

**Hint 102:** 输出大致如下：

```
474210681171013211611131221151111091013298111497105110100971099710310110032112112141111031149109321141011131171011514101910910111011611515441011610410113210211...
```

（下一个提示 160。答案 99。）

**Hint 103:** 结果取决于系统。（下一个提示 314。答案 90。）

**Hint 104:** 在 MS-DOS 系统上，克利夫兰的邮政编码是一个负数。（下一个提示 223。答案 104。）

**Hint 105:** 优化器可以对这段代码进行大量工作。（答案 84。）

**Hint 106:** g++ 编译器发出警告：
comment.cpp:19:35: warning: "/*" within comment
（答案 91。）

**Hint 107:** 结果取决于编译时开关。（下一个提示 29。答案 89。）

**Hint 108:** 什么是缓冲区？（下一个提示 263。答案 68。）

**Hint 109:** setjmp 和 longjmp 不做什么？（答案 66。）

**Hint 110:** 异常未被捕获。乍一看，这似乎不可能，因为只有一个异常类 problem，我们会捕获它。即使我们没有捕获它，catch(...) 也应该捕获其他一切。（下一个提示 173。答案 55。）

**Hint 111:** 编程中没有什么是显而易见的。（答案 68。）

**Hint 112:** 这是一个差一错误。（下一个提示 227。答案 38。）

**Hint 113:** 用小数写出 1/3。（下一个提示 302。答案 54。）

**Hint 114:** 每次都是同一个数。（下一个提示 66。答案 97。）

**Hint 115:** 两个 if，一个 else。那么 else 属于哪个 if？（答案 31。）

**Hint 116:** 结果取决于系统。你可能运气好得到正确答案，也可能得到随机数。（答案 51。）

**Hint 117:** short int 的范围是多少？（答案 1。）

**Hint 118:** 有趣的宏定义。（下一个提示 190。答案 113。）

**Hint 119:** 崩溃取决于编译器。在廉价编译器上你会得到核心转储。更好的编译器会打印错误消息，告诉你调用了纯虚函数。（下一个提示 237。答案 101。）

**Hint 120:** 无法更改类中的常量。然而，如果我们通过调试器运行此代码，会发现魔术数字是 0 而不是预期的值。（下一个提示 4。答案 98。）

**Hint 121:** 问题取决于编译标志。（下一个提示 14。答案 114。）

**Hint 122:** 输出是：

11 的平方是 121

而不是程序员预期的 1 到 10 的平方。（答案 34。）

**Hint 123:** 打印的项目不是整数。（下一个提示 149。答案 86。）

**Hint 124:** 变量 ch 是一个字符。ch+1 是什么？（下一个提示 283。答案 45。）

**Hint 125:** 计算拷贝构造函数被调用的次数。（下一个提示 235。答案 12。）

**Hint 126:** "000" 是一个合法的 C++ 语句。完全无用，但合法。（答案 44。）

**Hint 127:** 是的，缓冲 I/O 对此类程序很有用。但不是这里的做法，尽管我们使用了缓冲 I/O 库 iostream。（答案 65。）

**Hint 128:** 乘法被执行了多少次？（答案 39。）

**Hint 129:** 结果可能取决于编译时使用的编译器标志。（下一个提示 310。答案 9。）

**Hint 130:** Intel 机器具有非常糟糕的分段指针架构。（下一个提示 231。答案 21。）

**Hint 131:** 结果取决于编译器。（下一个提示 141。答案 8。）

**Hint 132:** 进程切换可能随时发生。（下一个提示 276。答案 92。）

**Hint 133:** 预处理器不是 C++。（下一个提示 360。答案 46。）

**Hint 134:** 这是一种方法：

if (i = 2)
i=1;
else
i = 2;

但有一个更快的方法。（下一个提示 140。答案 48。）

**Hint 135:** 答案取决于系统。（下一个提示 264。答案 70。）

**Hint 136:** 八进制。（答案 15。）

**Hint 137:** std::cout 何时初始化？（答案 111。）

**Hint 138:** g++ 警告：
comment.cpp:11: warning: '/*' within comment
（答案 62。）

**Hint 139:** 我期望程序打印：
First 1
First 1
First 1
Second 1
Second 2
Second 3
这不是打印的内容。（下一个提示 297。答案 102。）

**Hint 140:** 这是另一种方法：
i = (i == 2) ? 1 : 2;
但有一个更快的方法。（下一个提示 216。答案 48。）

**Hint 141:** 在某些编译器上，结果可以通过编译时开关更改。（下一个提示 30。答案 8。）

**Hint 142:** 派生类的构造函数按 "base, derived" 的顺序调用。析构函数按 "derived, base" 的顺序调用。（答案 101。）

**Hint 143:** 语句：
flags |= CD_SIGNAL;
旨在在 flags 中设置单个位。大多数时候它确实如此。（答案 52。）

**Hint 144:** 输出是：
-----------
（下一个提示 91。答案 2。）

**Hint 145:** 传入的变量类型是什么？就函数而言，参数类型是什么？（下一个提示 315。答案 72。）




### Hint 146: The C++ std::string class allocates memory. But it also destroys it and is carefully designed to avoid memory leaks. (Next Hint 359. Answer 66.)

C++ std::string 类分配内存。但它也会销毁内存，并且经过精心设计以避免内存泄漏。（下一条提示 359。答案 66。）

### Hint 147: Some compilers, including the one used for this program, let you optimize and debug. (Next Hint 11. Answer 84.)

一些编译器，包括用于此程序的编译器，允许你优化和调试。（下一条提示 11。答案 84。）

### Hint 148: The g++ issues the warning:

```
/tmp/ccU6aEe.o: In function `std::string::_M_data() const':
/home/sdo/local/include/g++-v3/i686-pc-linux-gnu/bits/gthr-single.h:(.text+0x0): multiple definition of `value'
/tmp/ccnm8Bd.o:(.data+0x0): first defined here
/usr/lib/gcc-lib/i686-pc-linux-gnu/g++-v3/i686-pc-linux-gnu/collect2: ld returned 1 exit status
```

（答案 57。）

### Hint 149: The item printed is a pointer. (Next Hint 347. Answer 86.)

打印的项目是一个指针。（下一条提示 347。答案 86。）

### Hint 150: When does the string first_name get initialized? When does full_name? Who enforces that order? (Answer 3.)

字符串 first_name 何时初始化？full_name 何时初始化？谁强制执行该顺序？（答案 3。）

### Hint 151: "\n" is newline. (Answer 37.)

"\n" 是换行符。（答案 37。）

### Hint 152: If we do nothing with result, then why bother to compute it? (Answer 89.)

如果我们不对 result 做任何处理，那为什么还要费心计算它？（答案 89。）

### Hint 153: The declaration

```
struct info *new_info(void)
```

contains a clue. (Next Hint 101. Answer 98.)

声明

```
struct info *new_info(void)
```

包含一个线索。（下一条提示 101。答案 98。）

### Hint 154: How many pointers are there? How many things are they pointing to? (Next Hint 209. Answer 64.)

有多少个指针？它们指向多少个东西？（下一条提示 209。答案 64。）

### Hint 155: The g++ compiler outputs the warning:

```
equal.cpp: In function `int main()':
equal.cpp:15: warning: suggest parentheses around assignment used as truth value
```

（下一条提示 208。答案 47。）

### Hint 156: Output is:

```
Customer must pay -10
```

（下一条提示 115。答案 31。）

### Hint 157: Your results may vary. (Next Hint 79. Answer 111.)

你的结果可能会有所不同。（下一条提示 79。答案 111。）

### Hint 158: SAIL and C share almost no syntax. The two languages are entirely different. Yet the same single-character mistake is responsible for both programs going wrong. (Next Hint 220. Answer 53.)

SAIL 和 C 几乎没有共同的语法。这两种语言完全不同。然而，同一个单字符错误导致两个程序都出错。（下一条提示 220。答案 53。）

### Hint 159: Normally C++ uses "pass by value" to pass parameters. That means that the value is copied into the subroutine. (Next Hint 233. Answer 40.)

通常 C++ 使用“按值传递”来传递参数。这意味着值被复制到子程序中。（下一条提示 233。答案 40。）

### Hint 160: The output contains a bunch of integers. (Answer 99.)

输出包含一堆整数。（答案 99。）

### Hint 161: I count 3. (Next Hint 293. Answer 71.)

我数出来是 3。（下一条提示 293。答案 71。）

### Hint 162: This looks a lot like Program 58. (Next Hint 178. Answer 36.)

这看起来很像程序 58。（下一条提示 178。答案 36。）

### Hint 163: What does ++i return? What does i++ return? (Next Hint 93. Answer 87.)

++i 返回什么？i++ 返回什么？（下一条提示 93。答案 87。）

### Hint 164: Your results may vary. (Next Hint 19. Answer 85.)

你的结果可能会有所不同。（下一条提示 19。答案 85。）

### Hint 165: Everyone knows that (x*4)/4 = x. That is basic mathematics. (Next Hint 80. Answer 1.)

人人都知道 (x*4)/4 = x。这是基本数学。（下一条提示 80。答案 1。）

### Hint 166: If you think the compile time switches have to do with optimization, you're wrong. (Next Hint 358. Answer 63.)

如果你认为编译时开关与优化有关，那你就错了。（下一条提示 358。答案 63。）

### Hint 167: What numbers can be represented by a 3-bit signed number? (Next Hint 169. Answer 42.)

3 位有符号数可以表示哪些数字？（下一条提示 169。答案 42。）

### Hint 168: The output is:

Division 5

（下一条提示 202。答案 91。）

### Hint 169: What numbers can be represented by a 2-bit signed number? (Next Hint 52. Answer 42.)

2 位有符号数可以表示哪些数字？（下一条提示 52。答案 42。）

### Hint 170: What's printed is:

pi is 1413754136

Results are machine-dependent. (Next Hint 203. Answer 10.)

打印的是：

pi is 1413754136

结果取决于机器。（下一条提示 203。答案 10。）

### Hint 171: All bit arrays are not the same size. (Next Hint 353. Answer 56.)

所有位数组的大小都不相同。（下一条提示 353。答案 56。）

### Hint 172: What you see is what you get. (Next Hint 46. Answer 69.)

所见即所得。（下一条提示 46。答案 69。）

### Hint 173: So where does the uncaught exception come from? (Next Hint 61. Answer 55.)

那么未捕获的异常来自哪里？（下一条提示 61。答案 55。）

### Hint 174: gcc produced the warnings:

```
strcat.c: In function 'full_name':
strcat.c:19: warning: implicit declaration of function 'strcpy'
strcat.c:20: warning: implicit declaration of function 'strcat'
strcat.c:20: warning: passing arg 2 of 'strcat' makes pointer from integer without a cast
strcat.c: In function 'main':
strcat.c:28: warning: implicit declaration of function 'printf'
```

（答案 41。）

### Hint 175: The statement is absolutely useless if the program is run normally. (Next Hint 232. Answer 80.)

如果程序正常运行，该语句绝对无用。（下一条提示 232。答案 80。）

### Hint 176: Your results may vary. (Next Hint 24. Answer 18.)

你的结果可能会有所不同。（下一条提示 24。答案 18。）

### Hint 177: Results are system- and compiler-dependent. (Next Hint 49. Answer 26.)

结果取决于系统和编译器。（下一条提示 49。答案 26。）

### Hint 178: This is a C++ version of the error in Program 58. (Answer 36.)

这是程序 58 中错误的 C++ 版本。（答案 36。）

### Hint 179: The ABORT statement looks like a statement. It's not. (Answer 105.)

ABORT 语句看起来像一条语句。它不是。（答案 105。）

### Hint 180: The output is:

-XXXXXXXXXXXXXX

（下一条提示 303。答案 19。）

### Hint 181: Where does scanf leave the file when it stops reading? (Answer 28.)

当 scanf 停止读取时，它将文件留在哪里？（答案 28。）

### Hint 182: The program dumps core when doing the sscanf. (Next Hint 254. Answer 95.)

程序在执行 sscanf 时会转储核心。（下一条提示 254。答案 95。）

### Hint 183: Is buffered I/O useful in this case? (Next Hint 213. Answer 65.)

在这种情况下，缓冲 I/O 有用吗？（下一条提示 213。答案 65。）

### Hint 184: The problem involves the overuse of delete. (Next Hint 188. Answer 115.)

问题涉及过度使用 delete。（下一条提示 188。答案 115。）

### Hint 185: We don't always close the file after opening it. The result is that we run out of file descriptors. We need to add some close(fd) statements. (That's 2 of the 3 problems.) (Answer 60.)

我们在打开文件后并不总是关闭它。结果是我们用尽了文件描述符。我们需要添加一些 close(fd) 语句。（这是 3 个问题中的 2 个。）（答案 60。）

### Hint 186: The program uses inline with functions that someone points to. Can that be part of the problem? (Next Hint 219. Answer 77.)

程序对有人指向的函数使用了 inline。这可能是问题的一部分吗？（下一条提示 219。答案 77。）

### Hint 187: There's what looks like a useless semicolon at the end of:

result=result/*divisor; /* Do divide */;

It's not useless. (Next Hint 245. Answer 91.)

在以下内容末尾有一个看似无用的分号：

result=result/*divisor; /* Do divide */;

它不是无用的。（下一条提示 245。答案 91。）

### Hint 188: The operator delete is used in the copy constructor. What's being deleted? (Answer 115.)

运算符 delete 在拷贝构造函数中被使用。正在删除什么？（答案 115。）

### Hint 189: How many instances of the an_array variable are there? (Next Hint 329. Answer 59.)

an_array 变量有多少个实例？（下一条提示 329。答案 59。）

### Hint 190: Run it through the preprocessor. (Next Hint 5. Answer 113.)

将其通过预处理器运行。（下一条提示 5。答案 113。）

### Hint 191: What is being returned? (Next Hint 23. Answer 30.)

正在返回什么？（下一条提示 23。答案 30。）

### Hint 192: The output is system-dependent. (Next Hint 90. Answer 88.)

输出取决于系统。（下一条提示 90。答案 88。）

### Hint 193: The indentation is not correct. (Next Hint 122. Answer 34.)

缩进不正确。（下一条提示 122。答案 34。）

### Hint 194: The results are system-dependent. (Next Hint 324. Answer 112.)

结果取决于系统。（下一条提示 324。答案 112。）

### Hint 195: prev_ch is created a lot. (Answer 106.)

prev_ch 被大量创建。（答案 106。）

### Hint 196: What's modified by volatile? (Answer 61.)

volatile 修改什么？（答案 61。）

### Hint 197: The setbuf causes the data to be put where? (Next Hint 88. Answer 83.)

setbuf 导致数据被放在哪里？（下一条提示 88。答案 83。）

### Hint 198: M_PI is defined in math.h as

```
#define M_PI 3.14159265358979323846 /* pi */
```

（下一条提示 16。答案 10。）

### Hint 199: What does the function:

```
trouble operator = (const trouble &i_trouble)
```

return? (Next Hint 333. Answer 109.)

函数

```
trouble operator = (const trouble &i_trouble)
```

返回什么？（下一条提示 333。答案 109。）

### Hint 200: It does not print what's expected. (Next Hint 192. Answer 88.)

它不打印预期的内容。（下一条提示 192。答案 88。）

### Hint 201: Output:

```
The area is 367
```

（下一条提示 259。答案 29。）

### Hint 202: So why does the division not happen? (Next Hint 187. Answer 91.)

那么为什么除法没有发生？（下一条提示 187。答案 91。）

### Hint 203: The g++ compiler reports the warnings:

```
pi.c: In function 'main':
pi.c:12: warning: int format, double arg (arg 2)
```

（答案 10。）

### Hint 204: The output is:

```
Y=8
```

（下一条提示 54。答案 49。）

### Hint 205: MAX is not 10. (Answer 112.)

MAX 不是 10。（答案 112。）

### Hint 206: The printing is correct as far as C++ is concerned. (Next Hint 99. Answer 15.)

就 C++ 而言，打印是正确的。（下一条提示 99。答案 15。）

### Hint 207: The g++ compiler issues the warning:

```
bit.cpp: In function 'int main()':
bit.cpp:33: warning: comparison is always 0 due to width of bitfield
```

（答案 42。）

### Hint 208: Typical runs:

```
$ equal
Enter current balance: 10
You owe 0
$ equal
Enter current balance: 0
You owe 0
$ equal
Enter current balance: -10
You owe 0
```

（下一条提示 267。答案 47。）

### Hint 209: There is only one name variable and two pointers. (Answer 64.)

只有一个 name 变量和两个指针。（答案 64。）

### Hint 210: In what order are the constant members initialized? (Next Hint 100. Answer 93.)

常量成员按什么顺序初始化？（下一条提示 100。答案 93。）

### Hint 211: The results are system-dependent. (Next Hint 123. Answer 86.)

结果取决于系统。（下一条提示 123。答案 86。）

### Hint 212: Results are system-dependent. (Next Hint 225. Answer 110.)

结果取决于系统。（下一条提示 225。答案 110。）

### Hint 213: Is buffered I/O used in this case? (Next Hint 127. Answer 65.)

在这种情况下是否使用了缓冲 I/O？（下一条提示 127。答案 65。）

### Hint 214: Obviously, it prints Hello once and two new lines. But it is equally obvious it wouldn't be in this book if it did the sane thing. (Next Hint 64. Answer 50.)

显然，它打印一次 Hello 和两个换行。但同样显然，如果它做了正常的事，它就不会出现在这本书里了。（下一条提示 64。答案 50。）

### Hint 215: It looks like there is a comment on line 10 and a comment on line 11. That's not quite right. There's a comment on lines 10 and 11. (Next Hint 138. Answer 62.)

看起来第 10 行有一个注释，第 11 行有一个注释。这不太对。第 10 行和第 11 行上有一个注释。（下一条提示 138。答案 62。）

### Hint 216: The fastest method uses no comparison and one subtraction. (Answer 48.)

最快的方法不使用比较，只使用一次减法。（答案 48。）

### Hint 217: The program outputs:

```
Error: Could not open
cout
enable
```

（下一条提示 243。答案 37。）

### Hint 218: "Bitwise And" is not "Logical And". (Answer 17.)

“按位与”不是“逻辑与”。（答案 17。）

### Hint 219: The program uses inline with functions that someone points to. Can that be part of the problem? No. That has nothing to do with it. C++ handles this situation just fine. (Next Hint 271. Answer 77.)

程序对有人指向的函数使用了 inline。这可能是问题的一部分吗？不。那与它无关。C++ 可以很好地处理这种情况。（下一条提示 271。答案 77。）

### Hint 220: If this were a cipher a frequency analysis of the numbers might provide a clue. Actually this is not a cipher, but a frequency analysis of the digits can prove interesting. (Next Hint 341. Answer 53.)

如果这是一个密码，对数字进行频率分析可能会提供线索。实际上这不是一个密码，但对数字进行频率分析可能会很有趣。（下一条提示 341。答案 53。）

### Hint 221: remove is two things. (Next Hint 13. Answer 35.)

remove 是两件事。（下一条提示 13。答案 35。）

### Hint 222: Race condition. (Next Hint 132. Answer 92.)

竞态条件。（下一条提示 132。答案 92。）

### Hint 223: Most UNIX compilers use 32 bits for an integer. On MS-DOS (and I mean MS-DOS, not Microsoft Windows), integers are usually 16 bits. (Next Hint 258. Answer 104.)

大多数 UNIX 编译器对整数使用 32 位。在 MS-DOS（我指的是 MS-DOS，而不是 Microsoft Windows）上，整数通常是 16 位。（下一条提示 258。答案 104。）

### Hint 224: Typical run:

```
% calc
Enter operator and value:+ 5
Total: 5
Enter operator and value:+ 10
Bad operator entered
Total: 5
Enter operator and value:Bad operator entered
Total: 5
Enter operator and value :q
```



运算符输入错误
总计: 5
输入运算符和值:g
(下一条提示 257。答案 28。)

### 提示 225: 你认为初始化 log_file 需要什么？(答案 110。)

### 提示 226: 此程序中不少于三个错误，性质相似。(下一条提示 77。答案 60。)

### 提示 227: 如果余额为 0 会发生什么？(答案 38。)

### 提示 228: 该程序在所有已知的 C++ 编译器上均可编译并运行。然而它是错误的！这怎么可能呢？(下一条提示 321。答案 66。)

### 提示 229: 09 之后的字节是错误的。(下一条提示 58。答案 5。)

### 提示 230: 对齐与填充。(下一条提示 249。答案 103。)

### 提示 231: 在 Intel 机器上，在某些内存模型中，编译器生成的代码仅操作指针的地址部分，而不涉及段。(答案 21。)

### 提示 232: 只有在交互式调试器中运行程序时，该语句才有用。(下一条提示 309。答案 81。)

### 提示 233: 复制 ostream 变量是什么意思？(答案 40。)

### 提示 234: 0a 是换行符的 ASCII 码。(下一条提示 2。答案 5。)

### 提示 235: 拷贝构造函数在两个位置被调用。(答案 12。)

### 提示 236: var_array::~var_array 被调用了多少次？(下一条提示 286。答案 59。)

### 提示 237: 编译器竭尽全力阻止你调用纯虚函数。你不能声明抽象类的实例，且任何基类都必须有一个派生版本来定义所有纯虚函数。这意味着任何纯虚函数在基类中都会有一个真实的定义。

那么，如果我们知道派生类中必定有虚函数的实现，我们是如何调用其中一个的呢？(下一条提示 142。答案 101。)

### 提示 238: 常识告诉你，如果你像下面这样声明一个数组：

```
int array[5]
```

那么元素是：

```
array[1], array[2], array[3], array[4], array[5]
```

常识与编程无关。(答案 90。)

### 提示 239: 以下是 MS-DOS 输出的十六进制转储：

```
0000000 00 01 02 03 04 05 06 07 08 09 0d 0a 0b 0c 0d 0e
0000010 0f 10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e
0000020 1f 20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e
0000030 2f 30 31 32 33 34 35 36 37 38 39 3a 3b 3c 3d 3e
0000040 3f 40 41 42 43 44 45 46 47 48 49 4a 4b 4c 4d 4e
0000050 4f 50 51 52 53 54 55 56 57 58 59 5a 5b 5c 5d 5e
0000060 5f 60 61 62 63 64 65 66 67 68 69 6a 6b 6c 6d 6e
0000070 6f 70 71 72 73 74 75 76 77 78 79 7a 7b 7c 7d 7e
0000080 7f
```

(下一条提示 239。答案 5。)

### 提示 240: 逗号是 C++ 运算符。(下一条提示 247。答案 44。)

### 提示 241: 线程切换可能发生在任意两行之间，例如这两行：

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

(答案 92。)

### 提示 242: g++ 编译器报告如下警告：

```
def.cpp: In function 'int main()':
def.cpp:19: warning: label 'default' defined but not used
```

(答案 67。)

### 提示 243: 在 UNIX 上，name 长度为 15 个字符。在 MS-DOS 上，它只有 12 个字符长。(下一条提示 151。答案 37。)

### 提示 244: 使用 g++ 编译程序时。

```
g++ -g -Wall -o last last.cpp first.cpp
```

它可以工作。但当按如下方式编译时：

```
g++ -g -Wall -o last first.cpp last.cpp
```

它会失败。

(下一条提示 150。答案 3。)

### 提示 245: 如果你的编辑器支持语法高亮，请看看将这段代码放入其中会发生什么。(下一条提示 338。答案 91。)

### 提示 246: 答案显然是 3。(++ 是 2，再加一个 ++ 就是 3。) 但在编程中，没有什么是显而易见的。(下一条提示 37。答案 87。)

### 提示 247: 间距。(下一条提示 325。答案 23。)

### 提示 248: 此程序中有两个变量声明。(下一条提示 83。答案 57。)

### 提示 249: 6 不能被 4 整除。(答案 103。)

### 提示 250: 重新定义的 new 函数应该可以工作，因为显然所有位数组的大小都相同。(下一条提示 171。答案 56。)

### 提示 251: 注意你的末尾。(答案 43。)

### 提示 252: fork 系统调用会创建一个带有副本内存的重复进程，其中包括已缓冲的 printf 数据。(答案 50。)

### 提示 253: 普通人数五样东西会说：“1, 2, 3, 4, 5。”C++ 程序员会说：“0, 1, 2, 3, 4。”(下一条提示 238。答案 90。)

### 提示 254: gcc 警告：

```
calc2.c: In function 'main':
calc2.c:24: warning: format argument is not a pointer (arg 3)
calc2.c:24: warning: format argument is not a pointer (arg 4)
```

(答案 95。)

### 提示 255: 预处理器不理解 C++ 语法。(下一条提示 295。答案 78。)

### 提示 256: 如果你尝试调试程序，问题通常就会消失。(下一条提示 121。答案 114。)

### 提示 257: 你的结果可能会有所不同。(下一条提示 181。答案 28。)

### 提示 258: 16 位整数的范围是从 32767 到 -32768。(答案 104。)

### 提示 259: 结果是 367 (330 + 37)。(答案 29。)

### 提示 260: strcmp 不会返回 true/false。(答案 76。)

### 提示 261: 当 prev_ch 被创建时，会执行 char prev_ch = '\0';。(下一条提示 195。答案 106。)

### 提示 262: 语句
if (n2 = !0)
会改变 n2。(答案 25。)

### 提示 263: UNIX 设计者在其无限智慧中发出如下消息：
Floating exception (core dumped)
用于整数除以零。(下一条提示 92。答案 68。)

### 提示 264: 有些系统允许你解引用 NULL，而有些系统不允许。(答案 70。)

### 提示 265: 本书中不包含！(下一条提示 72。答案 36。)

### 提示 266: 表达式 x << 2 实际上是 4。但是，我们在本程序中不使用这个表达式。(下一条提示 204。答案 49。)

### 提示 267: 语句：
if (amount = 0)

并不比较 0 和 amount。(答案 47。)

### 提示 268: 该程序的输出是：

羊的数量是: 100
羊的数量是: 1000
羊的数量是: -6384

(下一条提示 117。答案 1。)

### 提示 269: char * != char[] (下一条提示 25。答案 7。)

### 提示 270: 输出是：

Size is 25

而不是

Size is 20

程序员所期望的。(答案 4。)

### 提示 271: 答案取决于系统。(下一条提示 32。答案 77。)

### 提示 272: 如果无法开枪打死他或她，应该让此人明白什么是良好的编程风格。(下一条提示 163。答案 87。)

### 提示 273: 某个系统上的输出如下：

3 的平方是 9
5 的平方是 25
7 的平方是 49
9 的平方是 81
11 的平方是 121

(答案 88。)

### 提示 274: switch 语句没有 default 分支；它只是看起来像。(下一条提示 242。答案 67。)

### 提示 275: 第 16 行没有任何问题。我们问它只是为了愚弄你。(下一条提示 40。答案 79。)

### 提示 276: 读取器执行这两行：

++count; // We've got a new character
*in_ptr = ch;// Store the character

(下一条提示 241。答案 92。)

### 提示 277: gcc 警告：

two.c: In function 'main':
two.c:11: warning: too few arguments for format
two.c:9: warning: unused variable 'answer'

(答案 85。)

### 提示 278: 有些编译器有一个开关，会改变程序的行为。该开关不会修复问题，但程序的表现会不同。(下一条提示 166。答案 63。)

### 提示 279: 不止一个 i1。(下一条提示 96。答案 94。)

### 提示 280: 了解 "and" 和 "and and" 之间的区别。(下一条提示 76。答案 17。)

### 提示 281: 程序打印：

```
Result is 0
```

(答案 27。)

### 提示 282: 如果你检查代码，我总是确保在覆盖之前删除变量数据。(下一条提示 184。答案 115。)

### 提示 283: 输出是：

```
A6667
```

(下一条提示 62。答案 45。)

### 提示 284: 语句：

```
-1.0;
```

是一个很好的 C++ 语句。虽然完全无用，但该语句完全合法。(下一条提示 12。答案 82。)

### 提示 285: 因为没有头文件，我们没有标准函数的原型；它们被隐式声明。(下一条提示 81。答案 41。)

### 提示 286: var_array::operator= 被调用了两次。(答案 59。)

### 提示 287: 如果你有一个支持语法着色的编辑器，它会用一种颜色显示 base，用另一种颜色显示 height。(下一条提示 215。答案 62。)

### 提示 288: 即使文件存在且权限允许读取文件，打开操作仍会失败。(下一条提示 306。答案 60。)

### 提示 289: 语句

```
int &i = 3+4;
```

是非法的。但别担心；我们不使用它——至少不以这种形式。(答案 22。)

### 提示 290: 输出是：

```
Width is too small
area(10, 10) = 100
```

### 程序员期望的是：

```
Width is too small
area(10, 50) = 500
```



(下一条提示 67。答案 13。)

- **提示 291:** 拷贝构造函数被调用的次数比你想象的要多。(下一条提示 316。答案 109。)

- **提示 292:** 请记住 "1" 与 "1.0" 不相同。(下一条提示 281。答案 27。)

- **提示 293:** 两个问题涉及结构体数据中的字节数。(下一条提示 51。答案 71。)

- **提示 294:** strcmp 可能会让初学者感到困惑。(下一条提示 260。答案 76。)

- **提示 295:** 将输出通过预处理器运行。(答案 78。)

- **提示 296:** 示例输出：

```
Stack 0 has 1 elements
Stack 1 has 100 elements
Stack 2 has 134516169 elements
Stack 3 has 134525376 elements
Stack 4 has 4 elements
```

(下一条提示 145。答案 72。)

- **提示 297:** i++ 的值是多少？++i 的值是多少？(答案 102。)

- **提示 298:** 它们不同。(下一条提示 255。答案 78。)

- **提示 299:** 这些数字看起来是八进制。(答案 53。)

- **提示 300:** 在类中更改常量是不可能的，但这个程序做到了。不调用构造函数创建类是不可能的，但这个程序做到了。(答案 98。)

- **提示 301:** 该程序打印：

```
parity
-break
xor
-rts
```

(答案 108。)

- **提示 302:** 将 1/3 写成小数，竖着写三遍。现在把它们加起来。(答案 54。)

- **提示 303:** 0x8000 (1000 0000 0000(b) 是 (1<<15)。这是正确的值，也是程序员所期望的。(下一条提示 84。答案 19。)

- **提示 304:** 缩进不正确。(下一条提示 270。答案 4。)

- **提示 305:** 编写自己的新函数可以大大加快速度——如果你做得正确的话。(下一条提示 250。答案 56。)

- **提示 306:** open 失败，出现 EMFILE 错误。(该进程已打开最大数量的文件。)(下一条提示 185。答案 60。)

- **提示 307:** 字符串：
`"Hello World!\n"`
包含 14 个字符。(答案 69。)

- **提示 308:** 该程序打印

```
San Diego 92126
Boston 01110
```

(下一条提示 136。答案 15。)

- **提示 309:** 程序员认为在读取数据项 #500 时发生了奇怪的事情。(答案 81。)

- **提示 310:** *in_port_ptr 被读取多少次？(下一条提示 356。答案 9。)

- **提示 311:** 使用的数据结构是一棵不平衡二叉树。(下一条提示 323。答案 74。)

- **提示 312:** 我不知道可以进行类似 a<b<c 的三重比较。(下一条提示 18。答案 80。)

- **提示 313:** 一个字符有 8 位。它们的编号是多少？(答案 11。)

- **提示 314:** 有时运行程序会得到错误答案，有时会因段错误而转储核心（Windows 用户会得到 UAE - 意外应用程序错误），有时一切正常。(下一条提示 253。答案 90。)

- **提示 315:** 数组元素的大小是多少？(答案 72。)

`sizeof(stack) != sizeof(safe_stack)`

- **提示 316:** 示例输出：

```
Copy Constructor called
= operator called
Copy Constructor called
= operator called
Copy Constructor called
= operator called
...
```

(下一条提示 199。答案 109。)

- **提示 317:** 该程序试图在删除数据后立即复制它。(下一条提示 43。答案 75。)

- **提示 318:** memset 的参数是什么？(下一条提示 337。答案 20。)

- **提示 319:** 结果取决于系统。(下一条提示 191。答案 30。)

- **提示 320:** 我们在本程序中未包含任何头文件，这是有原因的。(下一条提示 285。答案 41。)

- **提示 321:** 该程序不符合标准。(下一条提示 68。答案 6。)

- **提示 322:** 嘿，这不就是我们在程序 58 中刚做过的那个程序吗？不，实际上是你刚做过的那个程序，应用了一个修复。注意第 22 行漂亮的 static 声明。（但它仍然有问题。）（下一条提示 154。答案 64。）

- **提示 323:** 使用的数据结构是一棵非常不平衡的二叉树。(答案 74。)

- **提示 324:** 检查预处理器输出。(下一条提示 38。答案 112。)

- **提示 325:** 该程序需要 "blank"、"blank" 和 "blank"。(答案 23。)

- **提示 326:** g++ 编译器报告警告：

```
rect.cpp: In constructor `rectangle::rectangle(int, int)':
rect.cpp:20: warning: member initializers for 'const int rectangle::height'
rect.cpp:18: warning:   and 'const int rectangle::area'
rect.cpp:31: warning:   will be re-ordered to match declaration order
```

(答案 93。)

- **提示 327:** 预处理器遵循其自身规则。(下一条提示 201。答案 29。)

- **提示 328:** out_file 是什么？(下一条提示 75。答案 40。)

- **提示 329:** 当 store_it 执行时，var_array 类有两个实例。(下一条提示 355。答案 59。)

- **提示 330:** 当函数在派生类中未定义时，C++ 会到基类中查找。

那么是什么阻止 C++ 调用 base::print_it(int)？(答案 58。)

- **提示 331:** 我们确实将乘法结果存入 result 1863 次。因此循环正在执行。(下一条提示 128。答案 39。)

- **提示 332:** 16 位字中最左边一位的编号是多少？(下一条提示 144。答案 2。)

- **提示 333:** operator = 函数如何返回其结果？(答案 109。)

- **提示 334:** 赋值运算符存在问题。(下一条提示 357。答案 14。)

- **提示 335:** 你不能。(下一条提示 240。答案 44。)

- **提示 336:** 有事物，也有指向事物的指针。(下一条提示 196。答案 61。)

- **提示 337:** sizeof(array) 不是一个字符，'\0' 不是一个整数。C++ 不足够智能以察觉这一点。(答案 20。)

- **提示 338:** 注释以 /* 开头，以 */ 结尾。(下一条提示 106。答案 91。)

- **提示 339:** 问题在于我们第二次抛出异常。(下一条提示 345。答案 55。)

- **提示 340:** 一个名称所包含的内容比你想象的要多。(下一条提示 71。答案 33。)

- **提示 341:** 如果你进行了频率分析，就会发现输出中缺少数字 8 和 9。(下一条提示 299。答案 53。)

- **提示 342:** 12 * 34 = 408。它总是等于 408。每个人都知道这一点，包括编译器。(答案 16。)

- **提示 343:** 对齐。(下一条提示 230。答案 103。)

- **提示 344:** 计算机为什么要执行测试 1>c？(答案 80。)

- **提示 345:** 第二个异常从栈析构函数抛出。(答案 55。)

- **提示 346:** 问题在第 5 行。(答案 79。)

- **提示 347:** g++ 编译器发出警告：

```
array2.cpp: In function 'int main()':
array2.cpp:17: warning: left-hand operand of comma expression has no effect
```

(下一条提示 17。答案 86。)

- **提示 348:** matrix [2] 是一个指针。(答案 86。)

- **提示 349:** MS-DOS 版本插入一个字符。(下一条提示 239。答案 5。)

- **提示 350:** 问题取决于编译器。(下一条提示 256。答案 114。)

- **提示 351:** 该程序打印：

```
At least one number is zero.
```

(下一条提示 280。答案 17。)

- **提示 352:** 该程序报告 64 位精度。(下一条提示 57。答案 73。)

- **提示 353:** 重新定义的 new 函数将 size 作为参数传递，这是有原因的。(答案 56。)

- **提示 354:** 该程序打印：

```
2 is prime
3 is prime
5 is prime
7 is prime
```

我们期望看到一堆消息告诉我们 4、6、8 和 9 不是质数。但出于某种原因，这些消息消失了。

(下一条提示 274。答案 67。)

- **提示 355:** 拷贝构造函数如何实现？(下一条提示 236。答案 59。)

- **提示 356:** 为了使代码工作，*in_port_ptr 需要被读取多少次？（至少在表面上看是这样。）(答案 9。)

- **提示 357:** 以下内容正在被赋值：

```
save_queue = a_queue
```

(答案 14。)

- **提示 358:** 编译时开关与 char 到 int 的转换处理方式有关。(答案 63。)

- **提示 359:** setjmp 和 longjmp 的作用是什么？(下一条提示 109。答案 66。)

- **提示 360:** 将其通过预处理器运行。(答案 46。)

- **提示 361:** 嘿，Steve，你就不能把这个程序做对吗？(下一条提示 265。答案 36。)

[1]Celerity 1000 是最早的 RISC 小型计算机之一。不幸的是，创建它的公司已经倒闭。

# 第三部分：答案

### 答案 1

问题在于一个大羊群包含 10,000 只羊。那就是 40,000 条腿。short int 能容纳的最大数字是 32,767。这小于 40,000，因此 (10,000*4) 会导致溢出，从而输出错误数据。

### 答案 2

问题在于以下语句：

```
// The bit we are printing now
short int bit = (1<<16);
```

它不会将变量 bit 设置为 1000 0000 0000 0000(b)。相反，它将其设置为 1 0000 0000 0000 0000(b)。不幸的是，它无法容纳 17 位，因此结果是它被设置为零。

因为它是零，位测试语句将始终失败，给出以下结果：

### 答案 3

全局类在 main 之前初始化。编译器不保证顺序。特别是，没有什么能保证 first_name 在使用前被初始化。因此，如果编译器选择了错误的顺序，程序将输出错误数据或崩溃。

### 答案 4

程序员以为他在 if 中放入了两条语句，但他忘记了花括号。

因此，语句：

```
if (size > MAX)
  std::cout << "Size is too large\n";
  size = MAX;
```

正确缩进后如下：

```
if (size > MAX)
  std::cout << "Size is too large\n";
size = MAX;
```

程序员应该写的是：

```
if (size > MAX)
{
  std::cout << "Size is too large\n";
  size = MAX;
}
```

### 答案 5

问题在于文件类型未指定为二进制 (ios::bin)。Microsoft Windows 运行库会编辑字符输出并插入 <carriage-return



每个 <line-feed (0xA)> 之前都有一个 (0xD)。这解释了文件中在 0A 字符之前多出的 0D。

## 答案 6：问题出在这一行：

```
6 void main()
```

main 函数不是 void 函数。它是 int 类型。该函数向操作系统返回一个退出码。编写良好的 "Hello World" 程序如下：

```
1 /***********************************************************************
2 * The "standard" hello world program. *
3 ************************************************************************/
4 #include <ostream>
5
6 int main()
7 {
8     std::cout << "Hello world!\n";
9     return (0);
10 }
```

我妻子最初学习编程时，这是她学的第一个程序（void 版本）。我把 void 改成了 int，她交上了作业。助教认为这是错的，并把它改了回去。

不用说，我对此很不高兴，并给他写了一封非常傲慢的信，告诉他 main 是 int 类型，并引用 C++ 标准的条款来证明这一点。他回信说，对此事非常友善。

## 答案 7：问题在于 sub.cpp 将 str 定义为字符数组（char []）。main.cpp 中的 extern 语句将 str 定义为字符指针（char *）。

在 C++ 中，字符数组和字符指针在几乎所有地方都可以互换。这是少数几个不可以互换的情况之一。在这种情况下，main 程序认为 str 是一个字符指针，因此会转到该位置并读取前四个字节，期望得到一个地址。前四个字节是 "Hell"，这不是一个地址，因此程序崩溃。

## 规避 1：始终在头文件中定义 extern。该头文件应始终由定义该项目的模块和使用该项目的每个模块包含。

## 答案 8：问题在于 ch 可能是有符号字符。这意味着如果 ch 是 0xFF，当转换为有符号整数以进行比较时，你会得到 int(ch)==-1 (0xFFFFFFFF)。这不等于 0xFF，因此比较失败。

## 规避 2：使用字符变量存储数字时要小心。它们可能不会按你的预期工作。

## 答案 9：问题在于优化器查看代码，发现我们读取了 *in_port_ptr 三次，然后丢弃了结果。优化器随后发现，通过删除第 20、21 和 22 行，可以优化程序并产生相同的表面结果。

解决方案是将端口指针声明为 volatile。在程序 107 中我们已经这样做了，但有些地方不太对劲。

## 答案 10：答案是 printf 格式（%d）与参数类型（double）不匹配。程序员本应编写：

```cpp
12 printf("pi is %f\n", M_PI);
```

## 答案 11：一个字符有 8 位，编号为 0 到 7。这些位可以用常量 (1 << 0) 到 (1 << 7) 表示。

不存在位号 8，因此表达式

```cpp
privs |= P_BACKUP; // P_BACKUP = (1 << 8)
```

什么也不做，因为它设置了字符边界之外的一个位。结果是，只有管理权限真正被设置。

## 答案 12：operator = 函数调用接受一个参数，类型为 data_holder。这种参数是按值传递的参数，因此会调用拷贝构造函数。编写拷贝构造函数的程序员决定走捷径，使用 operator = 来实现拷贝。因此 operator = 调用拷贝构造函数，拷贝构造函数调用 operator =，operator = 再调用拷贝构造函数……如此循环，直到栈溢出。

operator = 函数应将常量引用作为其参数类型：

```cpp
data_holder &operator = (
    const data_holder &old_data_holder) {
```

它还应返回一个 data holder 的引用。

## 规避 3：传递参数时，如果可能，请使用常量引用。这可以避免按值传递参数时进行拷贝的额外开销。

## 答案 13：问题出在 if 语句上。在第一个例子中：

```cpp
if (width < MIN) {
    std::cout << "Width is too small\n";
    width = MIN;
```

程序员忘记加上右花括号。这没关系；他通过忘记为下一个 if 语句加上左花括号来“补偿”：

```cpp
if (height < MIN)
    std::cout << "Height is too small\n";
    height = MIN;
```

如果我们正确缩进代码，就可以看到问题：

```
if (width < MIN) {
    std::cout << "Width is too small\n";
    width = MIN;
    if (height < MIN)
        std::cout << "Height is too small\n";
    width = MIN;
}
```

程序员本应编写的是：

```
if (width < MIN) {
    std::cout << "Width is too small\n";
    width = MIN;
}
if (height < MIN) {
    std::cout << "Height is too small\n";
    width = MIN;
}
```

## 答案 14：语句：

```
save_queue = a_queue
```

将大小为 30 的队列复制到大小为 20 的队列。换句话说，赋值运算符（按其实现方式）允许我们复制不同大小的队列。我们不应该被允许这样做。

解决这个问题有四种方法：

- 1. 使用 STL 队列类。
- 2. 将赋值运算符设为私有（不允许任何赋值）。
- 3. 修改赋值运算符，使其在队列大小不同时抛出异常。
- 4. 修改队列类，使你可以将不同大小的队列相互赋值。

## 答案 15：常量 02126 是八进制数，因为首位是零。因此在 C++ 中，02126（八进制）是 1110（十进制），而不是波士顿的邮政编码。

## 答案 16：问题在于编译器知道 12 * 34 等于多少，因此它不执行乘法，而是优化该语句并将其变为：

```
18      result = 408;
```

由于没有执行乘法，时间就不对了。程序 109 是修复此问题的尝试。

## 答案 17：问题在于程序员使用了按位与（&）而不是逻辑与。两个数字的结果是：

```
  3 0011
& 12 1100
--------
  0 0000
```

因此结果是 0，if 子句被跳过，else 子句被执行。

一些程序员使用简写：

```
if (x)
```

来代替

```
if (x != 0)
```

（我不鼓励这种简写。）

这是我不喜欢捷径的一个例子。编写 if 语句的更好方法是：

```
if (((i1 != 0) && (i2 != 0)))
```

发现这个 bug 后不久，我就告诉了一位同事。我解释了发生的情况，并说：“我现在知道 'and' 和 'and and' 之间的区别了。”我不确定什么更让我惊讶，是我编出这句话的事实，还是他理解了这句话的事实。

## 答案 18：问题在于 tmp_name 返回指向局部变量 name 的指针。当函数结束时，所有非静态局部变量的存储空间都会被回收。这包括 name 的存储空间。因此，返回的指针指向内存中一个随机的、未分配的区域。

接下来的函数调用很可能会覆盖该存储空间，并使 a_name 看起来非常奇怪。

解决此问题的方法是将 name 声明为 static。

（有关类似问题，请参见程序 59。）

## 答案 19：问题在于语句

```
bit >>= 1;
```

并不会将位向右移动一位。相反，它执行的是“有符号”移位，会复制符号位。因此

```
0x8000 >> 1 1000 0000 0000 0000 (b)
```

不是人们期望的

```
0x4000 0100 0000 0000 0000 (b)
```

而是

```
0xC000 1100 0000 0000 0000 (b)
```

由于这个问题，位测试会给出错误的结果。

## 答案 20：memset 的参数是：

```
memset(
    void *ptr, // Pointer to the data
    int value, // Value to set
    size_t size// Number of bytes to fill
);
```

在这种情况下，值是 sizeof(array)，要填充的字节数是 0。由于 size=0，什么也没做。

程序员本应编写：

```
memset(array, '\0', sizeof(array));
```

## 答案 21：C++ 标准规定，所有指针必须指向数组或数组之上。你不能指向数组之下。

在这个示例中，我们在 Intel 机器上有一个数组。按照 Intel 奇怪的指针术语，数组的地址是：

```
5880:0000
```

data_ptr 变量初始值为：

```
5880:001E
```

然后只要它大于 data，就会被递减。在递减过程中，data_ptr 变为

```
5880:0000
```

这等于数组 data 的地址，因此它又被递减了一次。（请记住，在这个内存模型中，只有地址部分会改变。）结果是：

```
5880:FFFE
```





现在

```
data_ptr >= data
```

被求值。但 data_ptr 现在远大于 data，所以程序继续运行。

结果是程序会覆盖随机数据，这可能导致系统崩溃。但如果没有崩溃，data_ptr 会回绕到：

```
5880:0000
```

，然后进程会继续运行。

## Answer 22：问题在于函数 max 返回对参数的引用。该参数是 3+4，是一个表达式。

C++ 实际调用 min 时所做的是：

- 1. 创建一个临时变量（tmp1）并将其赋值为 1+2
- 2. 创建一个临时变量（tmp2）并将其赋值为 3+4
- 3. 调用 max(tmp1, tmp2)

- 4. 该函数返回对 tmp2 的引用。

```
i = &tmp2
tmp1 destroyed
tmp2 destroyed
```

- 5. 变量 i 现在是对空无一物的引用。

问题在于返回对参数的引用。这会产生一个悬空引用。

## Answer 23：程序员在以下行的输出文本中没有加空格：

```
13     std::cout << "Twice" << number << "is" <<
14     (number * 2) << '\n';
```

因此，输出看起来像

```
Twice5is10
```

他本应写成：

```
std::cout << "Twice" << number << "is" <<
(number * 2) << '\n';  [spaces added]
```

## Answer 24：这是一个经典的死锁问题：

- 进程 1 需要资源 #1 和 #2。
- 进程 2 需要资源 #2 和 #1。

它们按此顺序获取资源。请记住，线程切换可能随时发生。

因此，存在一种竞争条件，可能会出现以下情况：

- 1. 进程 1 获取资源 #1
- 2. 线程切换到进程 2
- 3. 进程 2 获取资源 #2
- 4. 进程 2 尝试获取资源 #1
- 5. 资源 #1 不可用，因此进程休眠直到资源被释放（在此期间保持资源 #2 锁定）
- 6. 线程切换到进程 1
- 7. 进程 1 尝试获取资源 #2。它已被锁定，因此进程休眠直到资源被释放。（在此期间资源 #1 保持锁定。）

结果是，进程 1 在持有资源 #1 的同时等待资源 #2。在获得资源 #2 之前，它不会释放资源 #1。

进程 2 在持有资源 #2 的同时等待资源 #1。在获得进程 #1 之前，它不会释放资源 #2。

## Avoidance 4：定义锁定顺序（例如，必须按 #1、#2 的顺序获取锁）。获取多个锁时始终使用此锁定顺序。

### 替代方案：获取多个锁时，使用以下算法：

- 1. 尝试获取所有锁（如果不可用则不阻塞）。
- 2. 如果全部获取成功，则继续执行任务。
- 3. 如果没有获取到所有锁，释放已获取的锁，休眠一段时间，然后重试。

## Answer 25：问题在于以下语句：

```
if (n2 != 0)
```

这是 if 内部的赋值语句。如果我们重写代码以避免快捷方式，就会得到两条语句：

```
n2 = !0;
if (n2);
```

在此上下文中使用逻辑非（!0）会得到结果 1。因此，我们始终将 n2 赋值为 1，然后进行比较和除法。

!= 被颠倒写成了 =!，从而带来了意外结果。

该语句本应写成：

```
if (n2 != 0)
```

## Answer 26：问题在于：

```
diff[diff_index++] =
array[i++] - array[i++];
```

这告诉编译器：

- 1. 递增 i
- 2. 使用它来索引数组（第一次出现）
- 3. 递增 i
- 4. 使用它来索引数组（第二次出现）
- 5. 计算差值

问题在于步骤 1-4 可能以不同顺序发生：

- 1. 递增 i
- 2. 递增 i
- 3. 使用它来索引数组（第一次出现）
- 4. 使用它来索引数组（第二次出现）

包含许多副作用的语句会给 C++ 编译器留出搞乱事情的空间。

## Avoidance 5：将 ++ 和 -- 等副作用单独放在一行上。

## Answer 27：问题在于 "1" 是整数。数字 "3" 也是整数。
因此 "1/3" 是整数除法。

于是，以下语句：

```
12 result = 1/3; // Assign result something
```

会对 1 除以 3 执行整数除法。整数除法会截断小数部分，因此结果为 0。整数 "0" 被转换为浮点数并赋值给 result。

程序员本应这样写：

```
12 result = 1.0 / 3.0; // Assign result something
```

## Answer 28：scanf 函数使用起来非常棘手。在此程序中，语句：

```
22 scanf("%c %d", &oper, &value);
```

读取一个字符和一个整数。下次调用 scanf 时，它将读取另一个字符和整数。那么下一个字符是什么？让我们来看示例运行：

```
% calc
Enter operator and value:= 5
Total: 5
Enter operator and value:= 10
Bad operator entered
Total: 5
Enter operator and value:Bad operator entered
Total: 5
Enter operator and value:q
Bad operator entered
Total: 5
Enter operator and value:q
```

我们输入的第一行是：

```
+ 5
```

第一次 scanf 调用后，输入指针位于 5 后面的换行符之前。下一次尝试读取运算符，却读到了换行符。它继续读取，看到的是 + 而不是数字。结果造成了很多混乱。

## Avoidance 6：scanf 函数很难用对。但我有一个简单的处理此问题的方法：我从不使用它。相反，我始终使用 fgets 和 sscanf 的组合。

```
fgets(line, sizeof(line), stdin);
sscanf(line, "%c %d", &operator, &value);
```

## Answer 29：预处理器不理解 C++ 语法。当我们将 TOTAL 定义为 37 + 33 时，它字面上就是 37 + 33，而不是 70。

AREA 宏定义为：

```
37 + 33 * 10
```

运算符优先级接管并给出了错误答案。

## Avoidance 7：尽可能使用常量而非定义的宏。

## Avoidance 8：为所有定义非简单数值的 #define 加上括号。

### 示例：

```
// Total top size
#define TOP_TOTAL (TOP_PART1 + TOP_PART2)
```

## Answer 30：问题在于函数返回对局部变量的引用。这是不好的，因为局部变量在返回时被销毁；该引用就是所谓的悬空引用。它指向的东西已经不存在了。

当我们尝试打印已经不存在的字符串时，就会遇到麻烦。

## Avoidance 9：不要返回对局部变量的引用。

## Answer 31：问题在于 else 子句与最近的 if 匹配。缩进正确的代码如下：

```
23 if (balance < 0)
24    if (balance < - (100*DOLLAR))
25        cout << "Credit " << -balance << endl;
26    else
27        cout << "Debt " << balance << endl;
```

这并非程序员的本意。他想要做的是：

```
if (balance < 0) {
   if (balance < - (100*DOLLAR))
      cout << "Credit " << -balance << endl;
   } else
      cout << "Debt " << balance << endl;
```

## Avoidance 10：在 if、for、while 或其他控制语句控制的语句周围使用 {}。

（这是一种花哨的说法：不要写这样的代码。）

### 奖励问题：这修复了大部分问题，但该程序中仍有一个错误。是什么？（下一条提示 112。答案 38。）

## Answer 32：问题在于内存在构造函数中分配，但从未释放。

## Avoidance 11：始终在析构函数中 **delete** 在构造函数中 **new** 的内容。

未遵循此规则，因此每次创建栈时，堆的一部分就会永久消失。

## Answer 33：程序输出：

```
First: John
Last: Smith
Hello: John
Smith
```

问题在于 fgets 会读取包含换行符的一行。因此读取名时，读取的是 John\n。Smith 也是如此，结果就是我们看到的奇怪输出。

## Answer 34：for 语句末尾有一个多余的分号：

```
for (index = 1; index <= 10; ++index);
```

这意味着 for 完全不控制任何内容。缩进正确后，程序如下：

```
for (index = 1; index <= 10; ++index);
    std::cout << index << " squared " <<
        (index * index) << '\n';
```

或者添加一些注释后，看起来像这样：

```
for (index = 1; index <= 10; ++index)
    /* Do nothing */;
    std::cout << index << " squared " <<
        (index * index) << '\n';
```

由此可以看出，std::cout 行不在 for 循环内。

## Answer 35：问题在于我们声明了一个名为 remove 的局部变量。还有一个名为 remove 的标准函数。我们的局部变量在局部变量的作用域内隐藏了该函数。

该作用域在第 15 行的第一个 if 结束时结束。

下一条语句：

```
16   if (remove) {
```

检查函数 remove 的地址是否非零，如果是，则执行下一条语句。





int main()
{
    // Test for the existence of the file
    if (access("delete.me", F_OK)) {
        bool remove = true;
    }
    if (remove) {
        std::cout <<
        "Please remove 'delete.me'\n";
    }
    return (0);
}

## 避免 12：避免隐藏变量。

## 答案 36：问题在于我们返回的字符串定义为：

```
// The name we are generating
std::string name;
```

这是一个局部变量。子程序返回对该字符串的引用。但由于它是局部变量，会在函数结束时被销毁。这意味着当我们使用结果时，保存结果的变量已被销毁。

## 答案 37：问题在于反斜杠字符被用作转义字符。因此 \n 是换行符。\new 是 <newline>\ew。

所以字符串 \root\new\table 解码为

```
"<return>oot<ewline>\ew<table>able"
```

程序员真正想要的是：

```
const char name[] = "\\root\\new\\table"; // DOS path
```

讽刺的是，此规则不适用于 #include 文件名，因此

```
#include "\usr\include\table.h"
```

可以正常工作且正确。

## 答案 38：问题在于语句：

```
if (balance < 0)
```

这用于检查客户是否欠公司钱。因此，客户可能会看到如下消息：

你欠 0。

### 注意

这实际上发生在一个人身上。他收到了一张 0.00 美元的账单。他给公司打了电话，他们道歉了，下个月他又收到了一张 0.00 美元的账单。这种情况持续了很多个月。每次他给公司打电话，他们都会道歉并告诉他会修复问题，但什么也没发生。

他甚至被收取了 5% 的滞纳金。这使他的账单变成了 0.00 美元。

最后，他给他们寄了一张 0.00 美元的支票。

那周，他接到了银行的一通恶意电话。“你为什么开出这样的支票？”他们追问。

看来这张支票导致其计算机系统崩溃。因此支票被退票，下周他又收到了一张 0.00 美元的账单。

## 答案 39：问题在于优化器很聪明。它看到我们正在计算

```
factor1 * factor2;
```

在 for 循环内部。如果将此移到 for 循环外部，结果不会改变，但速度会更快。因此，该程序的优化版本只执行一次乘法：

```
17   int register1 = factor1 * factor2;
18   // We know that 1863 multiplies
19   // delay the proper amount
20   for (i = 0; i < 1863; ++i)
21   {
22     result = register1;
23   }
```

要修复此问题，我们需要将 factor 声明为 volatile。

```
1  /**********************************************************************
2  * bit_delay -- Delay one bit time for                    *
3  *   serial output.                                    *
4  *                                                  *
5  * Note: This function is highly system            *
6  *   dependent. If you change the                *
7  *   processor or clock it will go bad.        *
8  ***********************************************************************/
9  void bit_delay(void)
10 {
11   int i;   // Loop counter
12   volatile int result;// Result of the multiply
13
14   // Factors for multiplication
15 volatile int factor1 = 12;
16 volatile int factor2 = 34;
17
18 // We know that 1863 multiples delay
19 // the proper amount
20 for (i = 0; i < 1863; ++i)
21 {
22 result = factor1 * factor2;
23 }
24 }
```

正是这样的事情让嵌入式编程变得如此简单。

## 答案 40：问题在于 ostream 是按值传递的。你无法复制流变量。（如果你这样做，将意味着系统必须复制文件。）应将参数改为按引用传递的参数。

```
void print_msg_one(
// File to write the message to
class ostream &out_file,
// Where to send it
const char msg[]
)
```

## 答案 41：问题在于语句：

```
strcat(file_name, '/');
```

strcat 函数接受两个字符串作为参数。在此示例中，我们给它传了一个字符串和一个字符。由于没有原型，C 无法进行参数检查；错误的参数被传递给 strcat，这让它非常困惑。

## 避免 13：所有函数都应显式声明。切勿让 C 隐式声明它们。确保包含定义所用所有函数原型的头文件。

## 答案 42：带符号的一位数字可以有两个值之一：0 和 -1。

语句：

```
printer_status.online = 1;
```

失败，因为一位宽字段无法保存值 1。（因此它会溢出并将变量赋值为 -1！）结果是下一条语句：

```
if (printer_status == 1)
```

失败。

## 避免 14：单位字段应为无符号。

## 答案 43：在 MS-DOS 上你会看到类似：

答案是 4C>;#
(# 是光标)

在 UNIX 上你可能会看到类似：

答案是 4$ #

问题在于程序员在 std::cout 语句末尾没有添加换行。结果是程序运行，输出一条语句，然后退出，光标停留在行尾。随后命令处理器运行，并在程序输出旁边输出其提示符（MS-DOS 为 C:>，UNIX 为 $）。

### 程序员应该编写的是：

std::cout << "The answer is " << result << '\n';

## 答案 44：逗号可用于分隔 C++ 语句。用法如下：

if (x)
std::cout << "X set. Clearing\n", x = 0;
（请不要这样编程！）

### 语句

one_million = 1,000,000;

### 与以下相同：

one_million = 1,
000,
000;

### 或

one_million = 1;
000;
000;

由此可以看出，为什么我们的输出是 1。

## 答案 45：问题在于表达式 ch+1 是一个整数（值 66），C++ 检测到这一点并调用 std::cout.operator <<(int) 函数，输出一个整数。

### 程序员应该编写的是：

std::cout << static_cast<char>(ch+1);
std::cout << static_cast<char>(ch+2);

## 答案 46：输出为：

```
The double of 1 is 2
The double of 2 is 3
The double of 3 is 4
The double of 4 is 5
The double of 5 is 6
```

原因是 DOUBLE(i+1) 展开为：

```
(i+1 * 2)
```

当 C++ 看到此内容时，它会将 1 乘以 2 然后加上 i。这不是程序员想要的结果。

## 避免 15：尽可能使用内联函数而非宏。

## 避免 16：始终将宏的参数放在 () 中。示例：

```
#define DOUBLE(X) ((X) * 2)
```

## 答案 47：语句：

```
if (amount = 0)
```

将 0 赋值给 amount，然后比较结果是否不为零。结果为零，因此执行 else 子句。

程序员应该将语句写为：

```
if (amount == 0)
```

### 注意

我教编程时最有成就感的经历之一，是在课程结束大约两个月后遇到一名学生。

> "Steve," 他说。"我必须告诉你，在课上我曾觉得你对这个'=' 与 '==' 的问题有点过分——直到昨天。你看，我写了我的第一个真正的程序，猜猜我犯了什么错误？"

## 答案 48：使用语句：

```
i = 3 - i;
```

### 注意

此算法最初在一篇文章中被发现，作为如何不做此事的示例。作者“理想”的做法是使用以下代码：

```
switch (i) {
 case 1:
 i = 2;
 break;
 case 2:
 i = 1;
 break;
 default:
 std::cerr << "Error: i is not 1 or 2\n";
 exit (99)
 }
```

作者想要表达的观点是，你应该在代码中检查非法值。

目光敏锐的读者可能会注意到此代码中存在语法错误。原始文章中“理想”解决方案也存在类似问题。换句话说，作者呈现为“理想”的代码无法工作。

## 答案 49：问题在于 C++ 的运算符优先级并非程序员所想的那样。+ 运算符优先于 <<，因此
y = x<<2 + 1;

会被解析为：
y = x << (2+1);

结果是 1<<4 或 8。

## 避免 17：使用简单的 C++ 优先级规则：
- 1. *, / 和 % 优先于 + 和 -。
- 2. 将其他所有内容放在 () 中。

## 答案 50：它打印
Hello
Hello

问题在于当 fork 发生时，printf 缓冲区中有数据。fork 会创建两个进程副本和两个 printf 缓冲区中数据的副本。因此，当缓冲区后来被刷新时（在两个进程中），我们会从每个进程中得到一个 Hello。

## 答案 51：程序员从未费心初始化 sum。你不能指望未初始化的值包含任何内容。因此 sum 可能初始为 0、5190、123、5 或其他值。




程序员本应编写的是：

```
9 int sum = 0;
```

## 答案 52: 问题出在这一行

```
flags |= CD_SIGNAL;
```

此操作未受线程切换保护。在复杂指令机器上，此操作的汇编代码如下：

```
; 80x86 assembly
orb $2,flags
```

线程切换仅发生在指令边界处。因此，在 80x86 机器系列上，此操作不会被中断。

但在 RISC 机器（如 Sparc）上，代码略有不同：

```
1. sethi %hi(flags),%o0 ; Get the address of the flags in %o0,%o1
2. sethi %hi(flags),%o1
3. ld [%o1+%o(flags)],%o2 ;%o2 = contents of the variable flags
4. or %o2,2,%o1 ;%o1 = The results of setting the flag
5. st %o1,[%o0+%o1(flags)] ;Store results in %o0
```

因此，现在 C++ 语句是可中断的。特别是，可能发生以下情况：

- 1. 程序运行并完成指令 3。此时，flags 的值在寄存器 %o2 中。
- 2. 发生线程切换。
- 3. 其他进程修改 flags。
- 4. 线程切换回来。
- 5. flags 的旧值在寄存器 %o2 中。
- 6. 设置该位并存储结果。由于包含了 flags 的旧值，其他线程所做的任何更改都会被意外丢弃。

解决此问题的方法是使用锁来防止在语句期间发生任务切换。

## 答案 53: 语句：

```
48 printf("%o\t", matrix[row][col]);
```

以八进制打印答案。程序员犯了一个错误，在想要 %d 的地方放了 %o。结果是数字是正确的，只是进制不对。

## 答案 54: 问题是在浮点数中无法精确表示 1/3。让我们看看用十进制相加会发生什么。

```
1/3 = 0.33333
1/3 = 0.33333
1/3 = 0.33333
-------
0.99999
```

由于舍入误差，结果不是 1。

请记住，使用浮点数时，数字是不精确的。

## 答案 55: 问题是我们在析构函数中抛出异常。

当程序到达以下行时：

```
if (i3 < 0)
    throw (problem("Bad data"));
```

异常代码接管。它销毁所有局部变量。这包括变量 a_stack。

当 a_stack 被销毁时，会调用析构函数：

```
~stack(void) {
    if (count != 0) {
        throw (problem("Stack not empty"));
    }
}
```

析构函数抛出异常。C++ 不喜欢在异常中抛出异常。当这种情况发生时，程序会调用 terminate() 函数。

如果要捕获第二个异常和其他类似的异常问题，请使用标准函数 set_terminate 来建立一个处理意外问题的函数。

## 避免 18: 不要在析构函数中抛出异常。

## 答案 56: 问题是重新定义的 new 函数实现不正确。程序员假设当有人执行

```
new fast_bit_array
```

时，分配对象的大小是 sizeof(fast_bit_array)。当 fast_bit_array 用作基类时，情况并非如此。在这种情况下，分配内存的大小是派生类 safe_bit_array 的大小，它比 fast_bit_array 大，从而导致内存混乱。

## 避免 19: 除非你确定自己在做什么，否则不要定义自己的 operator new 函数。如果你确定你知道自己在做什么，请确保你真的确定。即便如此，除非绝对必要，否则也不要这样做。

## 答案 57: 问题是存在两个变量声明：

```
File: main.cpp

    int value = 20;
```

```
File: check.cpp

    int value = 30;
```

这意味着 value 被设置为 20 或 30。但是哪一个？结果取决于编译器。如果你希望 value 局限于声明它的文件，你需要将它们声明为 static：

```
File: main.cpp

    static int value = 20;
```

```
File: check.cpp

    static int value = 30;
```

或者更好的做法是，给它们两个不同的名称。

## 答案 58: 根据 C++ 标准，一旦你定义了与基类成员函数同名的派生类成员函数，该名称的所有成员函数都将被隐藏：

因此 der::print_it(float) 隐藏了 base::print_it(float) 和 base::print_it(int)。

当我们调用 print_it(2) 时，C++ 会查找可使用的 print_it 版本。唯一可见的 print_it 是 der::print_it(float)。C++ 更希望有一个以 int 作为参数的函数，但它知道如何将 int 转换为 float，因此将 2 提升为 2.0 并使用 der::print_it(float)。

## 答案 59: 问题是我们没有定义拷贝构造函数。当这种情况发生时，C++ 会为你定义一个，并且通常做得很差。

拷贝构造函数定义如下：

```
var_array(const var_array &other) {
    data = other.data;
    size = other.size;
}
```

拷贝构造函数被调用以创建 an_array 的副本用于函数 store_it。数据指针被复制。

当 var_array::~var_array 在 pushy 末尾被调用时，它将数据返回到堆中。

当 var_array::~var_array 在 main 末尾被调用时，它将相同的数据返回到堆中。因为我们两次删除相同的内存，结果是堆损坏。

## 避免 20: 请始终以某种方式声明拷贝构造函数。三种主要方式是：

- 1. 隐式声明它。
- 2. 如果你永远不希望任何人能够调用它，请将其声明为私有：

```
private:
    var_array (const var_array &);
    // No one can copy var_arrays
```

- 3. 如果默认有效，请使用注释：

```
// Copy Constructor defaults
```

在你的程序中。这样你就告诉阅读你代码的人，你已经考虑过这一点，并且知道 C++ 默认值不会成为问题。

## 答案 60: 程序员有一个非常不好的习惯，即打开文件后不关闭它们。很快，打开的文件数量将达到最大值，系统将不允许他再打开任何文件。

需要在代码的关键点添加关闭操作：

```
int fd = open(cur_ent->d_name, O_RDONLY);
if (fd < 0)
    continue; // Can't get the file so try again

int magic;
int read_size = read(fd, &magic, sizeof(magic));
if (read_size != sizeof(magic)) {
    close(fd); // <---- added
    continue;
}

if (magic == MAGIC) {
    close(fd); // <---- added
    return (cur_ent->d_name);
}
close(fd); // <---- added
```

此外，程序员使用 opendir 打开目录。他从不关闭它。因此需要 closedir。

```
void scan_dir(
    const char dir_name[] // Directory name to use
)
{
    DIR *dir_info = opendir(dir_name);
    if (dir_info == NULL)
        return;
    chdir(dir_name);
    while (1) {
        char *name = next_file(dir_info);
        if (name == NULL)
            break;
        std::cout << "Found: " << name << '\n';
    }
    closedir(dir_info); // <---- added
}
```

## 答案 61: 问题是语句：

```
5 const char *volatile in_port_ptr =
    6 (char *)0xFFFFFE00;
```

告诉 C++ 指针是 volatile。所指向的数据不是 volatile。结果是优化器仍然会将我们优化掉。解决方案是将 volatile 放在修改所指向数据的位置。我们还在声明中添加了 const 以确保指针不能被修改。生成的声明如下：

```
4 // Input register
5 volatile char *const in_port_ptr =
6     (char *)0xFFFFFE00;
7
8 // Output register
10 volatile char *const out_port_ptr =
11     (char *)0xFFFFFE01;
```

这告诉 C++：

- in_port_ptr 是一个 const 指针，不能被修改。
- in_port_ptr 是一个 volatile char，其值可以在正常 C++ 编程规则之外更改。

## 答案 62: 问题是注释：

```
10 base = 5; /* Set the base of the triangle
```

不包含闭合注释。因此它继续吞噬下面的语句：

```
10  base = 5; /* Set the base of the triangle */
11  height = 2; /* Initialize the height */
```

由此很容易看出为什么 height 没有被设置。

## 答案 63: 问题是 getchar 返回一个 int。我们将其赋值给一个字符。有些系统将字符视为无符号字符。结果是当我们获取 EOF (-1) 时，系统会赋值

```
ch = (unsigned char)(-1)
```

或 ch = 0xFF。然后它将 0xFF 与 -1 进行比较（它们不相同）并且不退出循环。

这个程序在风格上也是一场灾难。每个 C++ 程序员的目标应该是编写清晰的程序。这个程序是为了紧凑而编写的。一个好得多的程序是：

```
1 /********************************************************************
2 * copy -- Copy stdin to stdout.                                    *
3 ********************************************************************/
4
5 #include <stdio.h>
6
7 int
8 main()
9 {
10 while (1) {
11 {
12 int ch; // Character to copy
13
14 ch = getchar();
15
16 if (ch == EOF)
17 break;
18
19 putchar(ch);
20 }
21 return (0);
22 }
```

## 答案 64: 输出是：

```
Name (a) : /var/tmp/tmp.2
Name (b) : /var/tmp/tmp.2
```

这样做的原因是，虽然我们有两个指针，但它们都指向一个变量 name。当 tmp_name 第一次被调用时：

```
a_name --> name = "/var/tmp/tmp.1"
```

第二次调用后：

```
b_name --> name = "/var/tmp/tmp.2"
```




但是 a_name 也指向 name，所以：

```
a_name --> name = "/var/tmp/tmp.2"
b_name --> name = "/var/tmp/tmp.2"
```

第二次调用覆盖了正在用于保存第一次调用结果的存储空间。

解决这个问题的一个方法是在每次调用后复制字符串，或者让调用者提供自己的字符数组用于 name 存储。

另一种解决方案是使用 C++ 风格的字符串，它们会自行处理内存分配。

## 答案 65

每次 put 后面都跟着一个 flush。这意味着每输出一个字符就会进行一次系统调用。系统调用代价高昂，会占用大量 CPU 时间。

换句话说，虽然 I/O 库是为缓冲 I/O 设计的，但过多的 flush 调用迫使它一次一个字符地进行非缓冲 I/O。

我们需要在每个块结束时执行 flush，以确保远程系统接收到完整的块。这里说的是块，而不是字符，因此可以通过将 flush 移动到块发送之后来加快系统速度：

```
for (i = 0; i < BLOCK_SIZE; ++i) {
    int ch;
    ch = in_file.get();
    serial_out.put(ch);
}
serial_out.flush();
```

## 答案 66

setjmp 标记代码中的一个位置。longjmp 调用会跳转到该位置。它直接跳转过去，不经过“起点”，也不收取 200 美元。它还会跳过栈上所有变量的析构函数。在这种情况下，由于 std::string 的析构函数会释放字符串分配的内存，因此会发生内存泄漏。

这是因为 setjmp 和 longjmp 是 C 函数，不应在 C++ 中使用。

## 规避 21

在 C++ 程序中不要使用 setjmp 和 longjmp。改用异常。

## 答案 67

在 default 情况下：

```
default:
    std::cout << i << " is not prime\n";
    break;
```

"default" 关键字拼写错误。结果是 C++ 编译器认为 "default" 是一个 goto 标签。

## 答案 68

printf 函数会缓冲其输出。在缓冲区填满或发送换行符之前，它不会实际写入任何内容。

因此，程序执行到 printf 时，“Starting”消息进入缓冲区而不是屏幕，接着执行 average 函数并发生除以零错误。

结果是“Starting”消息丢失，让我们误以为 average 从未被调用。

解决这个问题的方法是在起始消息后显式刷新缓冲区：

```
printf("Starting.....");
fflush(stdout);
```

## 警告

缓冲区何时刷新的规则取决于正在写入的文件类型。规则如下：

- 如果 stdout 或 stderr 被写入屏幕，则输出会被缓冲，直到：
  - 写入一行时。
  - 读取 stdin 时。
  - 缓冲区填满时。
- 如果 stdout 或 stderr 被写入磁盘，则输出会被缓冲，直到：
  - 缓冲区填满时。

（这些可能是你在系统上发现的规则。实际规则取决于具体系统。）

## 答案 69

问题是程序员写了：

```
std::cout << "Hello World!/n";
```

而不是：

```
std::cout << "Hello World!\n";
```

因此输出实际上是：

```
Hello World/n
```

## 答案 70

问题是该语句：

```
while (
(std::strcmp(cur_cmd->cmd, cmd) != 0) &&
cur_cmd != NULL)
```

该语句先检查 cur_cmd->cmd 指向的数据，然后再检查 cur_cmd->cmd 是否有效。在某些系统上，解引用 NULL（如果我们到达列表末尾就会这样做）会导致核心转储。

在 MS-DOS 和其他有缺陷的系统上，没有内存保护，因此允许解引用 NULL，尽管会得到奇怪的结果。Microsoft Windows 修复了这个问题，解引用 NULL 指针会导致常规保护故障（GPF）。

循环应该写成：

```
while (
(cur_cmd != NULL) &&
(std::strcmp(cur_cmd->cmd, cmd) != 0))
```

但即便如此也很棘手。该语句依赖于 C++ 标准正确实现。该 C++ 标准规定，对于 &&，首先对第一部分求值。如果第一个项为假，则跳过第二个项。为了保险起见，最好将其写成：

```
while (1) {
if (cur_cmd == NULL)
break;
if (std::strcmp(cur_cmd->cmd, cmd) == 0)
break;
```

## 答案 71

### 1. 对齐

某些机器要求长整数值按 2 字节或 4 字节边界对齐。有些则不需要。C++ 会在结构中插入填充字节以使内容对齐。

因此在一台机器上，结构体将为：

```
struct data {
char flag; // 1 byte
long int value; // 4 bytes
};
```

总共 5 字节。而在另一台机器上可能为：

```
struct data {
char flag; // 1 byte
char pad[3]; // 3 bytes (automatic padding)
long int value; // 4 bytes
};
```

总共 8 字节。

### 2. 字节序

某些机器使用字节序 ABCD 写出长整数。其他机器使用 DCBA。这导致无法移植。

### 3. 整数大小

64 位机器即将到来。这意味着在某些系统上，long int 是 64 位，而不是 32 位。

## 答案 72

我们有一个名为 safe stack 的派生类数组。在 C++ 中，可以使用基类指针（stack*）指向派生类（safe_stack）。系统只能看到对象的基类部分，但你仍然可以指向它。

![](img/fd57250d9710af5904d77c59c6a6ff84_423_0.png)

现在，指针可以指向类的单个实例或对象数组。

![](img/fd57250d9710af5904d77c59c6a6ff84_423_1.png)

因此我们有以下两条规则：

- 基类指针可以指向派生对象。
- 对象指针可以指向对象数组。

由此我们可以得出：

- 基类指针可以指向派生对象数组。

这是错误的。

问题是派生对象数组与基类对象数组不同。

![](img/fd57250d9710af5904d77c59c6a6ff84_424_0.png)

因此，如果我们取一个基类指针并将其指向派生数组，内存布局将是错误的。

![](img/fd57250d9710af5904d77c59c6a6ff84_424_1.png)

## 规避 22

使用 STL vector 模板而不是数组。它可以避免很多问题。

## 规避 23

不要将基类数组作为参数传递。

## 答案 73

问题是编译器为程序生成机器代码的方式。

该语句：

```
if (number1 + number2 == number1)
```

生成类似于：

```
movefp_0, number1
add fp_0, number2
movefp_1, number1
fcmpfp_0, fp_1
jump_zero out_of_the_while
```

在此示例中，fp_0 和 fp_1 是浮点寄存器。在浮点协处理器中，寄存器具有最大可用精度。因此在此示例中，虽然数字可能只有 32 位，但浮点处理器使用 80 位进行操作，从而报告高精度。

这种问题在大多数带有浮点处理器的机器上都会发生。另一方面，如果你使用软件执行浮点运算的旧机器，可能会得到正确答案。这是因为一般来说，软件浮点运算仅使用足够完成工作的位数。

要修复程序，我们需要将主循环改为：

```
while (1)
{
// Volatile keeps the optimizer from
// putting the result in a register
volatile float result;

result = number1 + number2;
if (result == number1)
break;
```

## 答案 74

问题是单词按字母顺序存储在输入文件中，且树不平衡。因此，插入单词时会构建以下数据结构：

![](img/fd57250d9710af5904d77c59c6a6ff84_425_0.png)

结果是我们得到了一个链表，而不是树。单词被添加到链表末尾（代价高昂），查找通过线性搜索进行（同样代价高昂）。

平衡二叉树可以解决这个问题。

## 答案 75

问题是我们的代码中有以下语句：

```
an_array = an_array;
```

这被伪装成：

```
to_array = from_array;
```

operator = 函数会删除目标数组的数据。这本来没问题，但源数组是同一个栈，因此其数据也会被销毁。

解决办法是在 operator = 函数中显式检查自赋值：

```
array & operator = (const array &old_array) {
if (this == &old_array)
    return;
```

## 规避 24

operator = 函数应检查自赋值。

## 答案 76

问题是 strcmp 在字符串相等时返回 0，否则返回非零值。这意味着如果你有以下语句：

```
if (strcmp(x,y))
```

仅当字符串 _不相等_ 时，if 才会执行。

## 规避 25

使用

```
if (strcmp(x,y) != 0)
```

来测试两个字符串是否相等。这比 if (strcmp(x,y) 更清晰，而且有效。

## 规避 26

尽可能使用 C++ string 类而不是旧式 C 风格字符串。这样你就可以使用关系运算符（<、>、== 等）而不是 strcmp。

## 答案 77

问题是以下代码：

```
while (first != NULL) {
	delete first;
	first = first->next;
}
```

它先删除数据，然后又使用它。删除后，东西理应消失。

## 规避 27

delete 或 free 后，始终将指针设置为 NULL。

当代码加入一点保护措施时，问题就很明显了：

```
delete first;
first = NULL;
first = first->next;
```

此外，由于将 first 设置为 NULL 的额外保护，如果我们确实尝试使用该指针，将以明确定义的方式中止（在大多数系统上）。





## 回答 78：变量的类型如下：

- sam 是一个字符指针（char *）。
- joe 是一个字符（char）。

预处理器处理后，声明变为：

```
char * sam, joe;
```

## 避免 28：使用 typedef 定义新类型，而非 #define。

## 回答 79：C++ 没有 ** 运算符。（至少对于整数而言。）因此 (12 ** 2) 是一个无效的结构。

问题在于，这种错误语法隐藏在一个预处理器宏中，直到第 16 行才会被展开。这就是为什么第 16 行是出现语法错误的那一行。

## 避免 29：尽可能使用 const 而非预处理器宏。该语句：

```
const int GROSS = (12 ** 2);
```

仍然会生成错误消息，但至少行号是正确的。

## 回答 80：问题在于比较的结果是整数 1 或 0。因此表达式：

```
if (a > b > c)
```

变为

```
if ((a > b) > c)
```

因为 a 大于 b，a > b 的结果是 1，因此我们现在有

```
if (1 > c)
```

这为假，因此执行 else 子句。

## 回答 81：程序员怀疑在读取数据项 #500 时发生了奇怪的事情。他想在读取该项之前设置一个断点。

问题是，如果他在 get_data 的开头设置断点，他必须执行 500 次调试器 continue 命令才能到达他想要的位置。

所以他在以下行设置断点：

```
seq = seq;
```

注意：更高级的调试器允许用户设置跳过计数，以跳过前 x 次断点停止。我们友好的程序员没有这样好的工具。

## 回答 82：程序员用分号结束 #define 声明。由于预处理器对事物相当照本宣科，分号成为文本的一部分。结果是 USABLE 被定义为：

```
8.5; -1.0;;
```

text_width 的初始化现在变为

```
double text_width = 8.5; -1.0;;
```

或者，正确缩进后，

```
double text_width = 8.5;
-1.0;
;
```

由此我们可以看出问题所在。

## 避免 30：尽可能使用 const 而非 #define。

## 回答 83：问题是缓冲区是一个局部变量。这意味着它在函数调用结束时会消失。不幸的是，printf 不知道这一点，因此之后它仍会将数据写入其中。

下面这行

```
printf("That's all\n");
```

仍会尝试使用该局部变量。

要修复此问题，请将缓冲区声明为 static：

```
static char buffer[BUFSIZ];
```

## 回答 84：问题是优化器。优化器知道变量 debugging 为零。它始终为零。

既然知道了这一点，让我们来看看这个语句：

```
if (debugging)
```

这始终为假，因为 debugging 始终为零。因此此块永远不会执行。这意味着我们可以优化代码：

```
13 if (debugging)
14 {
15   dump_variables();
16 }
```

为以下语句：

```
// Nothing
```

现在让我们看看 debugging 被使用的次数。它在第 11 行初始化，在第 13 行使用。第 13 行被优化掉了，因此 debugging 从未被使用。如果一个变量从未被使用，它可以被优化掉。

结果是一个看起来如下的优化程序：

```
9 void do_work()
10 {
11   // Declaration optimized out
12 }
13
14 // Block optimized out
15 //
16 // End of block that was removed
17 // Do real work
18 }
```

现在我们的程序员想使用 debugging 变量来帮助他调试。问题是优化后没有 debugging 变量。

问题是 C++ 不知道程序员打算使用魔法（调试器）在它背后更改变量。如果你打算做这样的事情，必须告诉编译器。这可以通过将 debugging 变量声明为 volatile 来完成。

```
static volatile int debugging = 0;
```

"volatile" 关键字告诉 C++：“诸如中断例程、调试器命令或其他东西可能会在它背后更改此变量。你不能对其值做任何假设。”

## 回答 85：printf 语句：

```
11 printf("The answer is %d\n");
```

告诉 C 打印一个整数，但未提供一个。printf 函数不知道这一点，因此它会从栈中取下一个数字（某个随机数）并打印它。

程序员应该写的是：

```
printf("The answer is %d\n", answer);
```

## 回答 86：问题是使用 matrix[1,2]。C++ 中的逗号运算符仅返回第二部分的结果。因此表达式 "1,2" 告诉 C++ 丢弃第一部分（1），值为 2。所以 matrix[1,2] 实际上是 matrix[2]。这是指向整数数组的指针，C++ 会将其视为指针进行打印。这就是为什么会打印出奇怪值的原因。

程序员真正想要的是：

```
matrix[1][2]
```

## 回答 87：++ 的前缀版本返回递增后的数字。

因此

```
++++i;
```

告诉 C++ 递增 i，返回结果，然后再次递增变量 i。

++ 的后缀版本（i++）返回变量的副本，然后递增它。

所以

```
++++i
```

- 1. 告诉 C++ 制作 i 的副本（称为 tmp_1）
- 2. 递增 i
- 3. 在 tmp_1 上完成其余工作
- 4. 制作 tmp_1 的副本（称为 tmp_2）
- 5. 递增 tmp_2
- 6. 将 tmp_1 作为表达式的值返回

注意：C++ 不允许你在整数上使用 ++++。只有通过添加一些类的花哨把戏才能做到这一点。

## 避免 31：单独使用 ++ 和 --。

## 回答 88：问题是宏：

```
#define SQR(x) ((x) * (x))
```

当以以下方式调用时

```
SQR(++number)
```

这将展开为

```
((++number) * (++number))
```

这会递增 number 两次，而不是程序员意图的一次。更糟糕的是，编译器可以对各种操作的顺序做出一些决定；因此，此表达式的结果取决于编译器。

## 避免 32：使用内联函数而非参数化宏。

## 避免 33：将 ++ 和 - 单独放在行上。

## 回答 89：优化器知道，虽然子程序计算了 result 的值，但并未使用它。因此，无论是否计算 result，程序的运行结果都相同。于是，优化器查看循环：

```
20   for (i = 0; i < 1863; ++i)
21   {
22       result = factor1 * factor2;
23   }
```

被优化为：

```
20   for (i = 0; i < 1863; ++i)
21   {
22       /* Do nothing */;
23   }
```

当然，我们不需要什么都不做 1,863 次，因此这被优化为：

```
20   /* No loop needed */
21   {
22       /* Do nothing */;
23   }
```

这已经是能优化的极限了。防止优化器对我们这样做的方法是将变量 result 声明为 volatile。程序 110 展示了添加此修复后会发生什么。

## 回答 90：C++ 使用基于零的索引。因此对于数组 [5]，有效元素为：

```
array[0], array[1], array[2], array[3], array[4]
```

然而，程序员使用的是元素 1-5。不存在数组 [5]，因此程序会修改随机内存，导致内存损坏。

这就是为什么大多数 C++ 程序不使用诸如以下的语句：

```
for (i = 1; i <= 5; ++i) {
```

相反，它们使用以下方式计数：

```
for (i = 0; i < 5; ++i) {
```

## 回答 91：问题是，使用以下语句时：

```
result=result/*divisor; /* Do divide */;
```

第一个 /*（语句中间的那个）会启动注释；它不执行除法。因此该语句为：

```
result = result /* a very big comment */;
```

## 避免 34：在运算符周围加空格。这不仅可以避免问题，还能使程序更易读。

```
result=result /*divisor; /* Do divide */;
```

## 回答 92：问题是线程切换可能随时发生。

当 count > 0 时，写入者会从缓冲区移除一个字符。读取者执行两个步骤：

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

但在这两个步骤之间可能发生线程切换。

因此，可能发生以下情况：

```
reader:++count; // We've got a new character
thread switch to writer
writer: check count > 0 -- it is
writer: Get the character
thread switch to reader
reader: Put the character in the buffer AFTER writer has already read it.
```

一个解决方案是更改步骤的顺序

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

为

```
*in_ptr = ch;// Store the character
++count; // We've got a new character
```

依赖指令顺序来保护共享数据既困难又棘手。





告诉任务管理器你正在执行一组不可中断的语句要好得多、简单得多。在 pthreads 中，这是通过互斥锁完成的：

```
pthread_mutex_lock(&buffer_mutex);
++count;
*in_ptr = ch;
++in_ptr;
pthread_mutex_unlock(&buffer_mutex);
```

## 答案 93：成员变量按声明顺序初始化.

在这种情况下，语句：

```
) : width(i_width),
        height(i_height),
        area(width*height)
```

按声明顺序执行：1) area，2) width，3) height。这意味着 area 使用未定义的 width 和 height 值进行初始化，然后才初始化 width 和 height。

## 避免 35：编写构造函数，使变量按声明顺序初始化。（如果不这样做，编译器会替你完成，并引起混淆。）

## 避免 36：永远不要使用成员变量来初始化其他成员变量。

## 答案 94：在 K&R 风格函数中，参数声明紧跟在第一个左花括号之前。

这意味着声明：

```
int sum(i1, i2, i3)
{
```

声明了三个默认（int）类型的参数。之后的任何内容都声明为局部变量。

特别是

```
int sum(i1, i2, i3)
{
    int i1;   /* Local variable, not parameter */
    int i2;   /* Local variable, not parameter */
    int i3;   /* Local variable, not parameter */
```

结果是程序没有对三个参数求和，而是将三个未初始化的局部变量相加。难怪我们会得到奇怪的结果。

## 答案 95：问题出在语句：

```
24 sscanf(line, "%c %d", oper, value);
```

sscanf 函数以指针作为其参数。（请记住 C 不会检查参数的正确类型。）在这种情况下，我们给 sscanf 传递了一个字符和一个整数。我们应该传递一个字符指针和一个整数指针：

```
24 sscanf(line, "%c %d", &oper, &value);
```

## 答案 96：程序使用原始 I/O 来完成其工作（使用 read 和 write 系统调用）。该程序对每个字符执行一次原始读取和一次原始写入。操作系统调用代价高昂，该程序每复制一个字节就使用 2 次（一次读取和一次写入）。

为了加快程序速度，减少操作系统调用。可以通过两种方式实现：

- 通过将输入和输出 fstream 而不是文件描述符来使用缓冲 I/O 系统。
- 一次读取和写入多个字符。

## 答案 97：问题出在语句：

```
for (index = 0; string[index] != '\0'; ++index)
/* do nothing */
return (index);
```

/* do nothing */ 语句后面没有分号。

return 是 for 语句的一部分。正确缩进后，代码应该是这样的：

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */
    return (index);
```

从这段代码可以看出，第一次循环时，for 循环索引为零并且执行 return。这就是为什么所有字符串长度都为零。

程序员想要的是：

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */;
return (index);
```

## 答案 98：问题在于类不是通过 C++ new 运算符分配的，而是使用了旧式 C malloc 运算符。这在不调用构造函数的情况下为类创建空间。

更糟糕的是，还调用 memset 将类清零。

```
result = (struct info *)malloc(sizeof(struct info));
memset(result, '\0', sizeof(result));
```

程序员应该写的是：

```
result = new info;
```

## 注意

作者最初在试图调试的一个大型库中发现了这个问题。由于库的大小和混乱的复杂性，他花了一周时间才找到 malloc 的位置。

## 答案 99：语句：

```
out_file << ch;
```

不会将字符发送到输出。不管它的名字是什么，ch 变量的类型是整数。结果是整数被打印到输出。这就是为什么输出文件充满了整数。

这是 C++ 的输出参数自动类型检测妨碍你的唯一情况。旧式 C 打印语句会正确处理，例如：

```
printf("%c", ch);
```

但使用 C++ 时，在这种情况下必须进行强制转换才能获得正确结果：

```
out_file << static_cast<char>(ch);
```

## 答案 100：程序输出：

```
First: second Second: second
```

问题在于 readdir 返回指向静态数据的指针。这些数据由 readdir 拥有，并被后续调用覆盖。

情况是这样的：我们调用 scan_dir 并将 first_ptr 设置为指向字符串 first。这正是我们想要的，但包含名称的数组是静态的，当我们再次调用 readdir 时，它使用同一个缓冲区来存储名称 second。因此现在 first_ptr 指向 second，这就是我们遇到麻烦的原因。

![](img/fd57250d9710af5904d77c59c6a6ff84_436_0.png)

## 答案 101：在基类析构函数中，我们调用函数 clear。

此函数调用纯虚函数 delete_data。

在销毁过程中，派生类首先被删除。当派生类消失时，delete_data 的定义也随之消失。接下来，调用基类析构函数。在这种情况下，我们的 list 类间接调用 delete_data，它是纯虚函数。因为没有派生类，运行时系统导致程序中止。

## 避免 37：不要从抽象类的构造函数或析构函数中调用纯虚函数。

## 答案 102：我期望的结果是：

```
First 1
First 1
First 1
Second 1
Second 2
Second 3
```

但实际结果是：

```
First 0
First 0
First 0
Second 0
Second 1
Second 2
```

问题出在语句：

```
return (i++);
```

我知道这会给 i 加 1 然后返回。问题是 i++ 是递增前的 i 的值。所以该语句实际上做的是：

- 保存 i 的值。
- 递增 i。
- 返回保存的值。

所以这些行：

```
i = 1;
return (i++);
```

会返回 1，而不是人们可能期望的 2。

## 避免 38：将 ++ 和 -- 单独放在行上。

## 答案 103：问题在于在某些系统上，long 必须按四字节边界对齐。让我们来看看我们的结构：

```
struct end_block_struct
{
    unsigned long int next_512_pos;    // (0123)
    unsigned char next_8k_pos1;        // (4)
    unsigned char next_8k_pos2;        // (5)

    unsigned long int prev_251_pos;    // (6789)
}
```

6 不能被 4 整除，因此编译器添加两个填充字节使其跳到 8。所以我们实际上拥有的是：

```
struct end_block_struct
{
    unsigned long int next_512_pos;    // (0123)
    unsigned char next_8k_pos1;        // (4)
    unsigned char next_8k_pos2;        // (5)
    unsigned char pad1, pad2;          // (67)
    unsigned long int prev_251_pos;    // (89 10 11)
}
```

这不是预期的结果。

## 避免 39：在代码中放置类似这样的语句

```
assert(sizeof(end_block_struct) == 16);
```

在你的代码中，以捕获引起此问题的编译器。

另一种避免方法是将结构的每个成员设为字节，并自己组装 short 和 long int。然而，这工作量更大。

## 答案 104：邮政编码 44101 对于 MS-DOS 的 16 位整数来说太大了。16 位整数能容纳的最大数字是 32,767。结果是数字溢出到符号位，导致出错。

## 注意

Win32 系统使用 32 位整数，因此此问题不会出现在当前版本的 Microsoft Windows 上。

## 答案 105：ABORT 宏被展开为两条语句。因此 if 语句的结果是：

```
if (value < 0)
    std::cerr << "Illegal root" << std::endl;
    exit(8);
```

或者正确缩进后：

```
if (value < 0)
    std::cerr << "Illegal root" << std::endl;
    exit(8);
```

从这个输出很容易看出为什么我们总是退出。

## 避免 40：使用内联函数而不是多语句宏。

```
inline void ABORT(const char msg[]) {
    std::cerr << msg << std::endl;
    exit(8);
}
```

## 避免 41：如果必须使用多语句宏，请用花括号括起来：

```
#define ABORT(msg) \
{std::cerr << msg << std::endl;exit (8);}
```

## 答案 106：问题出在语句：

```
char prev_ch = '\0';
```

因为 prev_ch 是自动变量，该变量在每次循环开始时创建和初始化。这意味着对于第一个 if，变量 prev_ch 总是保持 '\0'，我们永远无法匹配双字母。

## 答案 107：这个程序犯了一个大错误，即使用浮点数表示金钱。浮点数可能不精确。在累加大量浮点数时，一些错误可能会混入。

解决方案是修改程序，将金钱存储为整数个分，而不是分数美元。

## 避免 42：不要对金钱或任何你希望精确表示的东西使用浮点数。

## 答案 108：printf 调用会打印你给它的任何字符串。如果向字符串加 1，你会得到去掉第一个字符的字符串。

所以：


printf("-xxx") 打印 -xxx
printf("-xxx" + 1) 打印 xxx

表达式 ((flags & 0x4) != 0) 根据该位是否被设置，返回 0 或 1。

如果该位被设置，程序员正在输出 -word ("-word" + 0)。如果该位被清除，输出为 word ("-word" + 1)。

## 注意

如果你打算在代码中这么聪明，请加上注释，告诉维护程序员你有多聪明。

## 答案 109：问题在于 operator = 函数。它定义如下：

```
trouble operator = (const trouble &i_trouble)
{
    std::cout << "= operator called\n";
    data = i_trouble.data;
    return (*this);
}
```

该函数的返回值是类 trouble。但这里有个问题。因为函数不返回引用，所以必须制作变量的副本。这意味着必须调用拷贝构造函数。这会调用 operator = 函数，它执行返回，再次调用拷贝构造函数，如此循环往复。

解决方案是让 operator = 函数返回对类的引用：

```
trouble& operator = (const trouble &i_trouble)
```

## 答案 110：log_file 的初始化可以调用 new。当然，我们的 new new 使用 log_file，因此 log_file 可能在被构造之前就被使用，从而搞乱整个局面。

## 回避 43：除非你真的知道自己在做什么，否则不要重新定义全局 new 和 delete。真的要知道自己在做什么。即便如此也不要这么做。

## 答案 111：问题在于全局变量的初始化顺序无法保证。在此例中，a_var 假设 std::cout 已被初始化。但事实可能并非如此。

让我们假设最坏的情况，并假设初始化顺序是 a_var, std::cout。在这种情况下，a_var 被创建。构造函数被调用并向 std::cout 输出一条消息。因为 std::cout 尚未被创建，事情变得非常混乱，程序崩溃。

## 答案 112：问题在于 MAX 被定义为文本 "=10"。这意味着：

```
for (counter=MAX; counter > 0; --counter)
```

展开为

```
for (counter ==10; counter > 0; --counter)
```

这并没有初始化 counter（它只是将 counter 与 10 进行比较并丢弃结果）。因为 counter 未被初始化，我们会得到随机数量的问候。

## 注意

GNU 预处理器在宏展开周围插入空格，因此 GNU 版本的展开为：

```
for (counter = =10 ; counter > 0; --counter)
```

不幸的是，出色的 GNU 技术剥夺了我们调试奇怪失败程序的机会。

## 答案 113：名称 DOUBLE 后面的空格使这个宏成为简单的文本替换宏。因此，

```
#define DOUBLE (value) ((value) + (value))
```

导致 DOUBLE 被替换为：

```
(value) ((value) + (value))
```

字面意思！

这意味着这一行

```
std::cout << "Twice " << counter << " is " << DOUBLE(counter) << '\n';
```

看起来像：

```
std::cout << "Twice " << counter << " is " << (value) ((value) + (value)) (counter) << '\n';
```

（添加了缩进。）

解决方案：将 DOUBLE 定义为

```
#define DOUBLE(value) ((value) + (value))
```

## 回避 44：尽可能使用内联函数而不是参数化宏。示例：

```
inline DOUBLE(const int value) {
return (value + value);
}
```

```
}
```

## 答案 114：问题在于优化器可以随意重写代码。某些优化器会将变量放入寄存器以加快代码运行速度。例如，该程序的一个优化版本如下：

```
1 /******************************************************************
2 * sum -- Sum the sine of the numbers from 0 to *
3 * 0x3FFFFFFF. Actually we don't care *
4 * about the answer, all we're trying to *
5 * do is create some sort of compute *
6 * bound job so that the status monitor *
7 * can be demonstrated. *
8 *******************************************************************/
9 /* --- After the optimizer --- */
10 /* goes through with it */
11 static void sum(void)
12 {
13 static double sum = 0; /* Sum so far */
14 register int reg_counter = counter;
15
16 for (reg_counter = 0;
17 reg_counter < 0x3FFFFFFF; ++reg_counter)
18 {
19 sum += sin(double(reg_counter));
20 }
21 printf("Total %f\n", sum);
22 counter = reg_counter;
23 exit (0);
24 }
```

从中可以看出，counter 仅在程序结束后才被更新。如果我们在另一个线程中随时尝试检查它，程序就会崩溃。

解决方案是将变量声明为 volatile：

```
volatile int counter;
```

然后编译器不会对优化方面能对它做什么做出任何假设，并会生成使 counter 保持最新的代码。

## 答案 115：我总是努力确保在覆盖变量 data 之前将其删除，以免发生内存泄漏。我在以下代码中甚至删除了变量 data：

```
34 // Copy constructor
35 v_string(const v_string &old)
36 {
37 if (data != NULL)
38 {
39 delete[] data;
40 data = NULL;
41 }
42 data = strdup(old.data);
43 }
```

这是拷贝构造函数。它首先要做的是检查 data 中是否有内容，如果有，则将其删除。但 data 中可能有什么内容呢？我们刚刚创建了类，还没有初始化它。因此我们正在删除一个随机指针，结果导致崩溃。正确编写的拷贝构造函数应该是：

```
34      // Copy constructor
35      v_string(const v_string &old) :
36          data(strdup(old.data))
37      {}
```

## 侧边栏列表

## 第 4 章：日常问题

- 人咬电脑

- 奥拉林计算机定律

## 第 7 章：没有类的类

## 奥拉林文档定律

## 第 10 章：一些可运行的程序

## 致维护程序员的颂歌

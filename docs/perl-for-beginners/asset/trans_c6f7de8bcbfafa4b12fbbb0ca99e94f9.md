
转向内置标量变量，事实上我们在第 10 章（关于模式匹配）中已经见过其中一些了。$1、$2、$3 等等代表模式匹配中模式部分圆括号所识别的元素：

```perl
$word = "beautiful";
$word =~ /[aeiou]([aeiou]+)[^aeiou]+([aeiou]+)[^aeiou]/;
# finds the 1st 2 vowel-sequences surrounded by non-vowels
print $1, "\n", $2, "\n";
eau
i
```

与此相关的还有内置变量 $&、$` 和 $'，在对目标字符串执行模式匹配操作后，它们分别代表：

- $& 与模式匹配的目标字符串部分
- $` 目标字符串的前面部分
- $' 目标字符串的后面部分

因此：

```perl
$word = "beautiful";
$word =~ /eau(..)/;
print $1, "\n";
print $&, "\n";
print $`, "\n";
print $', "\n";
ti
eauti
b
ful
```

斜杠之间的模式覆盖了 $word 的五个字符 eauti（记住，模式中的 . 代表任意单个字符）；因此 $& 代表那个五字符的子字符串。围绕 (..) 的括号意味着 $1 的值为 ti；$` 和 $' 分别代表 $word 中片段 eauti 之前和之后的部分。

其他内置标量变量与模式匹配无关。例如，$^T 给出一个整数，表示当前程序开始运行的时间（以 1970 年初以来的秒数表示）。这个巨大的值本身听起来可能没什么用，但例如，我们可以通过将 $^T 与 time() 返回的值进行比较，来发现系统执行某项任务需要多长时间，time() 是一个内置函数，在程序中到达函数调用时给出自 1970 年以来的秒数。Perl 数到一亿需要多长时间？在我的机器上，六秒钟，由以下程序 showtime.pl 测得：

(36)

```perl
1 for ($i = 0; $i < 100000000; ++$i)
2 {}
3 print $^T, "\n", time() - $^T, "\n";
```

perl -w showtime.pl

1277200878
6

![](img/0d3308acf1c83d04db71fdd2267f3c0f_117_0.png)

许多内置标量变量代表相当晦涩的系统编程概念，在入门级别我们可以忽略它们。使用最频繁的内置标量变量 $_，这里将出于另一个原因简要带过。我们在第 12 章中曾遇到过 $_，与 map() 函数有关（在那里它是不可或缺的）。但 $_ 最常见的用法是为那些需要稍长时间才能明确拼写出来的 Perl 结构提供习惯上简洁的替代方案。对于注重简洁的资深程序员来说，这可能很方便，但初学者最好还是让代码完全明确，因此他们可能应该避免使用 $_（实际上，即使是专业程序员——更不用说那些在离开后需要维护其代码的人——从长远来看，也可能最好在付出几次额外按键的代价下让一切都明确。Perl 有一种极客的一面，它本身就乐于追求简洁的晦涩，符号 $_ 可以说是这种现象的症状。）

说了这么多，读者无疑希望我就这种 $_ 的用法说点具体的，因此我将举一个例子。我们知道 foreach 用于依次访问数组的每个元素：

(37)

```perl
1 @colours = ("blue","green","red","yellow");
2 foreach $colour (@colours)
3 {
4 $capColour = uc($colour);
5 print "$capColour\n";
6 }
BLUE
GREEN
RED
YELLOW
```

或者，也可以在 foreach 后省略 $colour，在这种情况下 $_ 被理解：

```perl
foreach (@colours)
{
$capColour = uc($_);
print "$capColour\n";
}
```

输出与 (37) 相同。这里的符号 $_ 就像英语中的单词 it：第一个 foreach 循环版本的意思类似于“对数组中的每个颜色单词，将该颜色单词改为大写”，第二个版本将其缩写为类似于“对数组中的任何内容，将其改为大写”。在英语中，如果我们不使用模糊的单词 it 而把一切都拼写出来，说话很快就会变得乏味。但是，在英语中，我们在交谈时不断地彼此协商含义，因此歧义一产生就被消除。在与计算机通信时，真正的歧义和真正的误解太常见了，也难以避免。因此，我建议初学者暂时不要使用 $_。

![](img/0d3308acf1c83d04db71fdd2267f3c0f_119_0.png)

## 20 调试器

任何编写程序来执行现实且非平凡任务的人都非常熟悉这样一个事实：程序通常不会第一次就正常工作。在不经意间，我们在将意图转化为代码时会犯错。程序员工作生活中很大一部分时间都用于查找和修复错误。

在与错误的永恒战争中，我们可使用各种武器。也许最基本的是概括在口号“让你的解释器开心！”中——在 Perl 的情况下，这意味着始终使用 -w 警告选项运行它，并在生成警告时，调查它们并修改程序以消除它们，即使程序似乎运行正确。警告是代码中有问题的迹象；即使它目前没有导致你输入到程序中的数据出错，它很可能会导致其他数据出错，或者在代码的其他部分被修改后出错——间歇性错误是最难修复的。36

不过，-w 永远无法捕捉大量错误。37 如果在纸上研究代码也无法发现问题所在，有各种临时办法可以让机器告诉你。

我在第 6 章中提到过一种技术：在代码的关键点插入诊断打印语句，以检查某个变量在该点是否具有应有的值。或者，如果错误似乎与这样一个事实有关，即变量 $x 在某个点应该是正数，而你怀疑它可能不是，你可以尝试插入这样的诊断：

```perl
if (not ($x > 0))
{
    die "$x not positive at line XXX\n";
}
```

将这样的诊断插入代码是一种公认的调试技术，并且可以工作良好，特别是当错误不太多时。

不过，这种技术可能很麻烦，尤其是当错误数量众多时。每个诊断语句都是要编写的额外代码（并且，一旦完成工作，就必须小心删除，以免打扰周围的“真实”代码）。Perl 内置了调试器功能，它消除了在程序实际工作的代码中间插入特殊诊断行的需要，并为追踪错误提供了很大的灵活性。

调试器通过在命令行中使用 `-d` 选项运行 Perl 来调用（即 `perl -d`）。与通常（以人类无法跟踪的速度）运行程序直到代码耗尽或遇到 `exit` 语句等不同，响应 `-d` 时，系统将与用户启动对话：用户可以控制程序代码的逐行进度，并可以随时询问当前状态。

让读者了解调试器工作原理的最简单方法是展示一个详细示例。让我们以调试模式运行第 18 章的 countyCalcs 程序（33）。

图 3 是程序员可能与调试器进行对话的屏幕截图，由以下命令启动：

```perl
perl -d countyCalcs.pl
```

（图 3 第一行开头的 `%` 符号是用户的系统提示符）。

![](img/0d3308acf1c83d04db71fdd2267f3c0f_121_0.png)

```perl
$ perl -d countyCalcs.pl

Loading DB routines from perl5db.pl version 1.28
Editor support available.

Enter h or `h h' for help, or `man perldebug' for more help.

main::(countyCalcs.pl:1): open(INFILE, "<countyDataPlus.txt") or die
("can't open countyDataPlus.txt");
  DB<1> s
main::(countyCalcs.pl:2): $i = 0; #initialize index for rows of
@counties
  DB<1> p $i

DB<2> s
main::(countyCalcs.pl:3): while ($line = <INFILE>)
main::(countyCalcs.pl:4): {
  DB<2> p $i
0
  DB<3> b 11
  DB<4> c
main::(countyCalcs.pl:11): $name = despace($name);
  DB<4> p $name
Bedfordshire
  DB<5> c
main::(countyCalcs.pl:11): $name = despace($name);
  DB<5> c
main::(countyCalcs.pl:11): $name = despace($name);
  DB<5> c
main::(countyCalcs.pl:11): $name = despace($name);
  DB<5> p $name
Cambridgeshire and Isle of Ely
  DB<6> b 12
  DB<7> c
main::(countyCalcs.pl:12): $counties{$i}{name} = $name;
  DB<7> p $name
Cambridgeshire_and_Isle_of_Ely
  DB<8> q
$
```

## 图 3

该命令行后面的三行是调试器在每次调用时给出的标准公告，之后它显示 countyCalcs 程序的第一行。

显示第一条语句后，调试器给出其提示符 DB<1>——调试器提示符始终带下划线，用户的输入为粗体。38

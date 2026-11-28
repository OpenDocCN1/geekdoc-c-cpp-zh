

ahoover@video> vars3.pl
green frog orange tiger turtle
turtle
ahoover@video>

标量变量可以取数组变量中任何单个元素的值。qw 运算符提供了一种方便的快捷方式，用于用单词列表初始化数组。例如：

```
#!/usr/local/bin/perl
@a=qw / frog tiger turtle /;
print "@a[0] @a[1] @a[2]\n";
print "@a\n";
```

如果将此代码存储在名为 vars4.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> vars4.pl
frog tiger turtle
frog tiger turtle
ahoover@video>
```

有几种语法可以完成相同的事情，如本示例中的两条程序语句所示。其范例是，程序员在编写代码时应使用能节省最多时间的语法；例如，在本示例中，第二种语法优于第一种。但是，Perl 中有很多快捷方式。初学 Perl 的程序员不太可能编写出最简洁的代码；随着经验的积累，程序大小和编写时间通常会下降，直到达到一定的熟悉程度。

与大多数脚本语言一样，Perl 中的变量在使用前不需要声明。但是，Perl 确实提供了一种强制变量声明的方法。例如：

```
#!/usr/local/bin/perl
use strict;
my $x;
$x=3;
$y=7;
```

use strict 语句告诉 Perl 要求每个变量在使用前都必须声明。变量通过使用 my 语句来声明。如果将此代码存储在名为 vars5.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> vars5.pl
Global symbol "$y" requires explicit package name [...]
Execution of vars5.pl aborted due to compilation errors.
ahoover@video>
```

之所以报错，是因为变量 y 没有显式声明。这有助于避免变量名中的拼写错误等问题。

有一些默认变量。例如，数组变量 @ARGV 存储用户在执行程序时给出的命令行参数。特别值得注意的是 $_，这是未给出变量名时使用的默认变量名。在某些上下文中，程序员可以完全不使用变量名，Perl 会默认将操作结果放入此变量。这将在下一节中体现。

## 9.3.3 循环和条件语句

Perl 语言有熟悉的 for 和 while 循环编程语句。例如：

```
#!/usr/local/bin/perl
for ($i=0; $i<5; $i++)
{
    $t=$t+$i;
}
print "$t\n";
$j=0;
while ($j < 5)
{
    $t=$t+$j;
    $j++;
}
print "$t\n";
```

如果将此代码存储在名为 loops1.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> loops1.pl
10
20
ahoover@video>
```

这些循环语句的语法与同名的 C 语言编程语句语法相似。唯一的区别是，围绕循环代码块的大括号（{}）是必需的，即使该块只包含一行代码。next 语句可用于将循环执行跳转到下一次迭代，而 last 语句可用于退出循环。这些与 C 语言编程中 continue 和 break 语句的工作方式类似。

请注意，在前面的示例中，$t 的值在循环中用于求和之前未定义。这是 Perl 提供的一种快捷方式。如果未定义的变量用于数值运算，则其值被假定为零。如果未定义的变量用于字符串运算，则其值被假定为空字符串。这种快捷方式允许程序员跳过变量初始化，此外还跳过了已经跳过的变量声明步骤。

有时在循环编程中，需要一个循环来遍历列表的所有值。Perl 提供了 foreach 语句来完成此操作。例如：

```
#!/usr/local/bin/perl
foreach $i (1,2,3,4)
{
$t+=$i;
}
print "$t\n";
```

如果将此代码存储在名为 loops2.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> loops2.pl
10
ahoover@video>
```

foreach 语句的语法是将第一个参数（在本示例中为 $i）赋予第二个参数中的每个值（在此例中，先是 1，然后是 2，然后是 3，然后是 4），每次都要遍历循环体。第二个参数可以有多种形式。例如，如果需要一系列值，通常使用以下语法输入更简短：

```
foreach $i (1..4)
```

这与前面的示例完成相同的事情。列表不需要是连续值；事实上，它甚至不需要是数值。例如：

```
#!/usr/local/bin/perl
foreach $i (1,2,"frog","turtle")
{
print "tiger\n";
}
```

这段代码只是打印四次 "tiger"。最后，可以完全省略第一个参数，使用默认变量名。例如：

```
#!/usr/local/bin/perl
foreach (1..4)
{
    $t+=$_ ;
}
print "$t\n";
```

这段代码输出 "10"，与上面的示例相同。它没有定义变量名来在每次迭代中保存列表值，而是使用 $_ 这个默认变量名。这种快捷方式在 Perl 编程中经常使用。

$_ 默认变量也可以用于从流中读取数据的 while 循环。例如：

```
#!/usr/local/bin/perl
while (<STDIN>)
{
    print "$_";
}
```

为了演示，此示例使用了之前创建的数据文件 data1.txt。如果将此代码存储在名为 default1.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> default1.pl < data1.txt
History of the world
Answer: 42
ahoover@video>
```

使用此语法，while 语句从给定流（在本示例中为 STDIN）读取数据，直到没有更多数据可用。默认变量 $_ 在每次迭代中都会获得输入行的内容。这为经常执行的任务提供了简洁的语法。

Perl 语言有熟悉的 if 条件语句。例如：

```
#!/usr/local/bin/perl
foreach (1,2,"turtle","frog")
{
    if ($_ >= 2)
    {
        print "number\n";
    }
}
if ($_ eq "frog")
{
print "animal\n";
}
```

如果将此代码存储在名为 if1.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> if1.pl
number
animal
ahoover@video>
```

## 9.3.4 模式替换

Perl 语言中最受欢迎的功能之一是模式匹配和替换。在其最基本的形式中，这就像文字处理程序中的查找和替换功能。例如：

```
#!/usr/local/bin/perl
$a="Hello Mr. Frog, how are you?";
$a =~ s/Frog/Turtle/;
print "$a\n";
```

如果将此代码存储在名为 pattern1.pl 的文件中，则执行它会产生以下输出：

```
ahoover@video> pattern1.pl
Hello Mr. Turtle, how are you?
ahoover@video>
```

操作 s/Frog/Turtle/ 搜索字符串 Frog 并将其替换为字符串 Turtle。=~ 符号对称为绑定运算符，它要求 Perl 使用左侧的变量对右侧的操作进行处理。

查找和替换操作通常在 STDIN 流上接收的文本上执行。这允许 Perl 程序员使用涉及默认变量名的快捷方式。将使用以下数据来演示：

```
Hello Mr. Frog, how are you?
Fine! Thank you Mr. Frog.
How are you Mr. Turtle?
I've seen a lot of frogs today...
Is it a holifrog day?
```

假设此数据存储在名为 data2.txt 的文件中。以下代码从 STDIN 流获取输入，并执行与前面示例相同的替换：

```
#!/usr/local/bin/perl
while (<STDIN>)
{
s/Frog/Turtle/;
print;
}
```

while 语句、查找和替换语句以及 print 语句都没有指明变量名，因此 Perl 使用默认变量名 $_ 执行所有这些操作。这种简洁的记法可能看起来令人困惑，但 Perl 程序编写的目标之一是尽可能缩短程序代码。如果将此代码存储在名为 pattern2.pl 的文件中，则在 data2.txt 文件上执行它会产生以下输出：

```
ahoover@video> pattern2.pl < data2.txt
Hello Mr. Turtle, how are you?
Fine! Thank you Mr. Turtle.
How are you Mr. Turtle?
I've seen a lot of frogs today...
Is it a holifrog day?
ahoover@video>
```

Frog 的两个出现都被替换为 Turtle。

可以为搜索和替换模式编写更强大的表达式。例如：

```
#!/usr/local/bin/perl
while (<STDIN>)
{
s/(F|f)rog/Turtle/;
}
```


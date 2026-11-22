
Perl 定义了许多其他“类型字母”和几个其他中间符号，但那些是用于更专业的目的。

`printf` 语句中 print 字符串之后的项目不一定是程序中已有名称的东西。它们可能是（而且在实践中通常是）专门为 `printf` 语句计算的值。（简单的 `print` 函数也是如此。之前，为了保持简单，我们从未在 `print` 语句中执行计算，但这相当正常。）

例如，考虑我们上面扩展的县数据表（图 2），我们通过代码块 (31) 将其读入程序作为哈希数组，因此例如 `$counties[1]{acreage}` 给出值 463830。也许我们想知道各个县的（平均）人口密度，即每英亩的人数。我们可以这样提取这些数据：

```
(32)

1 for ($j = 0; $j < @counties; ++$j)
2 {
3 printf("Pop. density of %s is %.3f people per acre\n",
   $counties[$j]{name},
   $counties[$j]{pop}/$counties[$j]{acreage}));
4 }

   Pop. density of Bedfordshire is 1.403 people per acre
   Pop. density of Berkshire is 1.262 people per acre
   Pop. density of Buckinghamshire is 1.135 people per acre
   ...
```

`printf` 语句中的 print 字符串（32.3）包含两个格式指令，`%s` 和 `%.3f`——后者要求将浮点值打印到小数点后三位。为 `%s` 提供字符串值的表达式是一个简单的哈希元素，`$counties[$county]{name}`；但为 `%.3f` 提供值的下一个表达式是一个哈希元素除以另一个哈希元素。

（提醒一下：在 32.1 中，在标量上下文中使用数组名 `@counties`（即在 `<` 之后）是可以的，以指定 `@counties` 中的行数：该数组确实每个县一行。但我们不能做的是用 `foreach` 构造替换 32.1 中的 `for($j = 0 ... )` 构造，该构造依次查看 `@counties` 中的每个哈希，因为 `@counties` 行中出现的不是真正的哈希，而是“哈希引用”，我们还没有学习如何处理引用。）

关于 printf 的最后一点是，打印到屏幕只是其常见的默认用途。与 print 一样，我们也可以使用 printf 将内容添加到文件。因此，如果 OUTFILE 是我们以追加模式（>>）打开的某个文件的文件句柄，那么

```
printf(OUTFILE "% .10s\n", "Cumberbatch");
```

这将在该文件末尾添加一行

Cumberbatc

你可能会问：“在这种情况下，printf 如何知道 OUTFILE 是目标文件，而 print 字符串是其后的项目，而在其他情况下，紧跟在 printf 后面的元素是 print 字符串？这是否取决于 OUTFILE 不是字符串名？”不，不是这样；答案是文件句柄和 print 字符串之间没有逗号。如果 printf 后的第一个项目后面有逗号，那么它就是要打印的字符串，打印目标是 STDOUT，即“标准输出目标”——在实践中，就是屏幕。如果没有逗号，那么该项目就是目标文件。（在上面的 printf 语句中，如果我们在 OUTFILE 后面加一个逗号，我们会得到一条错误消息，因为 OUTFILE 实际上是一个文件句柄而不是字符串。重要的是，逗号的存在与否决定了 Perl 如何尝试解释括号内的第一个项目。）

![](img/0d3308acf1c83d04db71fdd2267f3c0f_111_0.png)

为了汇总所有内容，这里是一个完整的程序，它读取 countyDataPlus 信息，将其存储在哈希数组中，用它来计算人口密度，并将县名和人口密度保存到外部文件。我包含了一些注释，以便我们在程序最初编写后的一段时间回来时更容易理清思路。（为自己的代码添加注释对大多数程序员来说感觉像是一项苦差事——但试图回忆未注释的代码如何工作通常会证明是一项更大的苦差事！）

```
(33)

1 open (INFILE, "<../data/pops/countyDataPlus.txt") or
   die ("can't open countyDataPlus.txt");
2 $i = 0; #initialize index for rows of @counties
3 while ($line = <INFILE>)
4 {
5 chomp($line);
6 $line =~ s/^\s*(.*)\s*$/$1/;
7 #remove leading/trailing whitespace
8 @items = split(/\s*\|\s*/, $line);
9 #split on "|" possibly with whitespace adjacent
10 ($name, $population, $acreage, $rateable_value) = @items;
11 $name = despace($name);
12 $counties[$i]{name} = $name;
13 $counties[$i]{pop} = $population;
14 $counties[$i]{acreage} = $acreage;
15 $counties[$i]{rValue} = $rateable_value;
16 ++$i;
17 }
18 close (INFILE);
19 open (OUTFILE, ">../data/pops/densities.txt") or
   die ("can't open output file");
20 for ($j = 0; $j < @counties; ++$j)
21 {
22 printf(OUTFILE "%s\t%.3f\n",
   $counties[$j]{name},
   $counties[$j]{pop}/$counties[$j]{acreage});
23 }
24 close (OUTFILE);
25 sub despace
26 #replaces name-internal whitespace with single "_"
{
    my $p = shift(@_);
    $p = join("", split(/\s+/, $p));
    return($p);
}
```

如果将 (33) 保存为名为 `countyCalcs.pl` 的文件，那么命令

```
perl -w countyCalcs.pl
```

将创建一个名为 `densities.txt` 的文件，内容如下：

```
Bedfordshire 1.403
Berkshire 1.262
:
```

在现实生活中，如果我们只想发现人口密度，(33) 可能不是我们会编写的程序。如果我们只打算对单个计算使用部分信息，完全忽略一些数据（应税价值），那么为每个县设置包含各种信息的哈希数组是一个繁琐的过程。更快的方法是在从 countyDataPlus 文件读取各行时直接进行人口密度计算，而根本不必设置哈希数组。现实地说，(33) 更有可能是一个程序的早期阶段，该程序后来将扩展以以其他方式处理县数据，也许会使用来自其他输入文件的信息。

但是，(33) 以一种小方式说明了现实生活中程序所实现的一切。它读取数据，处理数据，创建数据结构来保存数据，使用数据进行计算，并将处理和计算的结果保存到永久存储中。编写代码来实现这些事情就是计算机编程所要做的。

## 19 内置变量

在第 16 章中，我们看到符号 @_ 是一个特殊的“内置变量”：每当我们的程序调用用户定义的函数时，比如说我们在该章中定义的函数 despace()，@_ 代表它被调用时的参数列表。我们的程序可能会说：

```
$stringA = "a string of letters";
print (despace ($stringA), "\n");
a_string_of_letters
```

- 在这种情况下，当机器解释以 sub despace 开头的代码时，符号 @_（在该代码中使用）代表一个单元素数组，其唯一元素是 $stringA。

Perl 有许多内置变量——少数其他也是数组，大多数是标量。让我们看看其中一些最有用的变量。

![](img/0d3308acf1c83d04db71fdd2267f3c0f_114_0.png)

除了 @_，最重要的内置数组变量是 @ARGV，它在 *命令行* 级别上执行类似 @_ 的工作——即指示系统提示符运行 Perl 程序的那一行。我们的第一个程序 (1) 是一个将 2 加 2 并打印其和的程序。对于第一个程序来说这没问题，但在现实生活中，拥有一个程序来相加并打印我们选择给它的 *任意* 一对数字的和显然会更令人满意。这里有一个程序可以做到这一点；让我们将其命名为 `printsum.pl`：

```
(34)
1  $a = $ARGV[0];
2  $b = $ARGV[1];
3  print $a + $b, "\n";
```

如果我们创建了一个包含 (34) 的文件 `printsum.pl`，我们可以通过将参数（即，对于此程序，要求和的数字）放在程序名称之后（不带逗号）来使用它：

```
perl -w printsum.pl 2.3 7.9
10.2
```

`printsum.pl` 的参数数组称为 @ARGV，因此在这种情况下 $ARGV[0] 是 2.3，$ARGV[1] 是 7.9。35

更好的是，我们可以通过接受 *任意数量* 的要求和值来概括该程序——让我们将修改后的程序命名为 `printsumm.pl`（“m”代表“many”）：

```
(35)
1  $t = 0;
2  foreach $item (@ARGV)
3  {
4  $t += $item;
5  }
6  print "$t\n";
```

定义 `printsumm.pl` 后，我们可以写：

```
perl -w printsumm.pl 5 19 520 4
548
```

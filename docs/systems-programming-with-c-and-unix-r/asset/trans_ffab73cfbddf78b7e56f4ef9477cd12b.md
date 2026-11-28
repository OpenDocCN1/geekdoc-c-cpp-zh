

变量所持有的数据类型也不重要。在 shell 程序中，只有一种变量类型，不区分文本和数值数据，也不区分不同类型的数值数据。所有变量都作为字符串存储。可以对变量执行数值运算，但变量会作为字符串传递给相应的运算符，然后在执行数值运算前进行转换。如果数值结果存储在变量中，它会在存储前自动转换回字符串。这是 shell 编程提供的另一种快捷方式。其目的是减轻程序员在显式数据类型方面的负担。

按照惯例，变量通常使用全大写字母命名。这样可以更容易地看到它们，并与其他代码区分开来。如果变量名称由两个或多个单词组成，则按照惯例，通常使用下划线字符来分隔单词。例如：

```
#!/bin/sh
AUTHOR_NAME="Douglas Adams"
```

有些变量会自动声明。例如：

```
#!/bin/sh
echo Run with $# arguments
echo First three command line arguments:
echo $0
echo $1
echo $2
echo PID is $$
```

如果此代码存储在名为 vars.sh 的文件中，则执行它会产生如下输出：

```
ahoover@video> vars.sh turtle frog tree
Run with 3 arguments
First three command line arguments:
vars.sh
turtle
frog
PID is 23061
ahoover@video>
```

命令行参数的存储方式与 C 程序中类似。如果多个脚本副本并发执行，进程 ID 可能很有用。每个进程可以使用其 PID 来唯一命名临时存储文件或其他构造，否则这些构造会发生冲突。

大多数脚本不会使用大量变量。shell 编程中所有这些快捷方式和惯例背后的理念是编写程序时节省时间。大多数脚本语言都删除了或限制了变量声明、类型转换和数据转换的需求。有些脚本语言甚至完全消除了命名变量的需求。这将在 Perl 脚本语言的一些示例中体现。

### 9.2.3 循环

Bourne shell 编程中有两种简单的循环：`for` 和 `while`。for 语句通过值列表迭代变量，每个值执行一次迭代。例如：

```
#!/bin/sh
for i in 1 2 5 tree frog
do
    echo "file${i}.txt"
done
```

如果此代码存储在名为 loop1.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> loop1.sh
file1.txt
file2.txt
file5.txt
filetree.txt
filefrog.txt
ahoover@video>
```

for 语句提供了一种方便的快捷方法，用于创建仅部分不同的字符串列表，如本示例所示。这通常用于创建、移动或重命名大量文件。

while 语句会执行循环，直到测试条件满足为止。例如：

```
#!/bin/sh
NAME=Unknown
while [ "$NAME" != "Fred" ]
do
    echo Who are you?
    read NAME
    echo Let me see ...
done
echo Found you!
```

如果此代码存储在名为 loop2.sh 的文件中，则执行它会产生如下输出：

```
ahoover@video> loop2.sh
Who are you?
Joe
Let me see ...
Who are you?
Fred
Let me see ...
Found you!
ahoover@video>
```

while 语句在 shell 脚本中的用法与许多语言中相同，即用于处理未知长度的数据。

### 9.2.4 条件语句

if 语句是 shell 脚本中程序流程控制的主要方法。例如：

```
#!/bin/sh
NAME="Fred"
if [ "$NAME" = "Fred" ]; then
    echo Matches
fi
```

如果此代码存储在名为 if1.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if1.sh
Matches
ahoover@video>
```

if 语句测试一个条件；如果条件为真，则执行分隔符 then 和 fi 内部的代码。

if 语句可以包含 else 子句，与大多数编程语言类似。例如：

```
#!/bin/sh
NAME="Joe"
if [ $NAME = "Fred" ]; then
echo Matches
else
echo No match
fi
```

如果此代码存储在名为 if2.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if2.sh
No match
ahoover@video>
```

可以使用 elif 语句将多个 if 语句链接在一起，与其他编程语言类似。

if 语句和前一节中的 while 语句最常使用 test 程序来评估条件。test 程序可以通过其全名“test”调用，也可以通过使用方括号的方便缩写别名调用。例如：

```
#!/bin/sh
NAME="Joe"
if test $NAME = "Fred" ; then      # one test syntax
echo Hello Fred
fi
if [ $NAME = "Joe" ]; then         # another test syntax
echo Hello Joe
fi
```

如果此代码存储在名为 if3.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if3.sh
Hello Joe
ahoover@video>
```

这两种语法都等效，4 但通常更倾向于使用方括号语法，因为它更短且稍微更易读。请注意，使用方括号语法时，方括号内的所有参数前后都必须有空格。与其他编程语言相比，这些空格看起来可能是多余的，但在 shell 脚本中，它们是正确分隔所有参数所必需的。

4. 有兴趣的读者可以在 shell 提示符下输入 `which [` 来查看两种语法之间的关系。

test 程序提供了一种评估简单字符串等价性的快捷方法，如前面的示例所示。字符串还可以测试不等性和其他条件。例如：

```
#!/bin/sh
NAME="Fred"
GHOST=""

if [ "$NAME" != "Joe" ]; then
    echo Where\'s Joe?
fi

if [ -z "$GHOST" ]; then
    echo Boo!
fi

if [ -n "$GHOST" ]; then
    echo I'm not a ghost.
fi
```

如果此代码存储在名为 if4.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if4.sh
Where's Joe?
Boo!
ahoover@video>
```

-z 选项测试字符串是否为空，而 -n 选项测试字符串是否不为空。请注意，在本示例中，所有变量都放在双引号内。这是一种良好的做法，因为如果变量是空字符串，则它不会作为参数出现在 test 程序中，结果可能与预期不同。

可以使用 test 程序进行数值比较。例如：

```
#!/bin/sh
i=7
j=9

if [ "$i" -lt "$j" ]; then
    echo Lesser
fi

if [ "$i" -gt "$j" ]; then
    echo Greater
fi
```

如果此代码存储在名为 if5.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if5.sh
Lesser
ahoover@video>
```

标志 -lt 测试第一个参数是否小于第二个；标志 -gt 测试第一个参数是否大于第二个。标志 -le 和 -ge 也测试等性，但在评估中包含参数相等的情况。

可以使用 test 程序评估文件属性。例如：

```
#!/bin/sh
FILE=if6.sh
if [ -f "$FILE" ]; then
    echo FILE exists
fi
if [ -x "$FILE" ]; then
    echo FILE is executable
fi
```

如果此代码存储在名为 if6.sh 的文件中，则执行它会产生以下输出：

```
ahoover@video> if6.sh
FILE exists
FILE is executable
ahoover@video>
```

标志 -f 测试给定名称的文件是否存在。标志 -r、-w 和 -x 测试文件的读、写和执行权限是否设置。标志 -d 测试给定文件名是否为目录。其他标志测试文件的其他属性。

if 语句和 test 程序共同提供了一种方便的控制流程快捷方法。例如，这些方法适合以某种非平凡的方式编写搜索一组文本文件的程序。与用 C 编写相同程序相比，在 shell 脚本中使用这些方法可能会节省编程时间。

### 9.2.5 Shell 外部程序

Bourne shell 解释器只有少数几个内置命令和语言构造。为了编写 shell 脚本，程序员通常会利用


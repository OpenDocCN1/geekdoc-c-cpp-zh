

第一个 gcc 命令编译 aredistinct.c 并创建名为 aredistinct.o 的目标文件。添加 -c 告诉 gcc 创建目标文件。目标文件与源文件同名，只是扩展名从 .c 改为 .o。同样，第二个命令编译 main.c 并创建 main.o。第三个命令将两个目标文件作为输入并创建可执行文件。此命令链接这两个文件，因为输入文件是目标文件，并使用 -o 指定可执行输出文件的名称。请注意，最后一个命令没有 -c。

这种方法可以节省时间。如果只更改了 aredistinct.c，则只需更新 aredistinct.o。如果更改了 main.c，则只需更新 main.o。这称为分离编译。如果任一目标文件发生更改，则需要重新运行链接命令（即上述第三个命令）以生成更新的可执行文件。即使分离编译的优点很有说服力，输入三个命令也比输入一个命令更加笨拙和乏味。每当 main.c 更改时，输入这些命令显然效率低下。这些命令太长，无法反复输入。此外，有必要跟踪哪些文件已更改并需要重新编译。幸运的是，已开发出工具来处理这些问题。Linux 中的 make 程序是为此目的而开发的一种流行工具。

## 5.2 构建和测试多文件程序
### 5.2.1 make 和 Makefile

Linux 中的 make 程序可以构建和测试多文件程序。make 程序使用一个名为 Makefile 的特殊输入文件。Makefile 可以指示 make 哪些 .c 文件需要重新编译。Makefile 是 make 的默认文件名。你可以在 make 后添加 -f name 来告诉 make 使用另一个文件：

```
$ make -f name
```

在这种情况下，make 程序将 name 用作输入，而不是 Makefile。

让我们阅读一个 Makefile 示例。本章将展示几个示例。第一个名为 Makefile1。

```
# CH05:Makefile1
# This is a comment
# to run it:
# make -f Makefile1
# make test -f Makefile1
# make clean -f Makefile1
GCC = gcc
CFLAGS = -g -Wall -Wshadow
SRCS = aredistinct.c main.c
OBJS = $(SRCS:%.c=%.o) # OBJS = aredistinct.o main.o

program: $(OBJS)
    $(GCC) $(CFLAGS) $(OBJS) -o program # link, no -c

.c.o:
    $(GCC) $(CFLAGS) -c $*.c # compile .c to .o, notice -c

test: program
    for case in 0 1 2 3 4; do \
    echo input$$case; \
    ./program inputs/input$$case > output$$case; \
    diff output$$case expected/expected$$case; \
    done

clean:
    /bin/rm -f *.o program *~ *bak output*
```

这个文件有点长，有些符号让它看起来神秘。不用担心。我们将逐步解释这个文件。文件顶部是注释。在 Makefile 中，# 之后的任何内容都是注释，类似于 C 文件中的 //。

注释之后，文件定义了一些符号：GCC、CFLAGS、SRCS 和 OBJS。本书将 gcc 用作编译器和链接器。如果使用另一个编译器，只需进行一处更改：将 gcc 替换为首选编译器。下一行定义 gcc 后面的标志。符号 SRCS 列出源 .c 文件。对于 OBJS，我们可以简单地将其定义为

```
OBJS = aredistinct.o main.o
```

定义 OBJS 的另一种方法是使用本 Makefile 中的行将 .c 替换为 .o：

```
OBJS = $(SRCS:%.c=%.o)
```

将 .c 替换为 .o 有一个优点：如果向 SRCS 列表添加更多 .c 文件，OBJS 会自动更新。定义这些符号后，下一部分是

```
program: $(OBJS)
    $(GCC) $(CFLAGS) $(OBJS) -o program
```

这两行包含三个部分：

```
target: dependence
action
```

在 Makefile 的这部分中，program 是目标。我们想要构建一个名为 program 的可执行文件。此目标依赖于 $(OBJS) 指定的文件列表，即 aredistinct.o 和 main.o。如果这两个文件可用，make 将执行操作

```
$(GCC) $(CFLAGS) $(OBJS) -o program
```

在将符号替换为其定义后，此行等效于

```
gcc -g -Wall -Wshadow aredistinct.o main.o -o program
```

请注意，$(GCC) 后面是制表符（TAB 键），而不是空格。

由于符号的原因，接下来的两行可能看起来神秘。

```
.c.o:
    $(GCC) $(CFLAGS) -c $*.c
```

第一行 `.c.o:` 表示“将 .c 源文件转换为 .o 目标文件”。第二行指定如何转换文件，即使用 $(GCC) $(CFLAGS) -c。结尾的 $*.c 指的是 .c 源文件。

此前，我们看到程序依赖于 $(OBJS)。$(OBJS) 表示两个目标文件，即 aredistinct.o 和 main.o。因此，要构建程序，需要两个目标文件。要获得这两个目标文件，我们使用带 -c 的 $(GCC) 命令；在 gcc 后添加 -c 会生成目标文件。使用这两行是一个优点：如果 $(SRCS) 发生更改（例如，添加更多源文件），则 $(OBJS) 会自动更新，且这两行无需更改。到目前为止的 Makefile 可以构建可执行程序 program。要运行 make 并构建程序，请输入

```
$ make program -f Makefile1
```

由于 program 是第一个目标，无需输入 program。相反，只需输入

```
$ make -f Makefile1
```

这是终端上的输出：

```
gcc -g -Wall -Wshadow -c aredistinct.c # compile .c to .o, notice -c
gcc -g -Wall -Wshadow -c main.c # compile .c to .o, notice -c
gcc -g -Wall -Wshadow aredistinct.o main.o -o program # link, no -c
```

假设 main.c 已修改。输入 make 命令将产生以下输出：

```
gcc -g -Wall -Wshadow -c main.c # compile .c to .o, notice -c
gcc -g -Wall -Wshadow aredistinct.o main.o -o program # link, no -c
```

如你所见，无需编译 aredistinct.c，因为 aredistinct.o 已存在。make 如何知道哪些源文件已被修改？决策基于目标文件和相关 .c 文件的修改时间。如果目标文件比相应的源文件更新，则无需重新编译源文件。如果目标文件比相应的源文件旧，则 make 会重新编译源文件。

在解释 test 部分之前，让我们先看底部并考虑 clean 部分。

```
clean: /bin/rm -f *.o program *~ *bak output*
```

此部分删除计算机生成的文件，包括目标文件、可执行文件和备份文件（通常以 ~ 或 .bak 结尾）。test 部分会生成一些输出文件。clean 部分也会删除这些文件。要删除这些计算机生成的文件，请输入

```
$ make clean -f Makefile1
```

这是终端上的输出：

```
/bin/rm -f *.o program *~ *bak output*
```

### 5.2.2 使用 make 进行测试

现在，让我们检查 test 部分。首先，让我们检查依赖关系：

```
test: program
```

这意味着 test 需要 program。这确保在运行 test 部分之前构建（或在某个 .c 文件更改时重新构建）可执行文件。

test 的操作实际上是一个 shell 程序。这个 shell 程序需要 $$ 来使用 case 的值；这是 shell 程序的语法。如果忽略 $$，则程序更易读。

```
for case in 0 1 2 3 4; do \
    echo $$case; \
    ./program inputs/input$$case > output$$case; \
    diff output$$case expected/expected$$case; \
done
```

该 shell 程序使用五个测试用例 inputs/input0 到 inputs/input4 测试 ./program。这些文件位于名为 inputs 的目录中。结果保存在名为 output0 到 output4 的文件中。这些输出文件与存储在 expected/expected0 到 expected/expected4 的预期输出进行比较。diff 比较两个文件。如果两个文件内容相同，diff 不会产生输出。如果两个文件内容不同，diff 会显示差异。

要测试程序，请输入

```
$ make test -f Makefile
```

这是终端上的输出：

```
1 gcc -g -Wall -Wshadow -c aredistinct.c # compile .c to .o, notice -c
2 gcc -g -Wall -Wshadow -c main.c # compile .c to .o, notice -c
3 gcc -g -Wall -Wshadow aredistinct.o main.o -o program # link, no -c
4 for case in 0 1 2 3 4; do \
5     echo input$$case; \
6     ./program inputs/input$$case > output$$case; \
7     diff output$$case expected/expected$$case; \
8 done
9 input0
10 input1
11 input2
12 input3
13 input4
```

如你所见，make 已完成许多操作。第 1-2 行编译 .c 文件并创建目标 .o 文件。第三行将两个目标文件链接为名为 program 的可执行文件。第 4-8 行运行 shell 程序，使用五个测试用例测试程序。第 9-13 行打印测试用例的名称。diff 命令未打印任何内容；因此，程序的输出（存储在 output0 到 output4 中）与预期输出相同。


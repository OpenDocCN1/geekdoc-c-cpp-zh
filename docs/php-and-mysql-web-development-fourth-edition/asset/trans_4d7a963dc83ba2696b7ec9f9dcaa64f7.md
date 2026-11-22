

## 使用 C 编写 MySQL 程序

MySQL 提供了一个用 C 编程语言编写的客户端库，你可以使用它来编写访问 MySQL 数据库的客户端程序。该库定义了一个应用程序编程接口，包括以下功能：

- 与服务器建立和终止会话的连接管理例程
- 构建 SQL 语句、将其发送到服务器并处理结果的例程
- 用于在 API 调用失败时确定错误确切原因的状态检查和错误报告函数
- 帮助你处理选项文件或命令行中给定选项的例程

本章展示了如何使用 C 客户端库编写自己的程序，所采用的约定与 MySQL 发行版中包含的客户端程序所用约定基本一致。我假设你对 C 语言编程有一定了解，但我尽量没有假设你是专家。

本章第一部分开发了一系列简短的程序。该系列以一个简单的程序告终，该程序作为客户端骨架的框架，其功能仅限于连接到服务器并从服务器断开连接。这样做的原因是，虽然 MySQL 客户端程序是为不同目的编写的，但它们都有一个共同点：必须建立与服务器的连接。

生成的骨架程序是通用的，因此可作为任何数量其他客户端程序的基础。开发它之后，我们将暂停以考虑如何执行各种 SQL 语句。最初，我们将讨论如何处理特定的硬编码语句，然后开发可用于处理任意语句的代码。之后，我们将向骨架添加一些语句处理代码，开发另一个类似于 mysql 客户端的程序，该程序可用于交互式地发出语句。

本章随后演示了客户端库使你能够执行的几项其他活动：

- 使用安全套接层 (SSL) 协议通过安全连接与服务器通信的客户端程序编写
- 使用 libmysql（嵌入式服务器库）编写应用程序
- 一次向服务器发送多个语句并处理返回的结果集
- 使用服务器端预处理语句

本章仅讨论示例程序所需的客户端库中的函数和数据类型。有关所有函数和类型的完整列表，请参阅附录 G，“C API 参考”（在线）。你可以将该附录用作参考，以了解你正在尝试使用的客户端库任何部分的进一步背景信息。

示例程序可在线获取，因此你可以直接尝试，而无需自己输入。它们是 sampdb 发行版的一部分，位于发行版的 capi 目录下。有关下载说明，请参阅附录 A，“获取和安装软件”。

> **在哪里可以找到示例程序**
> 
> MySQL 邮件列表上的一个常见问题是“我在哪里可以找到一些用 C 编写的客户端示例？”答案当然是“就在这本书里。”但许多人似乎没有考虑到的是，MySQL 源代码发行版包含几个碰巧用 C 编写的客户端程序（例如 `mysql`、`mysqladmin` 和 `mysqldump`）。由于发行版易于获取，它为你提供了大量示例客户端代码。因此，如果你还没有这样做，不妨随时获取一个源代码发行版，查看其 `client` 和 `tests` 目录中的程序。

### 7.1 编译和链接客户端程序

本节介绍了编译和链接使用 MySQL 客户端库的程序所涉及的步骤。构建客户端的命令因系统而异，你可能需要稍微修改此处显示的命令。但是，描述是通用的，你应该能够将其应用于你编写的大多数客户端程序。

显然，在 C 中编写 MySQL 客户端程序时，你需要一个 C 编译器。此处显示的示例使用 gcc，这可能是 Unix 上最常用的编译器。你还需要 MySQL 头文件和客户端库。

头文件和客户端库构成了 MySQL 客户端编程支持的基础。如果 MySQL 是从源代码或二进制发行版安装到你的系统上的，客户端编程支持应该已作为该过程的一部分安装。如果使用了 RPM 包，除非你安装了开发者 RPM，否则不会提供此支持。如果你需要获取 MySQL 头文件和库，请参阅附录 A。

要编译和链接客户端程序，你可能需要指定 MySQL 头文件和客户端库的位置，因为它们通常不安装在编译器和链接器默认搜索的位置。对于以下示例，假设头文件和客户端库位置为 /usr/local/include/mysql 和 /usr/local/lib/mysql。根据你自己的系统适当修改路径名。

要告诉编译器在将源文件编译为目标文件时如何查找 MySQL 头文件，请向其传递一个 -I 选项，指定相应的目录。例如，要将 myclient.c 编译为 myclient.o，你可以使用类似这样的命令：

```
% gcc -c -I/usr/local/include/mysql myclient.c
```

要告诉链接器在哪里查找客户端库及其名称，在将目标文件链接为可执行二进制文件时，请传递 -L/usr/local/lib/mysql 和 -lmysqlclient 参数，如下所示：

```
% gcc -o myclient myclient.o -L/usr/local/lib/mysql -lmysqlclient
```

如果你的客户端由多个文件组成，请在链接命令中列出所有目标文件。链接步骤可能会导致有关找不到函数的错误消息。在这种情况下，你需要提供额外的 -l 选项来命名包含这些函数的库。如果你看到关于 compress() 或 uncompress() 的消息，请尝试添加 -lz 以告诉链接器搜索 zlib 压缩库：

```
% gcc -o myclient myclient.o -L/usr/local/lib/mysql -lmysqlclient -lz
```

如果消息提及 floor() 函数，请添加 -lm 以链接数学库。你可能还需要添加其他库。例如，在 Solaris 上，你可能需要 -lsocket 和 -lnsl。

作为自己弄清楚编译和链接 MySQL 程序所需正确标志的替代方案，你可以使用 mysql_config 实用程序来为你完成此操作。例如，该实用程序可能会指示需要以下选项：

```
% mysql_config --include
-I/usr/local/include/mysql
% mysql_config --libs
-L/usr/local/mysql/lib/mysql -lmysqlclient -lz -lcrypt -lnsl -lm
```

要在编译或链接命令中直接使用 mysql_config，请在反引号中调用它：

```
% gcc -c `mysql_config --include` myclient.c
% gcc -o myclient myclient.o `mysql_config --libs`
```

shell 将执行 mysql_config 并将其输出替换到周围命令中，这会自动为 gcc 提供适当的标志。

如果你不使用 make 来构建程序，我建议你学习如何使用，这样就不必手动输入大量构建命令。假设你有一个名为 myclient 的客户端程序，它由两个源文件 main.c 和 lib.c 以及一个头文件 myclient.h 组成。你可以编写一个简单的 Makefile 来构建此程序，如下所示。

请注意，缩进行使用制表符缩进；如果你使用空格，Makefile 将无法工作。

```
CC = gcc
INCLUDES = -I/usr/local/include/mysql
LIBS = -L/usr/local/lib/mysql -lmysqlclient

all: myclient

main.o: main.c myclient.h
	$(CC) -c $(INCLUDES) main.c
lib.o: lib.c myclient.h
	$(CC) -c $(INCLUDES) lib.c

myclient: main.o lib.o
	$(CC) -o myclient main.o lib.o $(LIBS)

clean:
	rm -f myclient main.o lib.o
```

使用 Makefile，每当你修改任何源文件时，只需运行 make 即可重新构建程序，make 将显示并执行必要的命令：

```
# make
gcc -c -I/usr/local/mysql/include/mysql myclient.c
gcc -o myclient myclient.o -L/usr/local/mysql/lib/mysql -lmysqlclient
```

这比输入长长的 gcc 命令更容易，也更不容易出错。Makefile 还使修改构建过程变得容易。例如，如果你的系统需要链接其他库（如数学库和压缩库），请编辑 Makefile 中的 LIBS 行以添加 -lm 和 -lz：

```
LIBS = -L/usr/local/lib/mysql -lmysqlclient -lm -lz
```

如果你需要其他库，也将它们添加到 LIBS 行中。此后，当你运行 make 时，它将自动使用更新后的 LIBS 值。

除了编辑 Makefile 之外，更改 make 变量的另一种方法是在命令行上指定它们。例如，如果你的 C 编译器名为 cc 而不是 gcc，你可以这样说：

```
# make CC=cc
```

如果可用 mysql_config，你可以使用它来避免在 Makefile 中写入头文件和库目录的硬编码路径名。请改为编写 INCLUDES 和 LIBS 行，如下所示：

```
INCLUDES = $(shell mysql_config --include)
LIBS = $(shell mysql_config --libs)
```

当 make 运行时，它会执行每个 mysql_config 命令，并使用其输出来设置相应的变量值。此处显示的 $(shell) 构造由 GNU make 支持；如果你的 make 版本不是基于 GNU make 的，你可能需要使用略有不同的语法。


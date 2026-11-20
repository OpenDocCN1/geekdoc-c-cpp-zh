

## 清单 2-4（续）

```
try
{
    out.close();
}
catch (IOException e)
{
    System.out.println("I/O Exception closing file.*");
    System.exit(0);
}
}

private static class Movie
{
    public String title;
    public int year;
    public double price;

    public Movie(String title, int year, double price)
    {
        this.title = title;
        this.year = year;
        this.price = price;
    }
}
```

由于本章解释了程序中的所有编码元素，以下段落仅对程序的主要部分提供一张路线图：

- main 方法调用 getMovies 来获取 Movie 对象数组。接着，它调用 openOutputStream 来获取用于向文件写入数据的输出流。然后，增强型 for 循环调用 writeMovie 将电影写入文件。最后，该方法调用 closeFile 关闭文件。
- getMovies 方法创建一个要写入文件的电影数组。
- openOutputStream 方法创建一个 DataOutputStream 对象，以便程序可以向文件写入数据。
- writeMovie 方法接受两个参数：要写入的电影和用于写入数据的输出流。
- closeFile 方法关闭文件。
- 再次强调，Movie 类作为内部类被包含在内。

## 第 3 章：请给我一个数据库，100 美元

### 本章内容

- 理解一些基本的数据库概念
- 快速了解 SQL
- 创建表
- 选择数据
- 连接数据
- 更新和删除数据

SQL 是 Structured Query Language（结构化查询语言）的缩写。SQL 是关系型数据库的通用语（这不是一种面食，而是一种语言）。它是用于创建和访问关系型数据库的标准语言，也是 Java 中数据库处理的基础。

Java 提供了 Java Database Connectivity（JDBC），它让你可以编写 SQL 语句，将其发送到数据库服务器，并处理结果。不过，要使用 JDBC，你需要了解一些 SQL 数据库的基本概念，并至少掌握足够的 SQL 来编写一些合理的 SQL 语句。

本章不会让你成为数据库专家或 SQL 专家——SQL 是一门复杂的语言，是许多整本书的主题，包括 Allen G. Taylor（Wiley 出版社）编著的《SQL 傻瓜书（第 8 版）》。本章仅涵盖足够让你开始使用 JDBC 的 SQL 内容。

另外，本章不涵盖 JDBC。我决定将该主题留到第 VIII 册 第 4 章，因此如果你已经了解 SQL，可以跳过本章。

### 定义关系型数据库

关系型数据库一词是计算机领域中使用和滥用最多的流行语之一。关系型数据库可以是

- 数据存储在表中的数据库：可以根据共同信息在表之间建立关系。例如，客户表和发票表可能都包含客户编号列。该列可以作为表之间关系的基础。
- 通过 SQL 访问的数据库：IBM 发明 SQL 以提供一种访问存储在关系型数据库中数据的实用方法。
- 约 1980 年以后开发的任何数据库系统，少数前沿的面向对象数据库除外。营销人员很快就意识到，销售数据库程序的方法是将其宣传为关系型。因此，几乎所有曾经制作过的数据库程序都声称自己是关系型的，无论它是否真正是。

从 Java 程序员的角度来看，第二个定义是唯一重要的。如果你可以使用 SQL 访问数据库，那么该数据库就是关系型的。

### 理解（以及发音）SQL

SQL 是一种查询语言，这意味着它旨在提取、组织和更新关系型数据库中的信息。早在 1970 年代，当它被发明时（SQL 已经足够老，可以当 Java 的祖父了），SQL 本应是一种类似英语的查询语言，未经培训的用户可以使用它来访问和更新关系型数据库数据，而无需编程。当然，这并没有实现。SQL 与英语毫无相似之处。但对于未经培训的用户来说，它又太复杂、太晦涩，难以理解。不过，它已成为程序员中最受欢迎的选择。

自从你第一次看到 SQL 这个缩写以来，你可能一直在想如何发音它。（如果不是，请见谅。）关于这个问题存在两种观点：

- 拼写字母：Ess-Queue-El。
- 像单词 sequel 一样发音。

任一种都可以，但请注意：有些人坚持必须以某种方式发音。这些人还倾向于认为，任何以他们看来“错误”的方式发音的人都是文盲呆子。

### 介绍 SQL 语句

与 Java 不同，SQL 不是面向对象的。请记住，SQL 是在尼克松政府时期发明的。然而，与 Java 类似，SQL 使用语句来完成工作。表 3-1 列出了你最常用的 SQL 语句。

| SQL 语句 | 说明 |
|---|---|
| **数据操纵** | |
| select | 从一个或多个表中检索数据。这是你最常用的语句。 |
| insert | 向表中插入一行或多行。 |
| delete | 从表中删除一行或多行。 |
| update | 更新表中现有的行。 |
| **数据定义** | |
| create | 创建表和其他数据库对象。 |
| alter | 更改表或其他数据库对象的定义。 |
| drop | 删除表或其他数据库对象。 |
| use | 在脚本中，指示后续语句适用于哪个数据库。 |

![](img/a7a3ea72276c112c1453bb006c12f3e8_792_0.png)

与 Java 语句不同，SQL 语句不区分大小写，这意味着你可以写 select、Select 或 SELECT。如果你愿意，甚至可以写 sElEcT 来开个玩笑。

### 创建 SQL 数据库

在将数据存储到关系型数据库之前，必须先创建数据库。通常你不会从 Java 程序中执行此操作。相反，你需要编写一个包含创建表所需 Create 语句的脚本文件，然后通过数据库服务器的管理程序运行该脚本。（某些数据库服务器也允许你交互式地定义数据库，但脚本方法更受青睐，因为在测试应用程序时，你通常需要删除并重新创建数据库。）

![](img/a7a3ea72276c112c1453bb006c12f3e8_792_1.png)

本节（以及本章其余部分）中显示的脚本适用于 MySQL 5.5 版本。MySQL 是一个免费的 SQL 数据库服务器，你可以从 dev.mysql.com/downloads/mysql/ 下载。完整的 MySQL 下载包含服务器和一个名为 MySQL Command Line Client 的实用程序，它允许你从提示符输入 SQL 命令并立即查看结果。（要安装 MySQL，请访问本段开头提到的网站，单击适用于你 Windows 版本的安装程序链接，然后按照屏幕上的说明操作。）

![](img/a7a3ea72276c112c1453bb006c12f3e8_793_0.png)

脚本语句以分号结尾，这大约是 SQL 脚本与 Java 脚本仅有的共同点。但是，请注意，在 Java 程序中使用 SQL 语句时不需要分号。只有在脚本中或通过 MySQL Command Line Client 程序交互式使用 SQL 语句时才需要分号。

本书没有足够的篇幅提供关于编写创建 SQL 数据库脚本的完整教程。相反，我将介绍清单 3-1 —— 一个创建名为 movies 的数据库的示例脚本，我将在本章和下一章中使用它 —— 并带你了解它最重要的几行。

## 清单 3-1：数据库创建脚本

```
drop database movies;
create database movies;
use movies;
create table movie (
 id int not null auto_increment,
 title varchar(50),
 year int,
 price decimal(8,2),
 primary key(id)
 );

insert into movie (title, year, price)
 values ("It's a Wonderful Life", 1946, 14.95 );
insert into movie (title, year, price)
 values ("Young Frankenstein", 1974, 16.95 );
insert into movie (title, year, price)
 values ("Star Wars", 1977, 17.95 );
insert into movie (title, year, price)
 values ("The Princess Bride", 1987, 16.95 );
insert into movie (title, year, price)
 values ("Glory", 1989, 14.95 );
insert into movie (title, year, price)
 values ("The Game", 1997,14.95 );
insert into movie (title, year, price)
 values ("Shakespeare in Love", 1998,19.95 );
insert into movie (title, year, price)
 values ("The Matrix", 1999, 18.95 );
insert into movie (title, year, price)
 values ("The King's Speech",2010,17.85 );
insert into movie (title, year, price)
 values("Star Trek Into Darkness",2013,19.95 );
```

以下段落描述了此脚本中的重要行：


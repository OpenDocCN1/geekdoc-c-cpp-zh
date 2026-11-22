

由此可见，有必要通过为名添加条件来更具体地限定：

```sql
mysql> SELECT last_name, first_name FROM president
-> WHERE last_name='Roosevelt' AND first_name='Theodore';
```

| 姓 | 名 |
| --- | --- |
| Roosevelt | Theodore |

现在你知道了能正确仅标识所需行的WHERE子句，并且可以正确构建DELETE语句：

```sql
mysql> DELETE FROM president
-> WHERE last_name='Roosevelt' AND first_name='Theodore';
```

如果删除一行似乎工作量很大，请记住这一点：谨慎总比后悔好！但也请记住：在某些情况下，你可以通过使用复制粘贴或输入行编辑技巧来最小化输入量。有关更多信息，请参见第1.5节，“与mysql交互的技巧”。

要修改现有行，请使用UPDATE，其形式如下：

```sql
UPDATE tbl_name
SET which columns to change
WHERE which rows to update;
```

WHERE子句与DELETE的情况相同。它是可选的，因此如果你不指定WHERE子句，表中的每一行都会被更新。例如，以下语句将每个学生的姓名更改为“George”：

```sql
mysql> UPDATE student SET name='George';
```

显然，你必须对这类语句小心谨慎，因此通常会添加WHERE子句，以更具体地指明要更新哪些行。假设你最近向历史联盟添加了一名新成员，但只填写了他条目中的几列：

```sql
mysql> INSERT INTO member (last_name,first_name)
-> VALUES('York','Jerome');
```

然后你意识到忘记设置他的会员过期日期。你可以使用包含适当WHERE子句的UPDATE语句来修复此问题，以标识要更改的行：

```sql
mysql> UPDATE member
-> SET expiration='2009-7-20'
-> WHERE last_name='York' AND first_name='Jerome';
```

你可以用单条语句更新多列。以下UPDATE修改了Jerome的电子邮件和邮寄地址：

```sql
mysql> UPDATE member
-> SET email='jerome@aol.com', street='123 Elm St',
-> city='Anytown', state='NY', zip='01003'
-> WHERE last_name='York' AND first_name='Jerome';
```

你还可以通过将列的值设置为NULL来“取消设置”该列（假设该列允许NULL值）。如果将来Jerome决定支付高额会员续费以成为终身会员，你可以通过将他的过期日期设置为NULL来将其行标记为“永不过期”：

```sql
mysql> UPDATE member
-> SET expiration=NULL
-> WHERE last_name='York' AND first_name='Jerome';
```

与DELETE一样，使用UPDATE时，最好先用SELECT语句测试WHERE子句，以确保选择了正确的行进行更新。否则，如果选择条件过窄或过宽，你会更新太少或太多行。

如果你尝试了本节中的语句，那么sampdb表中的行已被删除和修改。在继续下一节之前，你应该撤销这些更改。方法是使用前面在第1.4.8节，“将sampdb数据库重置为已知状态”中给出的说明重新加载表。

## 1.5 与mysql交互的技巧

本节讨论如何更高效地与mysql客户端程序交互并减少输入量。它还描述了如何更轻松地连接到服务器，以及如何在不逐个手动输入语句的情况下输入语句。

### 1.5.1 简化连接过程

当你调用mysql时，很可能需要指定主机名、用户名或密码等连接参数。仅为了运行一个程序就需要输入这么多内容，而且很快就会感到厌烦。有几种方法可以最大限度地减少建立与MySQL服务器连接所需的输入量：

- 在选项文件中存储连接参数。
- 利用shell的命令历史记录功能重复命令。
- 使用shell别名或脚本定义mysql命令行快捷方式。

#### 1.5.1.1 使用选项文件

MySQL允许你在选项文件中存储连接参数。然后，每次运行mysql时都不必再次输入参数；它们的使用方式就好像你在命令行中输入了它们一样。这种技术的一大优势是，这些参数也可以被其他MySQL客户端（如mysqlimport或mysqlshow）使用。换句话说，选项文件不仅让mysql更易于使用，也让许多其他程序更易于使用。本节简要介绍如何为客户端程序设置选项文件。更多详细信息请参见第E2.2节，“选项文件”。

在Unix下，你可以通过创建名为~/.my.cnf的文件（即主目录下名为.my.cnf的文件）来设置选项文件。在Windows下，在MySQL安装目录或C盘根目录中创建名为my.ini的选项文件（即c:\my.ini）。选项文件是纯文本文件；你可以使用任何文本编辑器创建它。文件内容应类似于以下内容：

```
[client]
host=server_host
user=your_name
password=your_pass
```

[client]行标志着客户端选项组的开始。MySQL程序读取其后的行以获取选项值，直到文件末尾或直到开始不同的选项组。将server_host、your_name和your_pass替换为连接到服务器时指定的主机名、用户名和密码。例如，如果服务器运行在主机cobra.snake.net上，而你的MySQL用户名和密码分别为sampadm和secret，请将以下行放入.my.cnf文件：

```
[client]
host=cobra.snake.net
user=sampadm
password=secret
```

[client]行是必需的，用于定义选项组的开始，但定义参数值的行是可选的；你可以只指定需要的那些。例如，如果你使用Unix且MySQL用户名与Unix登录名相同，则无需包含user行。默认主机是localhost，因此如果你连接到本地主机上运行的服务器，则无需host行。

在Unix下，创建选项文件后，还应采取额外预防措施，将其访问模式设置为限制性值，以确保其他人无法读取或修改它。以下任一命令都可使文件仅对你可访问：

```
% chmod 600 .my.cnf
% chmod u=rw,go-rwx .my.cnf
```

#### 1.5.1.2 使用shell的命令历史记录

tcsh和bash等shell会在历史记录列表中记住你的命令，并允许你从该列表中重复命令。如果你使用这样的shell，历史记录列表可以帮助你避免输入整个命令。例如，如果你最近调用过mysql，可以像这样再次执行它：

```
% !my
```

'!'字符告诉shell搜索命令历史记录，找到最近以“my”开头的命令，并像你自己再次输入一样重新发出该命令。某些shell还允许你使用上箭头和下箭头键（或Control-P和Control-N）在历史记录列表中上下移动。你可以这样选择想要的命令，然后按Enter键执行它。tcsh和bash都具有此功能，其他shell可能也具有。查看shell的文档以了解有关使用历史记录列表的更多信息。

#### 1.5.1.3 使用shell别名和脚本

如果shell提供别名功能，你可以设置一个短命令名称，将其映射到长命令。例如，在csh或tcsh中，你可以使用alias命令设置名为sampdb的别名，如下所示：

```
alias sampdb 'mysql -h cobra.snake.net -p -u sampadm sampdb'
```

bash的语法略有不同：

```
alias sampdb="mysql -h cobra.snake.net -p -u sampadm sampdb"
```

定义别名后，以下两条命令等效：

```
% sampdb
% mysql -h cobra.snake.net -p -u sampadm sampdb
```

显然，第一条比第二条更容易输入。要使别名在每次登录时生效，请将alias命令放入shell的启动文件之一中（例如，tcsh的.tcshrc，或bash的.bashrc或.bash_profile）。

在Windows下，类似的技术是创建指向mysql程序的快捷方式，然后编辑快捷方式的属性以包含适当的连接参数。

另一种减少输入量来调用命令的方法是创建一个脚本，使用适当选项为你执行mysql。在Unix下，与刚才显示的sampdb别名等效的shell脚本如下所示：

```
#!/bin/sh
exec mysql -h cobra.snake.net -p -u sampadm sampdb
```

如果将脚本命名为sampdb并使其可执行（使用chmod +x sampdb），则可以在命令提示符下输入sampdb来运行mysql并连接到sampdb数据库。

在Windows下，可以使用批处理文件来做同样的事情。将文件命名为sampdb.bat，并在其中放入以下行：

```
mysql -h cobra.snake.net -p -u sampadm sampdb
```

此批处理文件可以通过在控制台窗口的提示符下输入sampdb，或双击其Windows图标来运行。

如果你需要访问多个数据库或连接到多个主机，可以定义多个别名、快捷方式或脚本，每个都使用不同选项调用mysql。

### 1.5.2 以较少输入发布语句

mysql是与数据库交互的非常有用的程序，但其界面最适合短单行查询。虽然mysql本身不介意查询是否跨越多行，但长查询输入起来并不有趣。而且很烦人

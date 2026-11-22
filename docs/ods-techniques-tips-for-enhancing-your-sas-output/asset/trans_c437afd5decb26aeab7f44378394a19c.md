

ODS HTML CLOSE;
ODS PDF CLOSE;

图 2.11 和 2.12 分别显示了 ODS HTML 和 ODS PDF 的输出。

图 2.11: 演示内联格式的 ODS HTML 输出

![](img/04d1444625f83101f990f6a952c7f087_37_0.png)

图 2.12: 演示内联格式的 ODS PDF 输出

![](img/04d1444625f83101f990f6a952c7f087_37_1.png)

您不仅可以在标题中使用内联函数。所有标题和数据元素都经过相同的处理，因此您可以通过在数据值中使用内联函数语法，在数据单元格中添加类似的格式。

## 插入特殊字符

将特殊字符插入报表中使用的是前一条提示中描述的内联函数语法。有几个用于更常见特殊字符的内置函数名称。此外，还有一个 unicode 函数用于插入任意 Unicode 字符。最常用的特殊字符是希腊字符。它们只需按字符名称拼写即可使用（例如，ALPHA、BETA、GAMMA、DELTA 等）。对于大写字符，在名称后添加“_U”作为后缀（即 ALPHA_U、BETA_U、GAMMA_U、DELTA_U 等）。例如，要打印 Alpha 字符，您可以在标题或数据字符串中输入以下内容。

```
^unicode alpha}
```

这假设您的 ODS 转义字符设置为 '^'。

对于任意 Unicode 字符，您可以在 unicode 函数中指定 Unicode 十进制值。十进制值可以在互联网上的许多地方获得，例如 http://www.unicode-table.com/。假设我们想要打印一个对勾。该字符的 Unicode 值为 2714（有更多 Unicode 对勾，但这个可用于我们的示例）。然后我们按以下方式使用 unicode 函数来打印对勾。

```
^unicode 2714}
```

您可能感兴趣的其他常见代码包括大于或等于 (2265)、小于或等于 (2264) 和不等于 (2260)。让我们将对勾字符放入一些 SAS 代码中，以便运行并查看结果。

```
/* Set the ODS escape character */
ODS ESCAPECHAR '^';
```

```
/* Create a title with a check mark character in it */
TITLE '^{unicode 2714} Class Information';
```

```
/* Generate some output */
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class(obs=3);
RUN;
```

```
ODS PDF CLOSE;
```

图 2.13 显示输出。

图 2.13: 标题中包含对勾字符的 ODS PDF

## 班级信息

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

## 使用 Internet 服务生成输出

将输出生成到文件是使用 ODS 最常见的方式，但有时您可能希望通过电子邮件自动发送报表或将其发布到 FTP 服务器。本节演示这些技术。

### 通过电子邮件发送输出

这与其说是 ODS 技巧，不如说是 FILENAME 技巧。您可以创建一个向电子邮件而非普通文件写入的 fileref。然后在 ODS 目标的 FILE= 选项上使用此 fileref。不过，您首先应该配置电子邮件服务器。可以使用 EMAILSYS 和 EMAILHOST 系统选项完成此操作。

```
OPTIONS EMAILSYS=SMTP EMAILHOST='mail.company.com';
```

然后使用 FILENAME 语句创建基于电子邮件的 fileref。

```
FILENAME eoutput EMAIL TO='my.address@myemail.com'
SUBJECT='Here is a copy of my report'
FROM='me@myemail.com'
CONTENT_TYPE='text/html';
```

这将创建名为“eoutput”的 fileref。现在您可以在 ODS HTML 语句上使用它来发送报表。

```
ODS HTML FILE=eoutput;
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS HTML CLOSE;
```

要将报表作为附件而非 HTML 格式消息发送，请使用以下代码。当您想要发送邮件客户端无法原生读取（如 HTML 或纯文本）的报表时，这很有用。您会希望对 PDF 或 RTF 等输出格式使用此技术来邮寄输出。这是一个两步过程。第一步是创建输出；第二步是使用 DATA 步骤发送它。

```
/* Create output file */
ODS PDF FILE='attachment.pdf';
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS PDF CLOSE;
```

```
/* Email it as an attachment */
FILENAME attach EMAIL TO='my.address@myemail.com'
     SUBJECT='See attachment for my report'
     FROM='me@myemail.com'
     ATTACH='attachment.pdf'
     CONTENT_TYPE='application/pdf';
```

```
DATA _NULL_;
FILE attach;
PUT 'Here is the report I promised you.';
RUN;
```

图 2.14 显示邮件客户端中 HTML 报表的屏幕截图。

图 2.14: Apple Mail 显示 ODS HTML 格式的电子邮件消息

![](img/04d1444625f83101f990f6a952c7f087_41_0.png)

### 将输出发送到 FTP 服务器

除了能够将输出发送到电子邮件（如前一条提示所示）之外，您还可以将输出发送到 FTP 服务器。此技术与电子邮件技术类似，只是在 FILENAME 语句中使用 FTP 访问方法而非电子邮件。为此，您的 FILENAME 语句将如下所示。

```
FILENAME ftpout FTP '/path/to/remote/file.html'
    HOST='ftp.server.com'
    USER='username' PASS='password'
    RECFM=S; * PROMPT DEBUG;
```

与之前一样，我们在 ODS 目标语句的 FILE= 选项中使用此 fileref。

```
ODS HTML FILE=ftpout;
```

```
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
```

```
ODS HTML CLOSE;
```

如果需要，可以使用 PROMPT 选项提示输入登录信息。如果遇到问题，可以使用 DEBUG 选项显示有关 FTP 连接的信息。输出 2.3 显示启用 DEBUG 选项时的日志输出。

### 输出 2.3: 使用 FTP libname 引擎进行 ODS 输出时 SAS 日志中的调试输出

```
NOTE: Writing HTML Body file: FTPOUT
NOTE: 220 (vsFTPd 2.0.1)
NOTE: <<< 220 (vsFTPd 2.0.1)
NOTE: >>> USER username
NOTE: <<< 331 Please specify the password.
NOTE: >>> PASS XXXXXXXXX
NOTE: <<< 230 Login successful.
NOTE: >>> PORT 10,40,11,189,221,70
NOTE: <<< 200 PORT command successful. Consider using PASV.
NOTE: >>> TYPE I
NOTE: <<< 200 Switching to Binary mode.
NOTE: >>> PWD
NOTE: <<< 257 "/users/username"
NOTE: >>> STOR file.html
NOTE: <<< 150 Ok to send data.
NOTE: User username has connected to FTP server on Host ftp.server.com .
...
NOTE: <<< 226 File receive OK.
NOTE: >>> QUIT
```

除了标准 FTP 之外，还可以以类似的方式使用 SFTP 访问方法写入 SFTP 服务器。

## ODS 路径宏变量

ODS 路径保存可用于表格、样式、图形和标记集模板的所有模板存储位置。默认 ODS 路径为 SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ)，其中 SASUSER.TEMPLAT 用于存储您的个人模板，SASHELP.TMPLMST 保存随 SAS 附带的模板。一些用户会更改 ODS 路径，以便将模板存储在其他可能与站点其他用户共享的位置。其他用户可能会更改路径以临时从某个位置加载模板，然后将其改回。

这种临时更改 ODS 路径的最后一种技术可能会引起一些麻烦，因为要将其改回之前的状态，您需要知道最初的路径是什么。您可以使用以下语句打印 ODS 路径信息。

```
ODS PATH SHOW;
```

但是，这对自动化流程没有帮助，因为它只是输出到日志。幸运的是，有一个只读宏变量包含 ODS 路径信息。宏变量名为 SYSODSPATH。它不仅包含路径信息，而且使用与 ODS PATH 语句相同的语法。以下是 '%PUT &SYSODSPATH;' 的输出。

```
SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ)
```

以下是使用 SYSODSPATH 宏变量替换 ODS PATH 的示例。

```
/* Display default path */
ODS PATH SHOW;
```

```
/* Store a copy of the current ODS path */
%LET MYPATH=&SYSODSPATH;
```

```
/* Change the path to something else */
ODS PATH SASHELP.TMPLMST(READ);
ODS PATH SHOW;
```

```
/* ... Do operations that require new path ... */
```

```
/* Change the ODS path back to the initial value */
ODS PATH &MYPATH;
ODS PATH SHOW;
```

以下是日志输出，显示 ODS 路径已更改并已更改回来。显然，您会在更改路径和将其设置回来之间运行任何需要备用 ODS 路径的代码。这并不是每个人都需要做的事情，但在需要时这是一个实用的技巧。

以下是原始 ODS 路径：


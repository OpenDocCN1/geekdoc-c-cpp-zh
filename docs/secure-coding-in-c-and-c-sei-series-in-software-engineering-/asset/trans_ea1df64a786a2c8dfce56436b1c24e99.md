

![](img/306ff08bf9633cc820247ee762b7c9da_262_0.png)

### 图 8.8. 使用 umask 限制文件权限

进程创建时，会从其父进程继承 umask 值。通常，当用户登录时，shell 会设置默认 umask 为

- 022（禁用组和其他用户的写入位），或
- 002（禁用其他用户的写入位）

用户可以更改 umask。当然，用户设置的 umask 值绝不应被信任为合适。

C 标准的 fopen() 函数不允许指定新文件的权限，并且，如前所述，C 标准和 POSIX 标准都未定义文件的默认权限。大多数实现默认为 0666。

修改此行为的唯一方法是要么在调用 fopen() 之前设置 umask，要么在文件创建后调用 fchmod()。在文件创建后使用 fchmod() 更改文件权限不是个好主意，因为它会引入竞争条件。例如，攻击者可以在文件创建后但权限修改前访问该文件。正确的解决方案是在创建文件之前修改 umask：

单击此处查看代码图像

```
1 mode_t old_mask = umask(~S_IRUSR);
2 FILE *fout = fopen("fred", "w");
3 /* ... */
4 fclose(fout);
```

C 标准和 POSIX 标准都未指定这两个函数之间的交互。因此，此行为是实现定义的，您需要在自己的实现上验证此行为。

C 标准附录 K，“边界检查接口”，也定义了 fopen_s() 函数。标准要求，在创建用于写入的文件时，fopen_s() 使用一种文件权限，以防止其他用户访问该文件，只要操作系统支持。可以使用 umask 创建具有系统默认文件访问权限的文件。这些权限与文件由 fopen() 创建时应具有的权限相同。

例如，如果文件 fred 不存在，以下语句：

```
if (err = fopen_s(&fd, "fred", "w") != 0)
```

创建文件 fred，该文件仅当前用户可访问。

POSIX open() 函数提供一个可选的第三个参数，用于指定创建文件时使用的权限。

例如，如果文件 fred 尚不存在，以下语句：

```
fd = open("fred", O_RDWR|O_CREAT|O_EXCL, S_IRUSR);
```

以用户读取权限创建文件 fred 用于写入。open() 函数返回指定文件的文件描述符，该描述符是该进程当前未打开的最低文件描述符。

其他函数，例如 POSIX mkstemp() 函数，也可以创建新文件。在 POSIX 2008 之前，mkstemp() 需要调用 umask() 来限制创建权限。从 POSIX 2008 开始，mkstemp() 函数创建文件，就好像通过以下对 open() 的调用一样：

```
1 open(
2     filename,
3     O_RDWR|O_CREAT|O_EXCL,
4     S_IRUSR|S_IWUSR
)
```

POSIX 2008 版本的 `mkstemp()` 函数还受 `umask()` 函数的进一步限制。

有关更多信息，请参阅 _CERT C 安全编码标准_ [Seacord 2008]，“FIO03-C. 不要对 `fopen()` 和文件创建做出假设。”

## 8.4. 文件标识

许多与文件相关的安全漏洞源于程序访问非预期的文件对象，因为文件名与底层文件对象的绑定仅是松散的。文件名不提供关于文件对象本身性质的信息。此外，文件名与文件对象的绑定在每次用于操作时都会重新排列。文件描述符和文件指针由操作系统绑定到底层文件对象。_CERT C 安全编码标准_ [Seacord 2008]，“FIO01-C. 使用使用文件名进行标识的函数时要小心，”进一步描述了此问题。

第 8.1 节，“文件 I/O 基础，”描述了绝对路径名和相对路径名的用法，并还指出多个路径名可能解析为同一文件。执行_路径名解析_以将路径名解析为文件层次结构中的特定文件。路径名中的每个文件名都位于其前身指定的目录中。对于绝对路径名（以斜杠开头的路径名，路径名中第一个文件名的前身是进程的根目录。对于相对路径名，路径名中第一个文件名的前身是进程的当前工作目录。例如，在路径名片段 `a/b` 中，文件 `b` 位于目录 `a` 中。如果在指定目录中找不到特定命名的文件，则路径名解析失败。

### 目录遍历

在目录中，特殊文件名 "." 指目录本身，".." 指目录的父目录。作为特例，在根目录中，"." 可能指根目录本身。在 Windows 系统上，也可以提供驱动器号（例如，`c:`），以及其他特殊文件名，例如 "..."——它相当于 "../.."。

当程序在没有足够验证的情况下对路径名（通常由用户提供）进行操作时，就会产生目录遍历漏洞。例如，程序可能要求所有操作的文件都只位于 `/home` 中，但验证路径名是否解析为 `/home` 内的文件比看起来更棘手。

在没有适当验证的情况下接受 `../` 形式的输入可能允许攻击者遍历文件系统以访问任意文件。例如，以下路径：

```
/home/../etc/shadow
```

解析为

```
/etc/shadow
```

VU#210409 [Lanza 2003] 描述了一个涉及 FTP 客户端目录遍历漏洞的现实世界漏洞示例。攻击者可以诱骗受影响 FTP 客户端的用户在客户端文件系统上创建或覆盖文件。要利用这些漏洞，攻击者必须说服 FTP 客户端用户访问包含精心制作文件名的文件的特定 FTP 服务器。当受影响的 FTP 客户端尝试下载其中一个文件时，精心制作的文件名会导致客户端将下载的文件写入文件名指定的位置，而不是受害用户指定的位置。示例 8.8 中的 FTP 会话演示了该漏洞。

### 示例 8.8. FTP 会话中的目录遍历漏洞

单击此处查看代码图像

```
CLIENT> CONNECT server
220 FTP4ALL FTP server ready. Time is Tue Oct 01, 2002 20:59.
Name (server:username): test
331 Password required for test.
Password:
230-Welcome, test - Last logged in Tue Oct 01, 2002 20:15 !
CLIENT> pwd
257 "/" is current directory.
CLIENT> ls -l
200 PORT command successful.
150 Opening ASCII mode data connection for /bin/ls.
total 1
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME5.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 ..././FAKEME2.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME1.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 ..././FAKEME4.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME3.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 /tmp/ftptest/FAKEME6.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 C:\temp\FAKEME7.txt
-rw-r----- 0 nobody nogroup 54 Oct 01 20:10 FAKEFILE.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:10 misc.txt
226 Directory listing completed.
CLIENT> GET *.txt
Opening ASCII data connection for FAKEFILE.txt...
Saving as "FAKEFILE.txt"
Opening ASCII data connection for ..././FAKEME2.txt...
Saving as "..././FAKEME2.txt"
Opening ASCII data connection for /tmp/ftptest/FAKEME6.txt...
Saving as "/tmp/ftptest/FAKEME6.txt"
```

易受攻击的客户端会将文件保存在用户当前工作目录之外。表 8.2 列出了一些易受攻击的产品，并指定了它们易受攻击的目录遍历攻击。毫不奇怪的是，所有易受攻击的客户端（均为 UNIX 客户端）都不易受利用 Windows 特定机制的目录遍历攻击的影响。

### 表 8.2. 易受攻击的产品

| 产品 | ../ | ..\\ | C: | /path | ... |
|---|---|---|---|---|---|
| wget 1.8.1 | ⚠️ | 😊 | 😊 | ⚠️ | 😊 |
| wget 1.7.1 | ⚠️ | 😊 | 😊 | 😊<sup>b</sup> | 😊 |
| OpenBSD 3.0 FTP | ⚠️ | 😊<sup>c</sup> | 😊<sup>c</sup> | ⚠️ | 😊 |
| Solaris 2.6, 2.7 FTP | ⚠️ | 😊 | 😊 | ⚠️ | 😊 |

a 仅在使用 -nH 选项（“禁用带主机前缀的目录”）时。
b 在当前目录中创建子目录。
c 将文件安装在当前目录中。

许多特权应用程序动态构建包含用户提供数据的路径名。

例如，假设以下程序片段作为特权进程的一部分执行，用于操作特定目录中的文件：

单击此处查看代码图像

```
1 const char *safepath = "/usr/lib/safefile/";
2 size_t spl = strlen(safepath);
3 if (!strncmp(fn, safepath, spl)) {
4 process_libfile(fn);
5 }
6 else abort();
```

如果此程序从不可信源（例如用户）获取文件名参数 fn，攻击者可以通过提供诸如以下文件名来绕过这些检查：

```
/usr/lib/safefiles/../../../etc/shadow
```

清理机制可以删除可能用于目录遍历攻击的特殊文件名，例如 "." 和 ".."。但是，攻击者可以尝试欺骗清理机制将数据清理为危险形式。例如，假设攻击者在文件名中注入 ".."（例如，sensi..tivefile），而清理机制删除该字符，导致有效名称 sensitivefile。如果现在假设输入数据是安全的，则文件可能会被泄露。因此，如果执行不正确，清理可能无效或危险。假设 replace() 函数将作为第一个参数传递的路径名中第二个参数的每个出现替换为第三个参数，以下是消除目录遍历漏洞的不良数据清理技术示例：

尝试通过以下调用剥除 "../"：


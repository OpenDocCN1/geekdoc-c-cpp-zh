

| 属性 | 值 |
|---|---|
| 服务器 API | Apache 2.0 处理程序 |
| 虚拟目录支持 | 已启用 |
| 配置文件 (php.ini) 路径 | C:\WINDOWS |
| 已加载的配置文件 | C:\Program Files\xampp\php\php.ini |
| PHP API | 20070716 |
| PHP 扩展 | 20070729 |
| Zend 扩展 | 320070729 |
| 调试构建 | 否 |
| 线程安全 | 已启用 |
| Zend 内存管理器 | 已启用 |
| Unicode 支持 | 基于版权 (C) 2005, 国际商业机器公司及其他。保留所有权利。. ICU 版本 3.4。 |
| IPv6 支持 | 已启用 |
| 已注册的 PHP 流 | php, file, glob, data, http, ftp, compress.zlib |
| 已注册的流套接字传输 | tcp, udp |
| 已注册的流过滤器 | convert.iconv.*, string.rot13, string.toupper, string.tolower, string.strip_tags, convert.*, consumed, zlib.* |

请注意，我仅展示了 phpInfo() 命令生成的代码的一小部分。另外，请注意，在您自己的机器上运行程序时，代码细节可能会有所不同。关键点是，输出 Hello, World! 的 PHP 代码（print "Hello, World!"）已被实际文本 Hello, World! 所取代。更重要的是，大量 HTML 代码取代了非常简单的 phpInfo() 命令。

少量的 PHP 代码可以非常高效地生成庞大且复杂的 HTML 文档。这是 PHP 的一个重要优势。此外，当文档到达 Web 浏览器时，它就是普通的 HTML 代码，任何浏览器都可以轻松读取。这两个特性是服务器端编程（尤其是 PHP 编程）的重要优势。

随着您阅读本书的深入，您将了解更多用于生成有趣 HTML 的命令，但基本概念始终相同。您的 PHP 程序只是一个包含特殊 PHP 标记的 HTML 页面。PHP 代码由服务器上的特殊程序检查。结果在网页发送给用户之前被嵌入到网页中。

通常，我会不遗余力地确保本书中的所有代码都符合 XHTML 1.0 严格标准。这个第一个程序不符合，因为 phpinfo() 指令假设周围没有其他 HTML 或 XHTML。在这种情况下，这不会造成任何问题，但正如您将看到的，除非您有充分的理由，否则通常最好以 XHTML 严格标准为目标。

## 配置您的 PHP 版本

PHP 默认状态已经相当合理（至少如果您使用 XAMPP 安装的话），但有一些配置选项您应该了解，因为您的生产服务器（真正能被宇宙看到的那台）的设置可能与您的开发服务器（您个人机器上的那台）不同。有时，将家里的机器配置得与生产机器一样，这样您就不会太意外。

您可以通过编辑名为 php.ini 的文本文件来修改 PHP 配置。在标准 XAMPP 安装中，它位于 xampp/php 目录。您可以使用标准文本编辑器对其进行编辑。

随意修改您不完全理解的配置文件可能会引起很多问题。在开始修改此文件之前，请先备份，并且一次只更改一项。重新启动 PHP 并检查您的 PHPInfo() 页面，以查看更改是否已生效。使用 XAMPP 控制面板关闭 Apache 然后再打开它，Apache 将使用新配置重新启动。

特别是，请考虑以下元素。

### 显示错误

当您在代码中出错时，错误消息（至少在某些安装中）不会显示在浏览器中。恶意用户可以利用错误消息来发现您系统中的安全漏洞。错误消息会改为发送到日志文件，您可以使用文本编辑器查看。虽然在生产环境中（错误会很少）这是一个合理的解决方案，但对于开发来说太复杂了。在开发服务器上，我更喜欢打开 display_errors。在测试程序时，如果有错误，您会立即看到错误，而不是不得不在错误日志中摸索。检查 PHPInfo() 以查看此特定设置当前是开启还是关闭。如果它是关闭的，以下是打开它的方法。

- 1. 在 php.ini 中找到显示为 display_errors 的行。
- 2. 将该行的文本从 display_errors = off 更改为 display_errors = on。
- 3. 重新启动 Apache 以确保更改永久生效。
- 4. 检查 PHPInfo（在您的 hello.php 程序中）以确保更改已生效。

## Windows 扩展

PHP 自带许多扩展，允许您修改其行为。您可以通过添加新模块为您的 PHP 副本添加功能。要查找 php.ini 中描述这些扩展的部分，请在 php.ini 文件中查找 windows extensions。

您将看到类似这样的代码：

```
;Windows Extensions
;extension=php_bz2.dll
;extension=php_ctype.dll
;extension=php_cpdf.dll
;extension=php_curl.dll
;extension=php_cybercash.dll
;extension=php_db.dll
;extension=php_dba.dll
;extension=php_dbase.dll
;extension=php_dbx.dll
;extension=php_domxml.dll
;extension=php_dotnet.dll
;extension=php_exif.dll
;extension=php_fbsql.dll
;extension=php_fdf.dll
;extension=php_filepro.dll
;extension=php_gd.dll
;extension=php_gettext.dll
;extension=php_hyperwave.dll
;extension=php_iconv.dll
;extension=php_ifx.dll
;extension=php_iisfunc.dll
;extension=php_imap.dll
;extension=php_ingres.dll
;extension=php_interbase.dll
;extension=php_java.dll
;extension=php_ldap.dll
;extension=php_mbstring.dll
;extension=php_mcrypt.dll
;extension=php_mhash.dll
;extension=php_mssql.dll
;extension=php_oci8.dll ;extension=php_openssl.dll ;extension=php_oracle.dll
;extension=php_pdf.dll ;extension=php_pgsql.dll ;extension=php_printer.dll
;extension=php_sablot.dll ;extension=php_snmp.dll ;extension=php_snmp.dll
;extension=php_sockets.dll ;extension=php_sybase_ct.dll ;extension=php_xslt.dll
;extension=php_yaz.dll ;extension=php_zlib.dll
:::: I added gd2 extension extension=php_gd2.dll
:::: I added ming support extension=php_ming.dll
:::: I added mysql extension extension=php_mysql.dll
```

大多数扩展都以分号开头。这个字符充当注释字符，导致该行被忽略。要添加特定扩展，只需删除行首的分号即可。我通常会在代码中添加注释，以提醒自己添加了此扩展。

XAMPP 默认内置了对 MySQL 的支持，但如果没有，您也可以自行修复。

由于我在 PHP 6 标准化之前写了这本书，我不得不进行比您更多的配置。我添加了 php_mysql.dll 扩展。这允许支持本书后半部分使用的 MySQL 数据库语言。通过删除 mysql 行开头的分号字符来添加对该库的支持。

您可以通过再次查看 phpinfo() 函数的结果来确定 PHP 是否添加了对 MySQL 的支持。如果单独公开 php_mysql.dll 扩展不起作用，您可能需要找到 libmysql.dll 文件并将其移动到 C:\Windows 目录。

我还添加了对两个我偶尔使用的图形库的支持。gd2 库允许我构建和修改图形，ming 允许我创建 Flash 电影。在您熟悉基本 PHP 编程之前，无需担心公开这些文件。但是，当您准备好时，知道可以通过支持新模块轻松扩展 PHP 功能，这真是太好了。

查看 php.ini 中的 extension_dir 变量，以了解 PHP 期望在哪里找到所有扩展文件。该目录中的任何 .dll 文件都可以是扩展。您也可以下载新扩展，并在准备好扩展 PHP 功能时安装它们。如果某些东西无法正常工作，请将 PHP 目录中的 DLL 复制到 extension_dir 指示的目录中。

目前没有迫切需要添加扩展。除非您有充分的理由，否则不要冒险搞乱您的配置。XAMPP 中的配置是一个相当不错的起点。


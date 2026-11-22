

## 命令行覆盖控制文件

SQLLDR 的许多选项既可以放在控制文件中，也可以在命令行上使用。例如，我可以使用 INFILE= FILENAME，也可以使用 SQLLDR ... DATA=FILENAME。命令行会覆盖控制文件中的任何选项。你不能指望控制文件中的选项实际上会被使用，因为执行 SQLLDR 的人可以覆盖它们。

## SQLLDR 摘要

在本节中，我们探讨了加载数据的许多领域。我们涵盖了将遇到的典型日常问题：加载分隔文件、加载定长文件、加载包含图像文件的目录、对输入数据使用函数来转换输入，等等。我们没有详细介绍使用直接路径加载器进行大规模数据加载；相反，我们只是轻轻触及了该主题。我们的目标是回答使用 SQLLDR 时经常出现的问题，并影响最广泛的受众。

## 平面文件卸载

SQLLDR 不做的一件事，而且 Oracle 也没有提供命令行工具来做这件事，就是以 SQLLDR 或其他程序可理解的格式卸载数据。如果不使用 Data Pump EXPDP/IMPDP，这对于在系统之间移动数据将非常有用。使用 EXPDP/IMPDP 在系统之间移动数据对于中等数量的数据来说工作良好——只要两个系统都是 Oracle 即可。

注意 APEX 作为其 SQL Workshop 的一部分提供数据导出功能，SQL Developer 也是如此。您可以轻松将信息导出为 CSV 格式。这对于几兆字节的信息效果很好，但不适合几十兆字节或更多。

我们将开发一个小型 PL/SQL 实用程序，可用于在服务器上以 SQLLDR 友好的格式卸载数据。此外，Ask Tom 网站上还提供了用于在 Pro*C 和 SQL*Plus 中执行此操作的等效工具，网址为 http://tkyte.blogspot.com/2009/10/itpasktomoraclecomktypeflat.html。该 PL/SQL 实用程序在大多数小型情况下效果良好，但使用 Pro*C 将获得更好的性能。请注意，如果您需要在客户端而不是服务器上生成文件（PL/SQL 将在服务器上创建文件），Pro*C 和 SQL*Plus 也很有用。

我们将创建的包的规范如下：

```
EODA@ORA12CR1> create or replace package unloader
 2  AUTHID CURRENT_USER
 3  as
 4  /*
 5   * Function run -- unloads data from any query into a file
 6   and creates a control file to reload that
 7   data into another table
 8  */
 9  p_query    = SQL query to "unload". May be virtually any query.
10  p_tname    = Table to load into. Will be put into control file.
11  p_mode     = REPLACE|APPEND|TRUNCATE -- how to reload the data.
12  p_dir      = directory we will write the ctl and dat file to.
13  p_filename = name of file to write to. I will add .ctl and .dat
14             to this name.
15  p_separator = field delimiter. I default this to a comma.
16  p_enclosure = what each field will be wrapped in
17  p_terminator = end of line character. We use this so we can unload
18             and reload data with newlines in it. I default this
19             to '\n' (a pipe and a newline together) and '\r\n' on NT.
20  You need only to override this if you believe your
21  data will have that default sequence of characters in it.
22  */
23  function run( p_query    in varchar2,
24              p_tname    in varchar2,
25              p_mode     in varchar2 default 'REPLACE',
26              p_dir      in varchar2,
27              p_filename in varchar2,
28              p_separator in varchar2 default ',',
29              p_enclosure in varchar2 default '"',
30              p_terminator in varchar2 default '|' )
31  return number;
32  end;
33  /
Package created.
```

请注意 AUTHID CURRENT_USER 的用法。这允许将此包在数据库中安装一次，并由任何人用来卸载数据。该人只需要对要卸载的表具有 SELECT 权限，以及对该包具有 EXECUTE 权限。如果在此情况下不使用 AUTHID CURRENT_USER，则此包的所有者需要对所有要卸载的表具有直接 SELECT 权限。此外，由于此例程完全易受 'SQL 注入' 攻击（它将任意 SQL 语句作为输入），CREATE 语句必须指定 AUTHID CURRENT_USER。如果它是默认定义者权限例程，则任何对其具有 EXECUTE 权限的人都可以使用所有者的权限执行任何 SQL 语句。如果您知道某个例程可 SQL 注入，那它最好是调用者权限例程！

> **注意** 此 SQL 将以调用此例程的调用者的权限执行。但是，所有 PL/SQL 调用将以被调用例程的定义者的权限运行；因此，任何对该包具有执行权限的人都隐式获得了使用 UTL_FILE 写入目录的能力。

包体如下。我们使用 UTL_FILE 写入控制文件和数据文件。DBMS_SQL 用于动态处理任何查询。我们在查询中使用一种数据类型：VARCHAR2(4000)。这意味着我们无法使用此方法卸载 LOB，如果 LOB 大于 4,000 字节，则确实如此。但是，我们可以使用 SUBSTR 卸载最多 4,000 字节的任何 LOB。此外，由于我们将 VARCHAR2 作为唯一的输出数据类型，我们可以处理长度最多 2,000 字节（4,000 个十六进制字符）的 RAW，这对于除 LONG RAW 和 LOB 以外的所有内容都足够。此外，任何引用非标量属性（复杂对象类型、嵌套表等）的查询都无法与此简单实现一起使用。以下是一个 90% 的解决方案，意味着它有 90% 的时间可以解决问题。

```
EODA@ORA12CR1> create or replace package body unloader
2  as
3

4
5   g_theCursor         integer default dbms_sql.open_cursor;
6   g_descTbl           dbms_sql.desc_tab;
7   g_nl                varchar2(2) default chr(10);
```

这些是包体中使用的一些全局变量。全局游标在首次引用此包时打开一次，并且将保持打开状态直到我们注销。这避免了每次调用此包时获取新游标的开销。G_DESC_TBL 是一个 PL/SQL 表，将保存 DBMS_SQL.DESCRIBE_CALL 的输出。G_NL 是一个换行符。我们在需要嵌入换行符的字符串中使用它。我们不需要为 Windows 调整此项--UTL_FILE 会在字符串中看到 CHR(10) 并自动将其转换为回车/换行符。

接下来，我们有一个用于将字符转换为十六进制的小型便捷函数。它使用内置函数来完成此操作：

```
9  function to_hex( p_str in varchar2 ) return varchar2
10 is
11
12 begin
13   return to_char( ascii(p_str), 'fm0x' );
14 end;
15
```

最后，我们创建另一个便捷函数 IS_WINDOWS，根据我们是否在 Windows 平台上返回 TRUE 或 FALSE，因此行尾是一个双字符字符串，而不是大多数其他平台上的单字符。我们使用内置的 DBMS_UTILITY 函数 GET_PARAMETER_VALUE，可用于读取大多数参数。我们检索 CONTROL_FILES 参数并查找其中是否存在 \ --如果找到，则表示我们在 Windows 上：

```
16 function is_windows return boolean
17 is
18   l_cfiles varchar2(4000);
19   l_dummy number;
20
21 begin
22   if (dbms_utility.get_parameter_value( 'control_files', l_dummy, l_cfiles )>0)
23   then
24      return instr( l_cfiles, '\' ) > 0;
25   else
26      return FALSE;
27   end if;
```

注意 IS_WINDOWS 函数确实依赖于您在 CONTROL_FILES 参数中使用 \\。请注意，您可以使用 / ，但这非常不寻常。

以下是一个过程，用于创建控制文件以重新加载卸载的数据，使用由 DBMS_SQL.DESCRIBE_COLUMNS 生成的 DESCRIBE 表。它为我们处理操作系统特定细节，例如操作系统是否使用回车/换行符（这用于 STR 属性）：

```
procedure dump_ctl( p_dir in varchar2,
    p_filename in varchar2,
    p_tname in varchar2,
    p_mode in varchar2,
    p_separator in varchar2,
    p_enclosure in varchar2,
    p_terminator in varchar2 )
is
    l_output utl_file.file_type;
    l_sep varchar2(5);
    l_str varchar2(5) := chr(10);
begin
    if ( is_windows )
    then
    l_str := chr(13) || chr(10);
    end if;
    l_output := utl_file.fopen( p_dir, p_filename || '.ctl', 'w' );
    utl_file.put_line( l_output, 'load data' );
    utl_file.put_line( l_output, 'infile "' ||
    p_filename || '.dat" "str x' ||
    utl_raw.cast_to_raw( p_terminator ||
    l_str ) || '"' );
    utl_file.put_line( l_output, 'into table "' || p_tname ||
    p_mode );
    utl_file.put_line( l_output, 'fields terminated by X' ||
    to_hex(p_separator) ||
    ''' enclosed by X''' ||
    to_hex(p_enclosure) || '''' );
    utl_file.put_line( l_output, '(' );
    for i in 1 .. g_descTbl.count
    loop
    if ( g_descTbl(i).col_type = 12 )
    then
    utl_file.put( l_output, l_sep || g_descTbl(i).col_name ||
    '' date "ddmmyyyyhh24miss" );
    else
```




| Package | Technology | New | Update |
| :--- | :--- | :--- | :--- |
| DBMS_METADATA | 数据字典到XML元数据或创建 | | |
| DBMS_MGD_ID_UTL | 设置/获取：日志级别、代理、元数据 | X | |
| DBMS_MGW... | Oracle消息网关服务 | | X |
| DBMS_OBFUSCATION_TOOLKIT | 加密 | | |
| DBMS_OFFLINE_OG | 高级复制 | | |
| DBMS_RANDOM | 随机数据生成 | | |
| DBMS_RECTIFIER_DIFF | 检测并修复复制站点之间的数据差异 | | |
| DBMS_REFRESH | 物化视图刷新组管理 | | |
| DBMS_REPAIR | 检测并修复损坏的数据块 | | |
| DBMS_REPCAT | 对称复制用户/模板管理 | | |
| DBMS_REPUTIL | 影子表管理 | | |
| DBMS_RESULT_CACHE | 共享池缓存的部分管理 | X | |
| DBMS_RESUMABLE | 挂起/超时大型运行程序 | | |
| DBMS_RLMGR | 规则管理器API | | X |
| DBMS_RLS | 虚拟专用数据库的细粒度访问控制 | | |
| DBMS_ROWID | ROWID管理，包括创建和检索 | | |
| DBMS_RULE... | 规则管理器API | | X |
| DBMS_SERVER_ALERT | 当DB服务器阈值达到时提醒DBA | | X |
| DBMS_SERVICE | DB服务管理 | | |
| DBMS_SESSION | 以编程方式更改会话 | | X |
| DBMS_SHARED_POOL | 共享池内存空间管理 | | |
| DBMS_SPACE... | 段增长分析 | | X |
| DBMS_SQL | 动态PL/SQL和类型 | | X |
| DBMS_STORAGE_MAP | 与FMON通信 | | |
| DBMS_TDB | 用于移动数据库的RMAN可传输诊断 | | |
| DBMS_TRACE | 跟踪和统计信息收集 | | X |
| DBMS_TRANSACTION | SQL事务管理接口 | | |
| DBMS_TTS | 可传输表空间管理 | | |
| DBMS_TYPES | 内置常量和类型 | | |
| DBMS_UTILITY | 各种实用工具 | | X |
| DBMS_WM | Oracle数据库工作区管理器接口 | | |
| DBMS_XA | XA/Open接口接口 | X | |
| HTF | 超文本函数和过程 | | |
| HTTP | 超文本函数和过程 | | |
| OWA... | 数字医学成像与通信（DICOM）管理 | | |
| OWA... | PL/SQL Web应用程序 | | |
| SDO... | 空间/映射 | X | |
| SEM... | 资源描述框架和Web本体语言接口 | X | |
| UTL_COLL | 确定集合项是否为定位符 | | |
| UTL_COMPRESS | 数据压缩 | | |
| UTL_DBWS | 数据库Web服务 | | |
| UTL_ENCODE | RAW到标准数据的转换 | | |
| UTL_FILE | 写入操作系统文件 | | |
| UTL_HTTP | 在PL/SQL中访问Internet | | |
| UTL_I18N | PL/SQL中的全球化支持 | | |
| UTL_INADDR | Internet寻址实用工具 | | X |
| UTL_MAIL | 电子邮件实用工具 | | |
| UTL_NLA | varray中的统计分析 | | |
| UTL_RAW | 原始数据类型操作 | | |
| UTL_RECOMP | 无效数据库对象的重新编译 | | X |
| UTL_REF | 基于引用的操作和泛型类型方法的支持 | | |
| UTL_SMTP | 电子邮件实用工具 | | X |
| UTL_TCP | TCP/IP实用工具 | | X |
| UTL_URL | URL地址字符管理 | | |
| WPG_DOCLOAD | 下载BLOB和BFILE的接口 | | |

| Package | Technology | New | Update |
| :--- | :--- | :--- | :--- |
| DBMS_CSX_ADMIN | 移动XML表空间 | X | |
| DBMS_RESCONFIG | XML监听器配置 | X | |
| DBMS_XDB... | XML访问控制列表和用户管理 | X | X |
| DBMS_XEVENT | XML事件管理 | X | |
| DBMS_XML... | XML对象管理和操作 | X | X |

表D-9展示了Oracle支持XML数据库的努力。Oracle致力于为其用户提供XML功能。

概述：Oracle提供了一个广泛的内置代码库，以支持其开发者社区。

该库的功能，连同SQL函数，使您能够用更少的代码完成更多工作。

## 包使用示例

本节展示的示例演示了四个重要内置包的用法。
这些示例展示了如何利用Oracle的内置包和类型，同时也应该能帮助您简化代码。我将简要介绍以下每个包，然后向您展示如何使用其中的一个方面。本附录的篇幅限制使得详细介绍每个内置包不太现实——那将需要几千页的篇幅。

- DBMS_APPLICATION_INFO
- DBMS_COMPARISON
- DBMS_CRYPTO
- DBMS_PGA

### DBMS_APPLICATION_INFO示例

您是否曾想在长时间运行的进程中检查程序的状态？有几种方法可以了解程序的状态，没有哪种方法比使用dbms_application_info包更高效。事实上，监控长时间运行进程最常见的方法之一是在循环中放置COMMIT语句。

关于使用这种方法，我有一句话要说：绝对、绝对不要这么做。如果您现在正在使用，请停止。我想不出还有什么比在每一行都进行多余的提交更能拖慢数据库的了。

以下代码块创建了一个大表，我们可以用它来测试各种进度采样方法；

```
SQL> CREATE TABLE mongo_item AS
   2  SELECT rownum item_id
   3  , item_barcode||'#'||rownum item_barcode
   4  , item_title
   5  , item_subtitle
   6 , item_desc
   7 FROM item CROSS JOIN
   8 (SELECT * FROM dual CONNECT BY LEVEL <= 100000 );
```

哇！24.48秒内有9,300,000行。这是在我为沙箱环境搜集的旧硬件上完成的。请注意，这是大多数人五年前会认为遥不可及或奢求的硬件，但尽管如此，它已经很旧了。到目前为止，我从未找到比使用CREATE TABLE AS（CTAS）方法更快的移动或修改数据的方法。去年我有幸在Exadata X-2和Fusion-IO卡上测试了这些理论。使用CTAS和dbms_scheduler包，我在X-2上达到了每秒13,000,000行，在最新的Fusion-IO硬件上达到了大约7 Gbps。

牢记这些数字，以下示例展示了在循环中放置COMMIT语句的不良做法。以下代码块更新了9,300,000行，每行发出一次提交：

```
SQL> DECLARE
   2   CURSOR c IS
   3   SELECT * FROM mongo_item;
   4
   5   BEGIN
   6   FOR i IN c LOOP
   7   UPDATE mongo_item
   8   SET item_desc = 'This is the slowest and nastiest thing you '
   9   || 'can do to your database... just don't do it.'
  10  WHERE CURRENT OF c;
  11  COMMIT;
  12  END LOOP;
  13  END;
  14  /
```

关于这个代码块值得注意的是，它在做一件CTAS方法在不到30秒内就能完成的事情时，会消耗大量的CPU周期。我为您拍摄了System-Gnome-Monitor的截图（见图D-1），以向您展示该语句使用了多少CPU。

如您所见，这是一段糟糕的代码。我将其视为一种吸命的水蛭，但它吸走的不是您的生命，而是您数据库的生命。如我所说，如果您正在做这种事，应该停止！

我等待了痛苦的29分钟23秒才等到作业完成。与CTAS方法每秒完成379,902行不同，这个代码块以每秒仅5,275行的速度完成了操作。它在运行期间还占用了三个CPU核心。

除了CTAS之外，下一种最佳方法是批量更新表。我们可以在更新过程中使用dbms_application_info包的set_session_longops过程来查看其进度，如下所示：

```
SQL> DECLARE
   2   /* Declare an associative array indexed by an integer. */
   3   TYPE udt_rowid IS TABLE OF rowid INDEX BY PLS_INTEGER;
   4
   5   /* Declare local variables. */
   6   lv_rowid UDT_ROWID;
```

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1010_0.png)

图D-1. 慢动作更新

```
   7   lv_rindex      BINARY_INTEGER;
   8   lv_sino        BINARY_INTEGER;
   9   lv_obj         BINARY_INTEGER;
  10  lv_totalwork   INTEGER;
  11  lv_sofar       INTEGER;
  12
  13  /* Declare a cursor against a table. */
  14  CURSOR c IS
  15  SELECT ROWID rid
  16  FROM   mongo_item;
```


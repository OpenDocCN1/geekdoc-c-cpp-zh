

### 并发控制（续）
- 非事务触发器，273
- READ COMMITTED 语句，269
- 重启，270
- UPDATE 语句，267, 272
- UTL_MAIL 函数，273

### 并发用户与每秒事务数，185

### CONS 视图，223

### 一致性数据库，54-55

### 控制文件，73, 111

### 基于代价的优化器 (CBO)，422

### CREATE INDEX 命令，478, 673

### CREATE INDEX ONLINE 命令，238

### CREATE INDEX 语句，471-472, 478, 486

### CREATE 语句，230, 478, 536

### CREATE TABLE AS SELECT 语句，673-674

### CREATE VIEW 命令，238

### CURSOR_SHARING 参数，182

## D

### 数据库块写入进程 (DBWn)，173

### 数据库配置助手 (DBCA)，108

### 数据库驻留连接池 (DRCP)，177, 186

### 数据库表
- 聚集索引（参见 聚集索引表）
- 哈希聚集索引
  - 创建，397-399, 402
  - 创建，397
  - 已弃用，397
  - HASHKEYS 选项，397
  - HEAP 表，402
  - HWM，398
  - I/O 绑定和执行查询，402
  - PL/SQL 包，399-401
  - 单表，402-403
  - TKPROF 显示，HEAP 表，401
  - 用法，396

### 堆组织表
- COMPRESS/NOCOMPRESS，373
- 压缩，370-371
- DBMS_METADATA，372
- 定义，370
- FREELIST，372
- INITRANS，372
- INSERTS，371
- OLTP 环境，371
- PCTFREE，372
- PCTUSED，372
- 用法，371

### IOTs（参见 索引组织表 (IOTs)）

### 嵌套表（参见 嵌套表）

### 对象表（参见 对象表）

### 排序哈希集群，405

### 临时表（参见 临时表）

### 术语（参见 术语；数据库表）

### 类型，357
- 聚集索引，355
- 外部，356
- 哈希集群，355
- 堆组织，355
- IOTs，355
- 嵌套，356
- 对象，356
- 排序哈希集群，356
- 临时，356

### 数据定义语言 (DDL)
- 锁，212, 225
- 可中断解析锁，239-240
- CREATE INDEX ONLINE 命令，238
- CREATE VIEW 命令，238
- DBMS_ 包，239
- Online 关键字，237
- parallel 选项，236
- SELECT 语句，237
- 类型，236
- 语句，283

### 数据文件，73
- 自动存储管理 (ASM)，103
- 集群文件系统，103
- 定义，102
- 字典管理和本地管理表空间，107
- 操作系统 (OS) 文件系统，102
- 原始分区，103
- 存储层次结构
  - 块，104-106
  - 区，104-105
  - 段，104-105
  - 表空间，104, 106-107

### 数据加载，897
- 外部表（参见 外部表）
- SQLLDR 表（参见 SQLLDR）

### 数据操纵语言 (DML) 锁，225
- TM，234
- TX (事务) 锁，226
- CREATE 语句，230-231
- DEPT 表创建，227-228
- INITRANS 参数，233
- NOWAIT 选项，226
- PCTFREE 参数，233
- parallel 选项，233
- REQUEST 列，229
- 存储过程，231-232
- V$ 表，227-229

### 数据泵文件，74
- CREATE TABLE 语句，123-124
- DIRECTORY 对象，123
- EXPDP 和 IMPDP 工具，123
- 用法，122
- XML，122

## E

### 数据泵主进程 (DMN)，201

### 数据卸载，697

### 数据泵格式，723

### 平面文件，756
- AUTHID CURRENT_USER，757
- CONTROL_FILES 参数，758
- 数据文件，762
- 数据泵，763
- DESCR 列，763
- DUMP.CTL，761
- 封闭字符，760
- NLS_DATE_FORMAT，761
- 规范包，757

### 数据仓库系统，589

### DATE_COL 列，502

### DATE 类型
- ADD_MONTHS 函数，549-551
- 属性，546
- 日期时间，512
- DUMP 函数，546-547
- 格式，545
- MONTHS_BETWEEN 函数，531
- NUMTODSINTERVAL 函数，549
- NUMTOYMINTERVAL 函数，549
- 表创建，547-548
- 技术，548
- 截断，547

### DBA_DDL_LOCKS 视图，239

### DB_*_CACHE_SIZE 参数，150

### DBMS_CRYPTO.HASH 方法，214

### DBMS_LOCK 包，218-219, 250

### DBMS_OBFUSCATION_TOOLKIT.MD5 方法，214

### DBMS_RANDOM 包，468

### DBMS_RANDOM.RANDOM 函数，477

### DBMS_SHARED_POOL 包，162

### DBMS_SQL.GENERATE_SHA 方法，215

### DBMS_STATS 包，444

### DBMS_UTILITY.GET_HASH_VALUE 语句，219

### DBMS_XPLAN 包，500, 623

### 死锁
- B*Tree 索引，224
- CONS 视图，223
- 外键，222-223
- 主键，222
- 场景，221
- 跟踪文件，220

### 决策支持系统 (DSS)，113

### decode() 函数，210

### 默认分区，600

### 默认池，155

### 默认跟踪文件，91

### DELETE 命令，206

### DELETE_INDEX_STATS 语句，472

### 降序索引，440, 452

### DESC 关键字，452

### DETERMINISTIC 关键字，477-478

### 诊断跟踪，91

### 区分元素，507

### DISORGANIZED_PK 索引，463-464

### DISORGANIZED_TABLE，461-463, 465

### 自助式 (DIY) 并行，684
- BIG_TABLE 创建，691
- CREATE TABLE ... BY ROWID 过程，689
- DBA_HIST_SQL_EXECUTE_CHUNKS 视图，689-690
- DBMS_PARALLEL_EXECUTE 包，688
- DBMS_SCHEDULER 包，689
- JOB_QUEUE_PROCESSES，692, 694
- NTILE 函数，694
- SERIAL 过程，692
- SERIAL 例程，688
- SYS_CONTEXT，688

### DROP 命令，610

### DT 列，558

### DUAL 表，158

### Dump (DMP) 文件，74, 121

### Dump 函数，447, 516, 526, 546

### Dump (跟踪) 目标，90

### 基于版本的重定义 (EBR)，240

### 嵌入式换行符
- FIX 属性，740
- STR 属性，743
- 字符串字符，739
- VAR 属性，742
- 总结，744

### EMPNO 主键，210

### EMP 表，460-461

### ENABLE STORAGE IN ROW 子句，566

### 企业 Java Beans (EJBs)，5

### 实体关系图 (ERD)，44

### EXP/IMP 文件，121

### EXP 工具，517

### 扩展列索引，489

### 基于函数的索引，492

### 虚拟列，490

### 可扩展索引，486

### 外部表，356
- ALTER TABLE 命令，711
- REJECT 选项，708
- COUNT(*)，709
- 数据类型错误，709
- INSERT 语句，698
- 多服务器问题，711
- 并行处理，711
- 预处理，712
- 压缩文件，目录，716
- df 命令，713
- 错误文档，716
- PREPROCESSOR 指令，722
- 修剪字符，720
- WHERE 子句，716
- 设置，698
- SQLLDR
  - 访问参数，700
  - 列名，697, 699
  - CREATE DIRECTORY 语句，700
  - CREATE TABLE 语句，699
  - 快速模式，704
  - EXTERNAL_TABLE 参数，699
  - INSERT 语句，702
  - 读取和写入访问，702
  - TKYE 目录，703

### EXTRACT，559

### 提取、转换、加载 (ETL) 工具，674

## F

### 快速全扫描，456

### 恐惧、不确定性和疑虑 (FUD)，3

### 细粒度访问控制 (FGAC)，48

### FIX 属性，740

### 闪回日志文件，73

### FLASHBACK AREA 命令，120-121

### FLASHBACK DATABASE 命令，119-120

### FLASHBACK TABLE 命令，579, 619

### 平面文件，74, 124

### 浮点数，535

### 专注后台进程。参见 后台进程。

### 外键，497

### FOR UPDATE 子句，225

### FOR UPDATE NOWAIT 命令，209

### FOR X (SELECT * FROM T) 查询，450

### free() 函数，164

### FREELIST，505-507

### FREELIST GROUPS 功能，457

### FROM 子句，471

### FULL SCAN 函数，501

### 基于函数的索引，492

### 基于函数的索引，440, 473
- 优点，486
- 注意事项，486
- 示例，ORA-01743，485
- 扩展，474
- 包含某些行，483
- 选择性唯一性，484

## G

### G_CURSOR 变量，542

### 全局索引分区
- 异步维护
- 创建，635
- 删除/截断表，635
- UPDATE GLOBAL INDEXES 子句，636-637
- 数据仓库，629
- 定义，620
- 维护，633
- MAXVALUE 属性，628
- nooverflow，628
- OLTP 系统，637
  - CLERK 数据，642
  - DEPTNO 和 JOB，639
  - EMPLOYEE 数据，638
  - 目标，638
  - INDEX RANGE SCAN，641
  - INDEX UNIQUE SCAN，640
  - 主键，639
  - 查询计划，640
  - TABLE ACCESS BY ROWID，642
- 滑动窗口，639

### FY_2014 分区，631

### 加载过程，629

### 性能，632

### 设置，仓库表，630

### TIMESTAMP 列，629-630

### WITHOUT VALIDATION 子句，632

### TIMESTAMP 类型，627

### G_QUERY 变量，542

### GROUP BY 子句，496, 649

## H

### HASH_AREA_SIZE 参数，129

### 哈希聚集表，355

### 哈希分区，598
- 定义，590
- 哈希值，597
- RPAD，597
- 存储过程，596
- 表名和并集，596
- 工作原理，594

### 堆组织表，355
- COMPRESS/NOCOMPRESS，373
- 创建，370-371
- DBMS_METADATA，372
- 已删除行，370
- FREELIST，372
- INITRANS，372
- INSERTS，371
- ORDER BY 语句，371
- PCTFREE，372
- PCTUSED，372
- 用法，371

### 高度平衡，442

### HEIGHT 属性，442-443

### HEXTORAW 函数，526


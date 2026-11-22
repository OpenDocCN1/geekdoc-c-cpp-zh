
这条语句查询 UPDATE 语句的结果：

```sql
SQL> SELECT   m1.member_id AS "Member ID",
  2        ,   m1.credit_card_number AS "Credit Card #1"
  3        ,   m2.credit_card_number AS "Credit Card #2"
  4        FROM   video.member#1 m1
  5        ,   video.member#2 m2
  6        WHERE   m1.member_id = m2.member_id;
```

它显示 UPDATE 语句的结果：

| 成员 ID | 信用卡 #1 | 信用卡 #2 |
|-----------|----------------|----------------|
| 1001 | 1111-2222-3333-4444 | 1111-2222-3333-4444-123 |
| 1002 | 2222-3333-4444-5555 | 2222-3333-4444-5555-123 |
| ... | | |

请注意，两个表中的 credit_card_number 列值不同。这表明表已不同步，在分布式模型中，这通常是 DBA 必须修复的问题。

下一个匿名块使用 dbms_comparison 包创建并执行比较。不幸的是，dbms_comparison 包未在 PDB 系统目录中默认安装。这意味着您需要手动安装它。以具有 SYSDBA 权限的 ADMIN 用户身份连接到 PDB，并运行以下两个脚本：

```sql
SQL> @/?/rdbms/admin/dbmscmp.sql
SQL> @/?/rdbms/admin/prvtcmp.plb
```

您可以 DESCRIBE dbms_comparison 包以验证其是否已成功编译，并可在 PDB 中供您的 SYSDBA 角色使用。每个比较都需要一个唯一名称。此示例使用 COMPARE_NAME 作为比较名称。它检测此差异，并将这些差异提交到数据字典表。

```sql
SQL> DECLARE
  2   /* Declare local variables. */
  3   lv_compare_results   DBMS_COMPARISON.COMPARISON_TYPE;
  4   lv_difference        BOOLEAN;
  5
  6   /* Create the comparison. */
  7   dbms_comparison.create_comparison( comparison_name => 'Compare_Name'
  8                                   ,schema_name       => 'video'
  9                                   ,object_name       => 'MEMBER#1'
 10                                   ,dblink_name       => 'loopbackdb'
 11                                   ,remote_schema_name => 'video'
 12                                   ,remote_object_name => 'MEMBER#2');
 13
 14   /* Check for a difference between the two tables. */
  15   lv_difference :=
  16   dbms_comparison.compare( 'Compare_Name'
  17                           ,lv_compare_results
  18 , NULL
 19 , NULL
 20 , TRUE);
 21
 22 /* Print messages for not found and found. */
 23 IF lv_difference THEN
 24 dbms_output.put_line('None found.');
 25 ELSE
 26 dbms_output.put_line('Difference found.');
 27 END IF;
 28 END;
 29 /
```

第 3 行使用包数据类型声明局部变量。第 7 至 12 行调用 dbms_comparison 包的 create_comparison 过程。您必须确保 comparison_name 参数是唯一的。使用相同名称的第二次尝试将失败，因为名称会在 Oracle 存储它们的表中冲突。您还应注意，不同的表名被分配给 object_name 和 remote_object_name 参数。第 16 至 20 行对 dbms_comparison 包的 compare 函数的调用将布尔值返回给第 15 行的 lv_difference 变量。如果您忘记 comparison_name 参数必须是唯一的，此错误消息会提醒您：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1018_0.png)

您可以使用 purge_comparison 或 drop_comparison 过程来删除先前的比较数据，如下所示：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1018_1.png)

以下查询返回描述 member#1 和 member#2 表之间检测到的任何比较差异的某些存储元数据：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1018_2.png)

查询返回任何存在差异的行：

| 比较名称 | 扫描 ID | 状态 |
|---|---|---|
| COMPARE_NAME | 2 | DIF |
| COMPARE_NAME | 2 | DIF |
| ... | | |

如您所见，Oracle 为每个不同的行分配了 SCAN_ID，并在 STATUS 列中分配了 DIF 状态。接下来列出了 19 个数据字典视图，用于在不同的视图访问级别显示有关更改的信息。访问级别为 CDB_、DBA_、ALL_ 和 USER_，但请注意，并非所有视图都享有所有访问级别。

- CDB_DBA_USER_COMPARISON
- CDB_DBA_USER_COMPARISON_COLUMNS
- CDB_DBA_USER_COMPARISON_ROW_DIF
- CDB_DBA_USER_COMPARISON_SCAN
- CDB_DBA_ALL_USER_COMPARISON_SCAN_SUMMARY
- CDB_DBA_USER_COMPARISON_SCAN_VALUES

以下代码块使用视图 dba_comparison_row_dif 中的信息来驱动 member#1 和 member#2 表之间的数据重新同步：

```sql
SQL> DECLARE
  2  /* Declare local variables. */
  3  lv_compare_results    DBMS_COMPARISON.COMPARISON_TYPE;
  4  lv_counter            NUMBER := 0;
  5  lv_difference         BOOLEAN;
  6  lv_message            VARCHAR2(10);
  7
  8  /* Declare switch back cursor. */
  9  CURSOR switch_back IS
 10  SELECT comparison_name
 11        ,scan_id
 12        ,status
 13  FROM   dba_comparison_row_dif;
 14
 15  BEGIN
 16  /* Read through the switch back. */
 17  FOR i IN switch_back LOOP
 18  dbms_comparison.converge
 19  ( comparison_name => 'COMPARE_NAME'
 20  , scan_id        => i.scan_id
 21  , scan_info      => lv_compare_results
 22  , converge_options => DBMS_COMPARISON.CMP_CONVERGE_LOCAL_WINS
 23  , perform_commit => TRUE
 24  , local_converge_tag => NULL
 25  , remote_converge_tag => NULL);
 26
 27  /* Recheck comparison. */
lv_difference := dbms_comparison.recheck( 'COMPARE_NAME'
  , i.scan_id
  , TRUE);
/* Check for a difference. */
IF lv_difference THEN
  dbms_output.put_line('Scan ID ['||i.scan_id||'] is the same.');
ELSE
  dbms_output.put_line('Scan ID ['||i.scan_id||'] is different.');
/* Increment counter when there's a difference. */
  lv_counter := lv_counter + 1;
END IF;
END LOOP;
/* Purge and drop comparison. */
IF lv_counter > 1 THEN
  dbms_comparison.purge_comparison('COMPARE_NAME');
  dbms_comparison.drop_comparison('COMPARE_NAME');
END IF;
END;
/
```

请注意，第 33 行检查 lv_difference 的值。如果为 false，则 lv_counter 变量加 1。代码完成 FOR 循环后，它会计算计数器变量，从数据字典视图中清除比较结果，并删除比较。

以下查询 member#1 和 member#2 表：

```sql
SQL> SELECT m1.member_id AS "Member ID",
  2 , m1.credit_card_number AS "Credit Card #1"
  3 , m2.credit_card_number AS "Credit Card #2"
  4 FROM video.member#1 m1
  5 , video.member#2 m2
  6 WHERE m1.member_id = m2.member_id;
```

它打印现在在两个表中一致的列值：

| 成员 ID | 信用卡 #1 | 信用卡 #2 |
| :--- | :--- | :--- |
| 1001 | 1111-2222-3333-4444 | 1111-2222-3333-4444 |
| 1002 | 2222-3333-4444-5555 | 2222-3333-4444-5555 |
| ... | | |

如果没有 Oracle 内置包，创建这些程序需要付出更大的努力。这是一个示例，Oracle PL/SQL 内置功能消除了您自行编写差异检查器或维护代码的需要。

## DBMS_CRYPTO

有时您需要以即使 SYS 用户也无法访问的方式加密列值。我创建了以下示例，以展示 dbms_crypto 包如何帮助您实现此目的。它使用用户定义类型 (UDT)，并假设您了解 Oracle Database 12c 中的对象类型。

作为参考，一名优秀的 DBA 只需在 SGA 中找到此明文密码即可。更安全的方法可能是将加密关键字隐藏在单列表中，或将其作为位置特定的子字符串嵌入到常用查找表列值中的某个字符串中。唉，我没有时间编写如此复杂的内容。

第一步是创建一个掩码 UDT，它只有一个 salary 属性或字段。对象类型的代码如下：

```sql
SQL> CREATE OR REPLACE TYPE masked IS OBJECT
 2 ( salary RAW(1000)
 3 , CONSTRUCTOR FUNCTION masked RETURN SELF AS RESULT
 4 CONSTRUCTOR FUNCTION masked ( salary NUMBER ) RETURN SELF AS RESULT
 5 , MEMBER FUNCTION get_raw_salary RETURN RAW
 6 , MEMBER FUNCTION get_salary ( KEY VARCHAR2 ) RETURN NUMBER
 7 , MEMBER FUNCTION to_string RETURN VARCHAR2
 8 , ORDER MEMBER FUNCTION equals ( object MASKED ) RETURN NUMBER )
 9 INSTANTIABLE FINAL,
10 /
```

撰写本文时，Oracle Database 12c PDB 未预配 dbms_crypto 包。这意味着您需要先安装它，然后才能编译以下对象主体。您必须以 PDB 的 SYSDBA 角色身份连接并运行两个文件。第一个文件定义主体规范，第二个文件定义包主体。

这些语句通过引用 $ORACLE_HOME 或 $ORACLE_HOME% 环境变量来调用包：

```sql
SQL> @?/rdbms/admin/dbmsobtk.sql
SQL> @?/rdbms/admin/prvtotkb.plb
```

作为 PDB 的 SYSDBA 用户，您必须将 dbms_crypto 包的 EXECUTE 权限授予目标架构用户。命令语法如下：

```sql
SQL> GRANT EXECUTE ON dbms_crypto TO schema_name;
```

我本想将整个对象主体放入书中，但按标准页面格式化时它有 127 行长，因此我决定只突出显示数据的加密和解密。脚本的名称是 use_dbms_crypto.sql，您可以在 McGraw-Hill Professional 网站上找到代码。

掩码 CONSTRUCTOR FUNCTION 加密数据。掩码对象类型的构造函数代码如下：

```
15 CONSTRUCTOR FUNCTION masked ( salary NUMBER ) RETURN SELF AS RESULT IS
16
17 /* Declare local variables for encryption. The object types hold
18 object instances and object body variables. When you place them
19 inside the methods it prevents their disclosure. */
20 lv_key_string VARCHAR2(4000) := 'Encrypt Me!';
21 lv_key RAW(1000);
22 lv_raw RAW(1000);
23 lv_encrypted_data RAW(1000);
24
25 BEGIN

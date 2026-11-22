

### 选择题：

- 11. 以下哪项是专用于包的 PRAGMA（预编译指令）？（多选）
  - A. AUTONOMOUS_TRANSACTION
  - B. AUTO_TRANSACTION
  - C. SERIALLY_REUSABLE
  - D. EXCEPTION_INIT
  - E. RESTRICT_REFERENCES

  C 正确。SERIALLY_REUSABLE 预编译指令仅适用于包。

- 12. 以下哪些可以在包规格中定义？（多选）
  - A. 对象类型
  - B. 记录类型
  - C. 函数
  - D. 过程
  - E. 自治函数

  B、C、D 和 E 正确。对象类型是仅限 SQL 的数据类型，不能在包内定义。

- 13. 以下哪项是公共可访问变量？（多选）
  - A. 在包的函数中声明的变量
  - B. 在包的过程中声明的变量
  - C. 在包规格中声明的变量
  - D. 在包体中函数或过程之外声明的变量
  - E. 以上全部

  C 正确。仅在包规格中定义的变量、数据类型、函数和过程才能公共访问。

- 14. 以下哪些支持重载？（多选）
  - A. 独立函数
  - B. 独立过程
  - C. 在包规格中声明的函数
  - D. 在包规格中声明的过程
  - E. 在包体中声明的函数

  C 和 D 正确。仅在包规格中定义的函数和过程才能重载。

- 15. 以下哪项保证每次调用包时变量都是新的？（多选）
  - A. 在自治函数中声明变量
  - B. 在本地过程中声明变量
  - C. 在本地函数中声明变量
  - D. 在包体中函数或过程之外声明变量
  - E. 在包规格中函数或过程之外声明变量

  A、B 和 C 正确。仅定义为局部变量的变量才是真正私有的。每次调用函数或过程时都会刷新它们。包规格和包体变量的值会持续存在，直到从 SGA 中老化移除。

## 第 10 章

### 判断题：

- 1. CLOB 和 NCLOB 数据类型是对象类型，在 SQL 上下文中需要显式构造。

  正确。CLOB 和 NCLOB 数据类型是对象类型，在 SQL 上下文中需要显式构造。

- 2. CLOB 和 NCLOB 数据类型是通用 LOB 类的子类。

  错误。CLOB 和 NCLOB 数据类型不是通用 LOB 类的子类。

- 3. BLOB 数据类型保存二进制流。

  正确。BLOB 数据类型可以保存二进制流，但也可能保存字符流。作为规则，BLOB 数据类型仅保存二进制流。

- 4. 可以在 INSERT 语句的 VALUES 子句中将字符串字面量赋值给 CLOB。

  错误。不能在 INSERT 语句的 VALUES 子句中将字符串字面量赋值给 CLOB 或 NCLOB。必须通过存储函数将字符串传递，该函数创建临时 CLOB 并返回 CLOB 数据类型。

- 5. 存储函数可以将 LONG 数据类型转换为 CLOB 数据类型。

  正确。存储函数可以将 LONG 数据类型转换为 CLOB 数据类型，侧边栏“将 LONG 转换为 CLOB”中提供了示例。

- 6. empty_blob 函数支持 CLOB、NCLOB 和 BLOB 数据类型。

  错误。empty_clob 函数支持 CLOB 和 NCLOB 数据类型，但不支持 BLOB 数据类型。处理 BLOB 数据类型时必须使用 empty_blob 函数。

- 7. 可以在 PL/SQL 上下文中将十六进制值字符串赋值给 BLOB 变量。

  正确。可以在 SQL 或 PL/SQL 上下文中将十六进制值赋值给 BLOB 变量。

- 8. BFILE 依赖虚拟目录来查找外部文件。

  正确。BFILE 的定位符是虚拟目录和文件名的组合。

- 9. SELECT-INTO 语句可以将字符串赋值给 CLOB 变量。

  正确。SELECT-INTO 语句仅在 PL/SQL 块内运行，它将 SELECT 列表中的结果赋值给局部 CLOB 变量。此类赋值受限于 VARCHAR2 的最大大小，当 max_string_size 参数设置为 EXTENDED 时，该大小为 32,767 字节。

- 10. SELECT-INTO 语句可以将 LONG 列值赋值给 CLOB 变量。

  错误。SELECT-INTO 语句不能赋值 LONG 列，因为它不支持 LONG 数据类型。TO_CHAR 函数也不接受 LONG 调用参数。因此，dbms_sql 包是将 LONG 转换为 CLOB 或 NCLOB 数据类型的唯一手段。

### 选择题：

- 11. 以下哪些是 dbms_lob 包中的按引用传递过程？（多选）
  - A. lob_readonly
  - B. write
  - C. lob_readwrite
  - D. writeappend
  - E. isopen

  B 和 D 正确。dbms_lob 包的 write 和 writeappend 过程是按引用传递过程。lob_readonly 和 lob_readwrite 是包常量，isopen 是函数。

- 12. 以下哪些是 dbms_lob 包中的函数？（多选）
  - A. open
  - B. isopen
  - C. converttoblob
  - D. unopened_file
  - E. issecurefile

  B 和 E 正确。dbms_lob 包的 isopen 和 issecurefile 函数是按引用传递函数。open 和 converttoblob 是 dbms_lob 包的过程，isopen 是函数。

- 13. 以下哪些是 dbms_lob 包中的异常？（多选）
  - A. OPEN_TOOMANY
  - B. NOPRIV_DIR
  - C. NOEXIST_DIRECTORY
  - D. UNINITIALIZED_BLOB
  - E. GETOPTIONS

  A 和 C 正确。open_toomany 和 noexist_directory 是在 dbms_lob 包中声明的异常。nopriv_dir 和 uninitialized_blob 都不是 dbms_lob 包的一部分。getoptions 是 dbms_lob 包中的函数。

- 14. 以下哪些是 Oracle Database 12c 数据库中的 LOB？（多选）
  - A. BLOB
  - B. CLOB
  - C. NCLOB
  - D. BFILE
  - E. 以上全部

  E 正确。BLOB、CLOB、NCLOB 和 BFILE 都是 Oracle Database 12c 数据库中的有效大对象。

- 15. 以下哪些是 Oracle Database 12c 中内部存储的 LOB？（多选）
  - A. BLOB
  - B. CLOB
  - C. NCLOB
  - D. BFILE
  - E. 以上全部

  A、B 和 C 正确。BLOB、CLOB 和 NCLOB 都是存储在 Oracle Database 12c 数据库内部的有效大对象。BFILE 仅在数据库中存储定位符和文件名；物理文件作为文件存储在数据库外部。

## 第 11 章

### 判断题：

- 1. 对象类型默认可实例化。

  正确。对象类型默认可实例化。必须提供可选的 NOT 来否定默认值。

- 2. 对象类型默认可扩展。

  正确。对象类型默认可扩展，必须提供可选的 NOT 来否定默认值。

- 3. this 关键字在对象体内引用对象类型的实例。

  错误。Oracle 对象体使用 SELF 来引用对象类型的当前实例。

- 4. 可以在同一对象类型中同时拥有 MAP 函数和 ORDER 函数。

  错误。Oracle 仅允许在同一对象类型中实现 MAP 函数或 ORDER 函数。ORDER 函数更像 OOPL 风格，也是首选方案。

- 5. 可以在同一对象类型中同时拥有 MAP 过程和 ORDER 过程。

  错误。Oracle 仅允许在同一对象类型中实现 MAP 函数或 ORDER 函数。不能在对象类型中实现 MAP 过程或 ORDER 过程。

- 6. CONSTRUCTOR 函数要求名称和数据类型与对象类型的属性相同。

  正确。Oracle CONSTRUCTOR 函数要求名称和数据类型与对象类型的属性相同。

- 7. Getter 始终应实现为 MEMBER 过程。

  错误。Getter 始终应实现为 MEMBER 函数。

- 8. Setter 始终应实现为 MEMBER 过程。

  正确。Setter 始终应实现为 MEMBER 过程。

- 9. UNDER 子句指定超类。

  错误。UNDER 子句指定子类、子类型或类型依赖项。

- 10. OVERRIDING 子句允许子类型覆盖 STATIC 函数或过程。

  错误。OVERRIDING 子句允许子类型覆盖 MEMBER 函数。

### 选择题：

- 11. 以下哪些是对象类型中的关键字？（多选）
  - A. MAP 关键字
  - B. OVERRIDE 关键字
  - C. OVERRIDING 关键字
  - D. NONSTATIC 关键字
  - E. MEMBER 关键字

  A 和 E 正确。对象类型可以有一个 MAP 函数，所有实例级函数和过程都是 MEMBER 方法。

- 12. 以下哪些是对象类型中有效的函数类型？（多选）
  - A. ORDER 函数
  - B. OVERRIDE 函数
  - C. MEMBER 函数
  - D. UNDER 函数
  - E. STATIC 函数

  A、C 和 E 正确。支持 ORDER、MEMBER 和 STATIC 函数。

- 13. 以下哪些是对象类型中有效的过程类型？（多选）
  - A. ORDER 过程
  - B. MAP 过程


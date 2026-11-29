

- c. msdb
- D. tempdb

### 问题 17

你会修改哪一行代码来更改 SQL Server 代理使用的数据库邮件配置文件？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 18

你想要配置特定处理器核心来处理磁盘输入/输出（I/O）操作。为了实现此目标，你会设置 sp_configure 存储过程的以下哪个配置选项？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 19

你正在配置一个将托管安全数据库的实例。你已经在多个数据库上启用了透明数据加密，并希望确保所有未来的数据库都启用此选项。为了实现此目标，你会发出以下哪个语句？

- A. ALTER DATABASE [tempdb] SET ENCRYPTION ON
- B. ALTER DATABASE [master] SET ENCRYPTION ON
- C. ALTER DATABASE [model] SET ENCRYPTION ON
- D. ALTER DATABASE [model] SET ENCRYPTION ON

### 问题 20

之前的数据库管理员将实例上的数据库配置为在最后一名用户关闭其连接时干净关闭。这导致新用户连接时出现性能问题。为了确保数据库在当前没有用户连接时仍保持联机，你会将以下哪个选项与 ALTER DATABASE 语句一起使用？

- A. ALLOW_SNAPSHOT_ISOLATION
- B. ENCRYPTION
- C. AUTO_SHRINK
- D. AUTO_CLOSE

## 答案

本部分包含本章中每个代码案例研究的问题答案。

### 案例研究 1

### 问题 1 正确答案：C

- A. 错误。在行 01 之前无需重新配置并重启 SQL Server 服务。在不重新配置并重启 SQL Server 服务的情况下无法执行的第一行是行 13。
- B. 错误。在发出 CREATE DATABASE 语句之前无需重新配置并重启 SQL Server 服务。
- C. 正确。必须在服务上启用 FILESTREAM，并且在行 13 之前必须重启服务。
- D. 错误。在配置 FILESTREAM 访问级别之前无需重新配置并重启服务。

### 问题 2 正确答案：C

- A. 错误。你不能使用 SQL Server Management Studio 在 SQL Server 服务上启用 FILESTREAM。你可以使用 SQL Server Management Studio 在实例上配置 FILESTREAM，如同在行 09 上所做的那样，但你还必须使用 SQL Server 配置管理器修改服务。
- B. 错误。你不能使用 SQL Server 安装中心在 SQL Server 服务上启用 FILESTREAM。
- C. 正确。你使用 SQL Server 配置管理器在 SQL Server 服务上启用 FILESTREAM。
- D. 错误。你不能使用 SQL Server 分析器在 SQL Server 服务上启用 FILESTREAM。

### 问题 3 正确答案：B

- A. 错误。此行代码将数据库配置为使用包含的身份验证，但未在实例级别启用包含的身份验证。
- B. 正确。sp_configure 'contained database authentication', 1; 语句允许实例支持使用包含的身份验证的数据库。
- C. 错误。行 20 允许在 Litware2012 数据库中使用文件表。
- D. 错误。行 32 创建使用包含的身份验证的用户，但未在实例级别启用此功能。

### 问题 4 正确答案：A

- A. 正确。你使用 BACKUP MASTER KEY 语句来备份数据库主密钥。
- B. 错误。你使用 ALTER MASTER KEY 语句来修改数据库主密钥。你不能使用此语句来备份数据库主密钥。
- C. 错误。你使用 DROP MASTER KEY 语句来删除现有的数据库主密钥。你不能使用此语句来备份数据库主密钥。
- D. 错误。你使用 CREATE MASTER KEY 语句来创建数据库主密钥。你不能使用此语句来备份数据库主密钥。

### 问题 5 正确答案：C

- A. 错误。行 35 涉及数据库主密钥，而非数据库加密密钥。
- B. 错误。行 37 涉及证书，而非数据库加密密钥。
- C. 正确。你会修改行 42，通过将算法从 AES_128 更改为 AES_256 来增加数据库加密密钥长度。
- D. 错误。行 46 在数据库上启用加密，但不允许你配置数据库密钥长度。

### 问题 6 正确答案：C

- A. 错误。128 位 AES 密钥的加密强度不如 256 位 AES 密钥。
- B. 错误。192 位 AES 密钥的加密强度不如 256 位 AES 密钥。
- C. 正确。256 位 AES 密钥将提供最强的数据库加密密钥。
- D. 错误。由 TRIPLE_DES_3KEY 算法生成的密钥不如由 AES_256 生成的密钥加密强度强。

### 问题 7 正确答案：D

- A. 错误。使用文件表必须启用 FILESTREAM。
- B. 错误。行 20 配置目录 FTBLE 以用于文件表操作。
- C. 错误。行 17 配置 FILESTREAM 文件以使用 FSTRM 目录。
- D. 正确。行 22 创建名为 DocStore 的文件表。

### 问题 8 正确答案：A

- A. 正确。更改此行代码以选择不同的目录来与文件表关联。
- B. 错误。此行创建名为 DocStore 的新文件表。
- C. 错误。此行将数据库配置为部分包含。
- D. 错误。此行配置用于 FILESTREAM 的目录，而不是与文件表关联的目录。

### 问题 9 正确答案：C

- A. 错误。行 24 允许数据库使用包含的数据库身份验证，但直到行 30 才将 Litware2012 数据库配置为支持包含的身份验证。
- B. 错误。此行在实例级别启用 FILESTREAM；它不启用包含的身份验证。
- C. 正确。行 30 将 Litware2012 数据库配置为支持包含的身份验证。
- D. 错误。行 35 创建数据库加密密钥；它不将数据库配置为支持包含的身份验证。

### 问题 10 正确答案：D

- A. 错误。此语句创建使用 SQL Server 身份验证而非数据库身份验证的包含用户。
- B. 错误。此语句创建登录名而非用户。
- C. 错误。此语句创建映射到登录名的普通非包含数据库用户。
- D. 正确。此语句创建映射到 contoso\contained_user_b Active Directory 帐户的包含用户。

### 问题 11 正确答案：A 和 D

- A. 正确。Tertiary 文件组在案例研究代码的行 5 上创建。
- B. 错误。案例研究代码中未创建名为 Secondary 的文件组。
- C. 错误。DocStore 是代码创建的表的名称，而不是代码创建的文件组。
- D. 正确。FileStreamFileGroup 文件组在案例研究代码的行 13 上创建。

### 问题 12 正确答案：A

- A. 正确。你使用带有 REMOVE FILE 选项的 ALTER DATABASE 语句来删除文件组中的任何文件，然后使用 REMOVE FILEGROUP 选项来删除文件组。
- B. 错误。你不能使用 ALTER SCHEMA 语句来删除文件组。
- C. 错误。你不能使用 DROP DATABASE 语句来删除文件组。
- D. 错误。你不能使用 DROP SCHEMA 语句来删除文件组。

### 问题 13 正确答案：A

- A. 正确。行 24 允许创建使用包含的身份验证的数据库。
- B. 错误。行 09 将实例配置为支持 FILESTREAM。
- C. 错误。行 30 将 Litware2012 数据库配置为支持包含的身份验证。行 24 在实例级别启用此功能。
- D. 错误。行 35 创建数据库加密密钥，这对于包含的身份验证不是必需的。

### 问题 14 正确答案：C 和 D

- A. 错误。无需创建新的数据库主密钥，因为实例上已存在一个。
- B. 错误。无需创建新的服务器证书，因为在执行案例研究代码后已存在一个。
- C. 正确。在为 Tails pinToys 数据库启用透明数据加密之前，你必须先创建数据库加密密钥。
- D. 正确。你必须使用 ALTER DATABASE ... SET ENCRYPTION ON 语句为 Tails pinToys 数据库启用透明数据加密。

### 问题 15 正确答案：A

- A. 正确。你使用 ALTER DATABASE [Litware2012] ADD FILE (NAME=[newfile.ndf], FILENAME=[c:\\DBFILES\\newfile.ndf]) TO FILEGROUP [Tertiary] 语句将文件添加到文件组。
- B. 错误。ALTER ENDPOINT 语句允许你修改终结点的属性。你不能使用此语句将文件添加到文件组。
- C. 错误。ALTER SCHEMA 语句允许你更改架构的属性。你不能使用此语句将文件添加到文件组。
- D. 错误。ALTER TABLE 语句允许你更改表的属性。你不能使用此语句将文件添加到文件组。

### 问题 16 正确答案：B

- A. 错误。此语句与包含的数据库身份验证相关，与 FILESTREAM 无关。
- B. 正确。在配置单个数据库以使用 FILESTREAM 之前，你必须在实例级别和 SQL Server 服务级别启用 FILESTREAM 访问。
- C. 错误。此语句将特定数据库配置为包含的身份验证，与 FILESTREAM 无关。
- D. 错误。此语句创建数据库加密密钥，与 FILESTREAM 无关。




- D. 错误。ALTER SERVER ROLE 语句允许你修改服务器角色的成员身份。你不能使用此语句修改数据库级角色的成员身份。

### QUESTION 14 Correct Answer: C
- A. 错误。你使用 CREATE ROLE 语句创建新的数据库角色。你不能使用此语句修改现有服务器级角色的成员身份。
- B. 错误。你使用 ALTER SERVER ROLE 语句修改数据库角色的成员身份。你不能使用此语句修改现有服务器级角色的成员身份。
- C. 正确。你使用 ALTER SERVER ROLE 语句修改现有服务器级角色的成员身份。
- D. 错误。你使用 CREATE SERVER ROLE 语句创建新的服务器级角色。你不能使用此语句修改现有服务器级角色的成员身份。

### QUESTION 15 Correct Answers: A and B
- A. 正确。你可以将灵活数据库角色添加到另一个灵活数据库角色。
- B. 正确。你可以将灵活数据库角色添加到另一个灵活数据库角色。
- C. 错误。AdventureWorks2012 数据库中没有用户映射到 contoso\Account_Two 登录名。
- D. 错误。AdventureWorks2012 数据库中没有用户映射到 sql_user_a 登录名。

### QUESTION 16 Correct Answers: A and C
- A. 正确。你可以将服务器登录名添加到数据库级角色。
- B. 错误。你不能将数据库级角色添加到服务器级角色。
- C. 正确。你可以将服务器登录名添加到数据库级角色。
- D. 错误。你不能将数据库级角色添加到服务器级角色。

### QUESTION 17 Correct Answer: B
- A. 错误。使用 ALTER SERVER ROLE 语句修改服务器角色的成员身份。
- B. 正确。使用 GRANT ALTER ANY LOGIN TO Modify_Databases 语句将此权限授予此服务器级角色。
- C. 错误。DENY 语句阻止使用特定权限。你必须使用 GRANT 语句。
- D. 错误。REVOKE 语句撤销现有权限。你必须使用 GRANT 语句。

### QUESTION 18 Correct Answer: D
- A. 错误。你使用 ALTER ROLE 语句修改角色的成员身份。你不能使用此语句撤销已分配的权限。
- B. 错误。你不能使用 GRANT 权限来撤销已分配的权限。
- C. 错误。你不能使用 DENY 语句来撤销已分配的权限。
- D. 正确。你使用 REVOKE 语句撤销已分配的权限。

### QUESTION 19 Correct Answer: B
- A. 错误。执行 GRANT ALTER ANY CREDENTIAL 语句允许你修改凭据而非登录名。
- B. 正确。执行 GRANT ALTER ANY LOGIN 语句允许此角色的成员解锁被锁定的 SQL Server 登录名。
- C. 错误。执行 GRANT ALTER ANY LOGIN TO Role_Beta 语句允许该角色的成员解锁被锁定的 SQL Server 登录名。DENY ALTER ANY CREDENTIAL 语句阻止修改凭据。
- D. 错误。执行 GRANT ALTER ANY LOGIN TO Role_Beta 语句允许该角色的成员解锁被锁定的 SQL Server 登录名。REVOKE ALTER ANY CREDENTIAL 语句撤销修改凭据的能力。

### QUESTION 20 Correct Answer: B
- A. 错误。ALTER 权限允许在可保护对象中修改数据。
- B. 正确。SELECT 权限允许在可保护对象（在此例中为表）上读取数据但不允许修改数据，该权限应用于该对象。
- C. 错误。INSERT 权限允许将数据插入可保护对象。
- D. 错误。DELETE 权限允许删除可保护对象。

## Case Study 3

### QUESTION 1 Correct Answer: B
- A. 错误。第 04 行配置队列延迟。这是在必须处理审核操作之前可以经过的最大时间（以毫秒为单位）。
- B. 正确。第 02 行指定审核事件写入的位置。如果你希望将事件写入安全日志，则会修改此行。
- C. 错误。第 05 行确定如果无法写入审核事件，数据库引擎实例会发生什么情况。
- D. 错误。第 01 行指定服务器审核的名称。

### QUESTION 2 Correct Answers: A and C
- A. 正确。如果安全日志用作 SQL Server 审核事件的目标，则必须将服务帐户添加到生成安全审核策略。
- B. 错误。使用 SQL Server 审核时，无需配置审核特权使用策略。
- C. 正确。配置 SQL Server 审核时，必须配置此策略。
- D. 错误。服务帐户不需要管理此日志；它只需要能够向此日志写入事件。你不需要将服务帐户添加到此策略。

### QUESTION 3 Correct Answer: B
- A. 错误。ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] 语句配置实例级别审核更改的审核。
- B. 正确。ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] 语句配置实例级别备份和还原操作的审核。
- C. 错误。ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] 语句配置实例级别备份和还原操作的审核。
- D. 错误。ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] 语句配置数据库级别审核更改的审核。

### QUESTION 4 Correct Answer: B
- A. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 正确。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。
- C. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库注销组审核操作类型。此审核操作组记录包含数据库用户的注销。
- D. 错误。此语句从 DATABASE_SPEC 审核规范中删除成功数据库身份验证组审核操作类型。此审核操作组记录包含数据库用户的成功登录。

### QUESTION 5 Correct Answer: A
- A. 正确。第 04 行配置队列延迟。这是在必须处理审核操作之前可以经过的最大时间（以毫秒为单位）。修改此行以实现你的目标。
- B. 错误。第 02 行指定审核事件写入的位置。如果你希望将事件写入安全日志，则会修改此行。
- C. 错误。第 05 行确定如果无法写入审核事件，数据库引擎实例会发生什么情况。
- D. 错误。第 01 行指定服务器审核的名称。

### QUESTION 6 Correct Answer: A
- A. 正确。案例研究代码未指定用于创建数据库审核规范的数据库。这意味着数据库审核规范将在 master 数据库中创建。
- B. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范未在 model 数据库中创建。
- C. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范未在 msdb 数据库中创建。
- D. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范未在 tempdb 数据库中创建。

### QUESTION 7 Correct Answer: D
- A. 错误。此语句配置实例级别审核更改的审核。
- B. 错误。此语句配置实例级别备份和还原操作的审核。
- C. 错误。此语句配置数据库级别备份和还原操作的审核。
- D. 正确。此语句配置数据库级别审核更改的审核。

### QUESTION 8 Correct Answer: C
- A. 错误。审核 FAILED_DATABASE_AUTHENTICATION_GROUP 操作组意味着记录失败的包含数据库用户登录。
- B. 错误。审核 DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库对象所有权的更改。
- C. 正确。审核 DBCC_GROUP 操作组意味着记录 DBCC 命令的使用。
- D. 错误。审核 DATABASE_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库所有权的更改。

### QUESTION 9 Correct Answer: C
- A. 错误。此语句从 INSTANCE_SPECIFIC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 错误。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。




```
24  -- Define published function and procedure.
25  FUNCTION get RETURN VARCHAR2 IS
26  BEGIN
27      RETURN variable;
28  END get;
29
30  PROCEDURE set (value VARCHAR2) IS
31  BEGIN
32      IF NOT locked THEN
33          variable := value;
34          dbms_output.put_line('The new value until release is '||'['||get||'].');
35      END IF;
36  END set;
37
38  /
```

关键操作发生在 set 过程。它锁定包以进行更改，更改共享变量，获取共享变量的临时值（也称为 *传递值*）的副本，并解锁包。解锁过程重置控制键并重置共享包变量。

您可以先创建会话或绑定变量来测试此功能：

```
SQL> VARIABLE current_content VARCHAR2(20)
```

设置绑定变量后，您调用函数并将值返回到绑定变量中。SELECT 语句可让您查看初始包值，如下所示：

```
SQL> CALL components.get() INTO :current_content;
SQL> SELECT :current_content AS contents FROM dual;
```

它返回以下内容：

```
CONTENTS
----------
Initial Value
```

当您调用 set 过程时，临时值会打印到控制台。至少，在您先启用 SERVEROUTPUT 时会打印。

```
SQL> SET SERVEROUTPUT ON SIZE UNLIMITED
SQL> EXECUTE components.set('New Value');
```

输出应如下所示：

```
The new value until release is [New Value].
```

随后对 get 函数的调用将返回包变量的原始值。components 包为共享包变量实现了 Singleton 模式。

locked 函数和 unlock 过程确保包状态始终相同。

您可以调用 set 过程来更改变量，然后通过调用 get 函数查看更改。当包是可串行重用时，这不可能。当包被声明为可串行重用时，在 set 函数内部对 get 函数的调用始终会获取包的新副本。

components 包展示了在调用之间管理共享包变量的一种方法。在此示例中，共享包变量的行为类似于用户定义对象中的实例变量。如前所述，第 11 章介绍了用户定义对象。显然，共享变量并保证下次调用包时找到相同的初始值需要大量工作。

您可以在 components 包体的底部添加以下内容，以添加包级日志过程并使其成为自治过程：

```
37 PROCEDURE log (value VARCHAR2) IS
38 PRAGMA AUTONOMOUS_TRANSACTION; -- Set autonomous behavior.
39 BEGIN
40 /* Write the value in the log. */
41 INSERT INTO logger VALUES (value);
42 /* Commit the record in the autonomous session. */
43 COMMIT;
44 END;
45 END components;
```

第 38 行将 components 包的 log 过程指定为自治事务。这意味着其状态在包的其余部分之外。在向 logger 表写入后，自治 log 过程必须在第 43 行提交其工作，因为其事务范围在对 components 包的任何其他调用之外。

除了向您展示如何实现 Singleton 模式外，此代码还演示了如何通过已发布组件调用包级组件。它还向您展示了如何在包中实现自治过程。包级组件是隐藏的包级组件。

## 复习部分

- 包体实现公共函数和过程。
- 包体不能设置 AUTHID 和 ACCESSIBLE BY 子句，这些子句仅在包规范中设置。
- 私有函数和过程仅可通过外部调用者的公共函数和过程，或通过其他包函数和过程访问。
- 公共和私有包变量在包保留在 SGA 中时维护状态。
- 公共和私有函数和过程可以指定在本地会话、默认会话或单独会话中运行。您必须添加 AUTONOMOUS_TRANSACTION 预编译器指令，以使包中的函数或过程在单独会话中运行。
- 您可以将包实现为 Singleton 设计模式，但最好使用对象类型，因为这确实是 ORDBMS 数据库中对象类型的目的。
- 受保护变量在包级别声明，私有变量作为单个函数和过程中的局部变量声明。
- 可串行重用的包不能从 SELECT 语句调用。

### 定义者权限与调用者权限机制

早期的引用已涉及定义者权限和调用者权限的概念。这些是操作模型。存储程序的默认操作模型是定义者权限。定义者权限程序作用于在同一架构中声明的目录对象。它们以架构拥有者的所有权限执行。

定义者权限模型并不规定所有声明的目录对象必须由与包所有者相同的架构拥有。如果其他用户已授予其目录对象的权限，同义词可以指向由其他用户拥有的目录对象。目录对象可以是函数、包、过程、物化视图、序列、表或视图。图 9-2 显示了定义者权限模型的可视化表示，其中所有目录对象均由同一用户拥有。

架构是存储程序的容器。架构通过权限授予对存储程序（或黑盒）的访问。外部用户可以创建同义词以简化对外部程序的调用语句。仅当权限、存储程序和目录对象在拥有架构中有效时，同义词才会转换（解析）。同义词和权限的组合允许外部用户带输入调用程序，并从另一架构中的存储程序检索输出。

当您希望部署一组作用于本地目录对象的存储程序时，定义者权限模型非常理想。或者，当您希望将所有访问集中在单一架构中时，它也适用。集中式访问模型稍微复杂一些，因为访问架构可能包含指向其他架构中存储程序的同义词。存储程序反过来对其自身架构中的目录对象具有定义者权限。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_409_0.png)

图 9-2. 带有本地目录对象的定义者权限操作模型

### 权限和同义词

假设您有一个名为 manage_items 的包，在您的 video PDB 架构中声明并实现为定义者权限程序。您想创建一个名为 purchasing 的第二个架构，并允许 purchasing 用户访问 manage_items 包。要使对 manage_items 包的访问无缝，需要执行两个步骤。

第一步要求您以 video_user 身份连接，并将 manage_items 包的 EXECUTE 权限授予新的 purchasing 架构。以下命令授予该权限：

```
GRANT EXECUTE ON manage_items TO purchasing;
```

授予包的 EXECUTE 权限后，purchasing 用户可以访问该包。但是，purchasing 用户必须在前面加上 video 架构名称和组件选择器才能查看该包，如下所示：

```
SQL> DESCRIBE video.manage_items
```

**提示**
当通过角色授予权限时，您的权限有限。当权限不是显式权限时，包含 SQL 语句的函数和过程可能在运行时失败。

您可以通过在 purchasing 架构中创建 SYNONYM 来省略架构名称和组件选择器。SYNONYM 将别名转换为完全限定的引用，例如 video.manage_items。您使用与包相同的名称创建同义词，如下所示：

```
CREATE SYNONYM manage_items FOR video.manage_items;
```

创建同义词后，您可以使用 SYNONYM 来描述包。这使您可以省略在包或任何其他目录对象前加上架构名称和组件选择器。您可以通过将架构名称替换为 PUBLIC 来将 EXECUTE 权限授予所有其他用户。以下命令授予所有其他数据库用户权限：

```
GRANT EXECUTE ON manage_items TO PUBLIC;
```

权限和同义词是强大的工具。您可以在 USER_TAB_PRIVS 管理视图中找到 GRANT 定义。SYNONYM 值在 USER_SYNONYMS 视图中。


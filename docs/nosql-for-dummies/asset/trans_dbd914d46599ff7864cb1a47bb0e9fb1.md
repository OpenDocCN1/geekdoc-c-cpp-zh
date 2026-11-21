

用户在单次操作中的角色分配。使用基于角色的访问控制（RBAC）对于长期维护安全权限要容易得多。

观察数据库如何处理权限和角色继承。考虑保险公司中的核保人，可能有实习核保人、初级核保人和高级核保人，每个人对不同类型信息的访问权限逐级增加。

你可以将分配给实习核保人的权限分配给初级核保人，再加上一些额外权限。然后你可以将所有初级核保人的权限分配给高级核保人，再加上一些额外权限。不过，如果你想给所有这些角色添加额外权限，就需要做三次相同的更改。

如果你有五个角色级别，那就是五个副本。此外，每个系统都会有大量这样的角色。就我个人而言，我实在太懒了，不愿一遍又一遍地执行同样的琐碎任务。此外，这浪费了员工的时间和组织的资金。

有一个更好的方法：角色继承。

有些系统包含角色继承。在这种情况下，JuniorUnderwriter 角色继承自 TraineeUnderwriter 角色，SeniorUnderwriter 角色继承自 JuniorUnderwriter 角色。现在，要给所有角色添加权限，你只需将其添加到 TraineeUnderwriter 角色（继承的最低级别），所有角色都将继承该权限。角色继承更易于理解和维护。

角色权限逻辑通常使用 OR 逻辑实现。也就是说，如果你将三个角色——RoleA、RoleB 和 RoleC——分配给具有读取权限的记录，则用户拥有 RoleA 或 RoleB 或 RoleC 时即拥有此权限。如果你没有向记录分配角色读取权限，那么没有用户对该记录具有读取权限（当然，继承除外）。

## 机密隔离安全

对于绝大多数系统，OR 逻辑足够了。但是，有些情况下你希望使用 AND 逻辑。换句话说，用户必须同时拥有 TopSecret、OperationBuyANoSQLDatabase 和 UKManagement 角色，才能读取特定文档。

此功能被称为机密隔离安全（MarkLogic Server）或单元级安全（Apache Accumulo）。

在政府系统中，你可能有多个隔离区。示例包括分类、国籍、操作和组织单元。

每个隔离区都有多个角色。例如，分类可能有 *非密*、*机密*、*秘密* 和 *绝密* 角色与此隔离区关联。

如果记录要求一个或多个属于某个隔离区的角色对记录拥有权限，则该记录是隔离的。一条记录可能将 TopSecret:Read 分配给其权限。另一条记录可能只有 British:Read 分配给它。不过，第三条记录可能同时要求 TopSecret:Read 和 British:Read。

机密隔离安全与普通 RBAC 权限不同之处在于，你必须同时拥有 TopSecret 和 British 角色才能获得读取权限（AND 逻辑）。普通 RBAC 只需要其中一个角色（OR 逻辑）。

虽然机密隔离安全听起来像是一个非常有用的功能，并且对于军事系统可能至关重要，但许多系统在实现时并不需要此功能。

## 基于属性的访问控制（ABAC）

一个有用的安全模式是根据记录中的数据应用权限，而不是单独为记录分配权限。这可以基于元数据、单个列（Bigtable 克隆）或元素（聚合 NoSQL 数据库）的值。

一个很好的例子是文档中提到了客户姓名。你可能希望限制访问所有提及该客户的文档，仅允许那些有权访问该客户信息的人。你可以通过处理文档中的数据，并根据该数据的值应用相关安全权限，来限制对这些文档的访问。

没有 NoSQL 数据库开箱即用提供此功能。这是因为权限必须在应用程序保存数据后、但在其他应用程序或用户可以检索数据之前分配给记录。因此，此权限分配必须在事务边界内进行。

此外，很少有 NoSQL 数据库支持符合 ACID 的事务（例如 MarkLogic、FoundationDB 和 Neo4j 就支持）。你可以在第 4 章和第 21 章中找到符合 ACID 的 NoSQL 数据库示例，我将在其中更广泛地讨论 ACID 合规性。

如果数据库不支持基于文档中数据开箱即用分配权限，但支持 ACID 事务和预提交触发器，那么可以采用简单的变通方法。

通常很容易编写一个触发器，用于检查记录中是否存在某个值，并根据其值修改权限。只要数据库支持在提交过程中（而非提交后）执行此操作，你就知道可以使用简单的预提交触发器来保障数据安全。

例如，MarkLogic Server 支持完全可串行化的 ACID 事务和预提交触发器。以下是我希望支持基于属性的访问控制的一个简单 XML 文档：

```
<MeetingReport>
  <SalesPerson>jbloggs</SalesPerson>
  <Customer>ACME Corp</Customer>
  <Notes>Lorem Ipsum Dolor Sit Amet ...</Notes>
</MeetingReport>
```

MarkLogic Server 的触发器使用 W3C XQuery 语言。以下 XQuery 示例是一个简单的触发器，安装在 MarkLogic 中后，它会分配读取和写入权限：

```
xquery version "1.0-ml";
import module namespace
  tgr = "http://marklogic.com/xdmp/triggers"
  at "/MarkLogic/triggers.xqy";
declare variable $tgr:uri as xs:string external;
declare variable $tgr:trigger as node() external;
if ("ACME" = fn:doc($tgr:uri)//MeetingReport/Customer)
then
  xdmp:document-set-permissions($tgr:uri,
    xdmp:permission("seniorsales","update"),
    xdmp:permission("sales","read")
  )
else ()
```

将触发器安装在 MarkLogic Server 模块数据库中的文件 setperms.xqy 后，在 MarkLogic 的 Web 编码应用程序 Query Console 中执行以下代码以启用触发器。在默认的 MarkLogic Server 安装中，你可以在 URL http://localhost:8000/qconsole 处找到 Query Console。

以下是使用 Query Console 安装触发器的代码示例：

```
xquery version "1.0-ml";
import module namespace
  tgr="http://marklogic.com/xdmp/triggers"
  at "/MarkLogic/triggers.xqy";
tgr:create-trigger("setperms",
  "Get Sales Doc Permissions",
    tgr:trigger-data-event(
    tgr:collection-scope("meetingreports"),
    tgr:document-content("modify"),
    tgr:pre-commit({
    , tgr:trigger-module(
    xdmp:database("Modules"), "/triggers/",
    "setperms.xqy"
    , fn:true()
    },
    xdmp.default-permissions(),
    fn:false()
    }
}
```

## 身份和访问管理（IdAM）

授权用户访问信息或数据库功能是一回事，但在这样做之前，你必须确保系统“知道”用户就是她所说的那个人。这就是身份验证的作用。身份验证可以在特定数据库中进行，也可以委托给外部服务——因此有了身份和访问管理（IdAM）这一术语。

当关系型数据库推出时，身份验证方面只有少数标准——这就是为什么大多数关系型数据库至今仍使用内部数据库用户名和密码的原因。大多数 NoSQL 数据库也采用这种方法，只有少数支持外部身份验证标准。

最常见的现代标准是轻量级目录访问协议（LDAP）。有趣的是，大多数 LDAP 系统都是构建在存储系统信息的关系型数据库之上的！

NoSQL 数据库是现代发明。它们出现在现有身份验证和授权机制及标准已经存在的时代，因此许多 NoSQL 数据库都有某种方式与它们集成。

不过，从哪里开始呢？你是将 NoSQL 数据库与单个 IdAM 产品集成，还是尝试编写大量（可能未使用的）安全集成，并冒着做得很差的风险？期望 NoSQL 数据库在这方面走在前面很诱人——但让我们现实一点。没有任何软件开发人员可能支持所有不同的安全系统。

相反，每个 NoSQL 数据库都有自己的内部身份验证方案，并且通常支持插入你自己的自定义提供程序。NoSQL 数据库提供插件机制作为第一步，然后再使用此机制来实现特定标准。

虽然从勾选框练习的角度来看，缺乏安全系统集成是一个弱点，但提供插件机制实际上允许


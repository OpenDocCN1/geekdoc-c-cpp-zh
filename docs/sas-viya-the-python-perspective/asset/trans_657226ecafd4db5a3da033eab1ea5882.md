

NOTE: loadDataSource - 加载一个或多个数据源接口
NOTE: update - 更新表中的行

打印的注释描述了所有 CAS 操作集及其中的操作。help 操作还将操作集和操作信息作为返回值返回。所有操作的返回值均为 CASResults 对象，它是 Python collections.OrderedDict 类的子类。要查看所有键的列表，请使用 keys 方法，就像使用任何 Python 字典一样。在此情况下，键对应 CAS 操作集的名称。

```
In [4]: list(out.keys())
Out[4]:
['accessControl',
 'builtins',
 'configuration',
 'dataPreprocess',
 'dataStep',
 'percentile',
 'search',
 'session',
 'sessionProp',
 'simple',
 'table']
```

打印返回值的内容会将所有顶级键显示为各个部分。在 help 操作的情况下，每个操作集的信息以各部分中的表格形式返回。这些表格作为 Pandas DataFrames 存储在字典中。

```
In [5]: out
Out[5]:
[accessControl]
```

| | 名称 | 描述 |
|---|---|---|
| 0 | assumeRole | 假设一个角色 |
| 1 | dropRole | 放弃一个角色 |
| 2 | showRolesIn | 显示当前活动的角色 |
| 3 | showRolesAllowed | 显示用户所属的角色 |
| 4 | isInRole | 显示是否已假设角色 |
| 5 | isAuthorized | 显示访问是否已获授权 |
| 6 | isAuthorizedActions | 显示访问是否已获授权 t... |
| 7 | isAuthorizedTables | 显示访问是否已获授权 t... |
| 8 | isAuthorizedColumns | 显示访问是否已获授权 t... |
| 9 | listAllPrincipals | 列出具有 expli... 的所有主体 |
| 10 | whatIsEffective | 列出有效访问权限和说明... |
| 11 | listAcsData | 列出 caslibs、t... 的访问控制 |
| 12 | listAcsActionSet | 列出操作 ... 的访问控制 |
| 13 | repAllAcsCaslib | 替换 c... 的所有访问控制 |
| 14 | repAllAcsTable | 替换 t... 的所有访问控制 |
| 15 | repAllAcsColumn | 替换 c... 的所有访问控制 |
| 16 | repAllAcsActionSet | 替换 ... 的所有访问控制 |
| 17 | repAllAcsAction | 替换 ... 的所有访问控制 |
| 18 | updSomeAcsCaslib | 添加、删除和修改一些 acc... |
| 19 | updSomeAcsTable | 添加、删除和修改一些 acc... |

... 已截断 ...

+ 已用时间: 0.0034s, 用户: 0.003s, 内存: 0.164mb

由于输出基于字典对象，您也可以单独访问每个键。

```
In [6]: out['builtins']
Out[6]:
```

| | 名称 | 描述 |
|---|---|---|
| 0 | addNode | 将计算机添加到 |
| 1 | removeNode | 从...删除一台或多台计算机 |
| 2 | help | 显示操作的参数 |
| 3 | listNodes | 显示...使用的主机名 |
| 4 | loadActionSet | 加载要在此...中使用的操作集 |
| 5 | installActionSet | 在新会话中加载操作集 |
| 6 | log | 显示和修改日志记录 |
| 7 | queryActionSet | 显示操作集是否... |
| 8 | queryName | 检查名称是否为操作 |
| 9 | reflect | 显示详细参数 |
| 10 | serverStatus | 显示...的状态 |
| 11 | about | 显示...的状态 |
| 12 | shutdown | 关闭... |
| 13 | userInfo | 显示您的用户信息 |
| 14 | actionSetInfo | 显示来自...的生成信息 |
| 15 | history | 显示在...中运行的操作 |
| 16 | casCommon | 提供常见...的参数 |
| 17 | ping | 向...发送单个请求 |
| 18 | echo | 将提供的参数打印到 |
| 19 | modifyQueue | 修改操作响应队列 |
| 20 | getLicenseInfo | 显示...的许可证信息 |

```
...
21 refreshLicense Refresh SAS license information
from...
22 httpAddress Shows the HTTP address for the
serve...
```

键通常为字母数字，因此扩展了 CASResults 对象，使您也可以将键作为属性来访问。这只是让您的代码更简洁一些。但是，您应该注意，如果结果键与 Python 字典方法同名，则字典方法优先。在以下代码中，我们再次访问 builtins 键，但这次将其作为属性来访问。

```
In [7]: out.builtins
Out[7]:
                   name                   description
0   addNode        Adds a machine to the
server
1   removeNode     Remove one or more machines from
the...
2   help           Shows the parameters for an action
o...
3   listNodes      Shows the host names used by the
server
4   loadActionSet  Loads an action set for use in this
...
5   installActionSet Loads an action set in new sessions
...
6   log            Shows and modifies logging
levels
7   queryActionSet Shows whether an action set is
loaded
8   queryName      Checks whether a name is an action
o...
9   reflect        Shows detailed parameter
information...
10  serverStatus   Shows the status of the
server
11  about          Shows the status of the
server
12  shutdown       Shuts down the
server
13  userInfo       Shows the user information for your
```

| 14 | actionSetInfo | 显示来自 loa... 的生成信息 |
| 15 | history | 显示在 t... 中运行的操作 |
| 16 | casCommon | 提供常见 ... 的参数 |
| 17 | ping | 向 server... 发送单个请求 |
| 18 | echo | 将提供的参数打印到 th... |
| 19 | modifyQueue | 修改操作响应队列 s... |
| 20 | getLicenseInfo | 显示 .. 的许可证信息 |
| 21 | refreshLicense | 从...刷新 SAS 许可证信息 |
| 22 | httpAddress | 显示 serve... 的 HTTP 地址 |

## 运行 CAS 操作

与 help 操作一样，所有操作集和操作均可作为 CAS 连接对象上的属性和方法使用。例如，userInfo 操作的调用方式如下。

```
In [8]: conn.userinfo()
Out[8]:
[userInfo]
{'anonymous': False,
 'groups': ['users'],
 'hostAccount': True,
 'providedName': 'username',
 'providerName': 'Active Directory',
 'uniqueId': 'username',
 'userId': 'username'}
+ Elapsed: 0.000291s, mem: 0.0826mb
```

此次结果是一个 CASResults 对象，其内容是一个位于单个键 (userInfo) 下的字典，其中包含有关您用户帐户的信息。虽然所有操作都返回 CASResults 对象，但该对象中包含哪些键和值没有严格规则。返回值由操作决定，并随所返回信息的类型而有所不同。分析操作通常返回一个或多个 DataFrames。如果您未使用 IPython 自动格式化结果，可以将结果转换为字典，然后使用 pprint 打印，以获得更友好的表示形式。

```
In [9]: from pprint import pprint
In [10]: pprint(dict(conn.userinfo()))
{'userInfo': {'anonymous': False,
              'groups': ['users'],
              'hostAccount': True,
              'providedName': 'username',
              'providerName': 'Active Directory',
              'uniqueId': 'username',
              'userId': 'username'}}
```

在调用 help 和 userinfo 操作时，我们实际上使用了快捷方式。在某些情况下，您可能需要指定操作的完全限定名称，其中包括操作集名称。如果两个操作集具有同名操作，或者操作名称与 CAS 对象上的现有方法或属性名称冲突，则可能发生这种情况。userinfo 操作包含在 builtins 操作集中。要使用完全限定名称调用它，请在 CAS 对象上使用 builtins.userinfo 而不是 userinfo。此调用中的 builtins 级别对应于包含 builtins 操作集中所有操作的 CASActionSet 对象。

```
In [11]: conn.builtins.userinfo()
```

前面的代码为您提供了与前一个示例相同的结果。

## 加载数据

将数据加载到 CAS 服务器的最简单方法是使用 CAS 连接对象上的 upload 方法。该方法使用文件路径或 URL，指向各种可能格式的文件，包括 CSV、Excel 和 SAS 数据集。您还可以将 Pandas DataFrame 对象传递给 upload 方法，以将该 DataFrame 中的数据上传到 CAS 表。我们在以下数据加载示例中使用经典的 Iris 数据集。

```
In [12]: out =
conn.upload('https://raw.githubusercontent.com/' +


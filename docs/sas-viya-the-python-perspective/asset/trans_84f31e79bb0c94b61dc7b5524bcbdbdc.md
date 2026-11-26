

| Action | Description |
|---|---|
| builtins.reflect | 显示操作或操作集中所有操作的详细参数信息 |
| builtins.refreshlicense | 从文件刷新 SAS 许可证信息 |
| builtins.refreshtoken | 刷新此会话的身份验证令牌 |
| builtins.removenode | 从服务器中移除一台或多台机器 |
| builtins.serverstatus | 显示服务器的状态 |
| builtins.setlicenseinfo | 设置 SAS 产品的许可证信息 |
| builtins.shutdown | 关闭服务器 |
| builtins.userinfo | 显示您连接的用户信息 |

每次将操作集加载到服务器时，有关操作集及其操作的信息都会反射回 SWAT。SWAT 随后会在 CAS 对象上创建映射到新操作集和操作的属性，包括所有文档和帮助系统挂钩。其优势在于，Python 客户端中关于操作的文档永远不会过时。

除了文档之外，由于操作集和操作显示为 CAS 对象上的属性，您还可以使用制表符补全来显示操作集中包含的内容。

```
In [11]: conn.builtins.<tab>
conn.builtins.about                     conn.builtins.loadactionset
conn.builtins.actionsetinfo             conn.builtins.log
conn.builtins.addnode                   conn.builtins.modifyqueue
conn.builtins.cascommon                 conn.builtins.ping
conn.builtins.echo                      conn.builtins.queryactionset
conn.builtins.getgroups                 conn.builtins.queryname
conn.builtins.getlicenseinfo            conn.builtins.reflect
conn.builtins.getusers   conn.builtins.refreshlicense
conn.builtins.help   conn.builtins.refreshtoken
conn.builtins.history   conn.builtins.removenode
conn.builtins.httpaddress   conn.builtins.serverstatus
conn.builtins.installactionset   conn.builtins.setlicenseinfo
conn.builtins.listactions   conn.builtins.shutdown
conn.builtins.listnodes   conn.builtins.userinfo
```

现在我们已经了解了如何查询服务器中可用的操作集和操作，并且知道如何获取操作的帮助，可以继续学习一些更高级的操作调用了。

## 指定操作参数

我们已经在 help 操作中见过一些操作参数的使用（action、actionset 和 verbose）。当 CAS 操作添加到 CAS 对象时，所有操作参数都会映射到 Python 关键字参数。让我们查看 help 的函数签名，以了解支持的操作参数。

```
In [12]: conn.help?
Type:      builtins.Help
String form:   ?.builtins.Help()
File:      swat/cas/actions.py
Definition:  ?.help(_self_, action=None,
                   actionset=None,
                   verbose=True, **kwargs)
... truncated ...
```

您可以看到有一个位置参数 (_self_)。它只是 help 被调用的 Python 对象。其余参数是关键字参数，会被转换为操作参数并传递给操作。**kwargs 参数在操作中始终指定。它允许使用用于调试和系统用途的额外参数。现在让我们查看参数的描述（以下输出是从前面的 help? 调用继续的）。

```
Docstring:
Shows the parameters for an action or lists all available
actions

Parameters
----------

action : string, optional
specifies the name of the action for which you want help. The name can be in the form 'actionSetName.actionName' or just 'actionName'.

actionset : string, optional specifies the name of the action set for which you want help. This parameter is ignored if the action parameter is specified.

verbose : boolean, optional when set to True, provides more detail for each parameter. Default: True
```

您可以看到 action 和 actionset 被声明为字符串，而 verbose 被声明为布尔值。操作参数可以采用多种类型的值。下表显示了支持的类型：

| CAS 类型 | Python 类型 | 说明 |
|---|---|---|
| Boolean | bool | 指示 true 或 false 的值。应始终使用 Python 的 True 或 False 值来指定。 |
| double | float swat.float64 | 64 位浮点数 |
| int32 | int swat.int32 | 32 位整数 |
| int64 | long (Python 2) int (Python 3) swat.int64 | 64 位整数 |
| string | Unicode (Python 2) str (Python 3) | 字符内容。请注意，如果将字节字符串作为参数传递，SWAT 会尝试使用默认编码将其转换为 Unicode。 |
| value | list or dict | 项目集合。Python 列表将变为索引 CAS 值列表。Python 字典将变为键控 CAS 值列表。 |

练习更复杂参数的最简单方法是使用 echo 操作。该操作只是打印操作调用中指定的所有参数的值。以下代码演示了带有前表中所有参数类型的 echo 操作。

```
In [13]: out = conn.echo(
    ...:     boolean_true = True,
    ...:     boolean_false = False,
    ...:     double = 3.14159,
    ...:     int32 = 1776,
    ...:     int64 = 2**60,
    ...:     string = u'I like snowmen!
\u2603',
    ...:     list = [u'item1', u'item2',
u'item3'],
    ...:     dict = {'key1': 'value1',
    ...:           'key2': 'value2',
    ...:           'key3': 3}
    ...: )
```

```
NOTE: builtins.echo called with 8 parameters.
NOTE:     parameter 1: int32 = 1776
NOTE:     parameter 2: boolean_false = false
NOTE:     parameter 3: list = {'item1', 'item2', 'item3'}
NOTE:     parameter 4: boolean_true = true
NOTE:     parameter 5: int64 = 1152921504606846976
NOTE:     parameter 6: double = 3.14159
NOTE:     parameter 7: string = 'I like snowmen! '
NOTE:     parameter 8: dict = {'key1' = 'value1', key3 = 3,
key2 = 'value2'}
```

您可能会注意到，参数的打印顺序与 echo 调用中指定的顺序不同。这仅仅是因为 Python 中的关键字参数存储在字典中，而字典不会按指定顺序保留键。

您还可能会注意到，打印的语法不是 Python 语法。它是一种更类似于 Lua 编程语言的伪代码语法。Lua 也用于 CAS 的其他部分（例如 history 操作），因此从 CAS 打印的大多数类代码对象都是 Lua 或类似 Lua 的语法。然而，就参数数据结构而言，这两种语言的语法足够相似，可以轻松看出从一种到另一种的映射。最大的区别在于值列表参数。打印输出中的索引列表使用花括号，而 Python 使用方括号。另外，在键控列表中，Python 的键必须加引号，并且键与值之间使用的分隔符是冒号 (:) 而不是等号 (=)。

参数结构的复杂性是无限的。列表可以嵌套在字典中，字典可以嵌套在列表中。以下是 echo 中嵌套结构的演示：

```
In [14]: out = conn.echo(
    ...:     list = ['item1',
    ...:             'item2',
    ...:             {
    ...:                 'key1': 'value1',
    ...:                 'key2': {
    ...:                     'value2': [0, 1,
    1, 2, 3]
    ...:             }
    ...:         ]
    ...:     ])
NOTE: builtins.echo called with 1 parameters.
NOTE:     parameter 1: list = ('item1', 'item2',
    {key1 = 'value1',
    key2 = {value2 = (0, 1, 1,
    2, 3}}))
```

嵌套字典参数在 CAS 中非常常见，可能会在嵌套层级和关键字参数与字典字面量之间的差异方面造成一些混淆。因此，SWAT 中添加了一些实用函数来帮助构建嵌套参数。

## 构建嵌套操作参数

在指定字典参数时，您可能会遭受认知


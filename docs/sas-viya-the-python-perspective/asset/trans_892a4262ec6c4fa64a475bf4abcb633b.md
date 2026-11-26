

| 属性名称 | 描述 |
|---|---|
| severity | 一个整数值，指示返回状态的严重程度。状态为零表示操作在没有错误或警告的情况下运行。值为 1 表示生成了警告。值为 2 表示生成了错误。 |
| reason | 一个字符串值，指示发生的错误类。原因代码在本章后面的“详细信息”部分中描述。 |
| status | 描述发生的错误的文本消息。 |
| status_code | 一个编码整数，包含技术支持可用于帮助确定错误原因的信息。 |

除了前面描述的属性之外，messages 属性包含操作执行期间打印的任何消息。虽然您可能在操作打印消息时就看到了它们，但有时将它们放在 CASResults 对象上以便以编程方式检查会很有用。让我们使用 help 操作来获取存在的操作和不存在的操作的帮助，以查看状态信息属性的实际效果。

下面的第一个示例请求对现有操作的帮助。返回的状态属性中，数值均为零，reason 和 status 为 None。messages 属性包含服务器打印的所有消息列表。

```
In [42]: out = conn.help(action='help')
NOTE: Information for action 'builtins.help':
NOTE: The following parameters are accepted.
NOTE: Default values are shown.
NOTE: string action=NULL,
NOTE: specifies the name of the action for which you want help.
The name can be in the form
'actionSetName.actionName'
or just 'actionName'.
NOTE:   string actionSet=NULL,
NOTE:   specifies the name of the action set for which
you
  want help. This parameter is ignored if the
action
  parameter is specified.
NOTE:   boolean verbose=true
NOTE:   when set to True, provides more detail for
each parameter.
```

```
In [43]: print(out.status)
None
```

```
In [44]: out.status_code
Out[44]: 0
```

```
In [45]: print(out.reason)
None
```

```
In [46]: out.severity
Out[46]: 0
```

```
In [47]: out.messages
Out[47]: ["NOTE: Information for action 'builtins.help':",
"NOTE: The following parameters are accepted. Default
values are shown.",
'NOTE: string action=NULL,',
"NOTE: specifies the name of the action for which
you want help. The name can be in the form
'actionSetName.actionName' or just 'actionName.'",
'NOTE: string actionSet=NULL,',
'NOTE: specifies the name of the action set for
which you want help. This parameter is ignored if the
action parameter is specified.',
'NOTE: boolean verbose=true',
'NOTE: when set to True, provides more detail for
each parameter.']
```

现在让我们请求对不存在的操作的帮助。

```
In [48]: out = conn.help(action='nonexistent')
ERROR: Action 'nonexistent' was not found.
ERROR: The action stopped due to errors.
```

```
In [49]: out.status
Out[49]: 'The specified action was not found.'
```

```
In [50]: out.status_code
Out[50]: 2720406
```

```
In [51]: out.reason
Out[51]: 'abort'
```

```
In [52]: out.severity
Out[52]: 2
```

```
In [53]: out.messages
Out[53]:
["ERROR: Action 'nonexistent' was not found.",
 'ERROR: The action stopped due to errors.']
```

在这种情况下，所有属性都包含关于生成的错误的信息。您可以使用关于 CASResults 对象的这些信息，在程序中更优雅地捕获和处理错误。

如果您更愿意使用异常而不是状态代码，可以将 cas.exception_on_severity 选项设置为 1 以在警告时引发异常，或将该选项设置为 2 以在错误时引发异常。选项系统将在本章后面详细介绍。

```
In [54]: swat.set_option('cas.exception_on_severity', 2)
```

```
In [55]: try:
     out = conn.help(action='nonexistent')
     ...: except swat.SWATCASActionError as err:
     ...:     print(err.response)
     ...:     print('')
     ...:     print(err.connection)
     ...:     print('')
     ...:     # Since this action call fails before
producing
     ...:     # results, this will be empty. In actions
that
     ...:     # fail partway through, this may contain
results
....: # up to the point of failure.
....: print(err.results)
....:
ERROR: Action 'nonexistent' was not found.
ERROR: The action stopped due to errors.
CASResponse(messages=[],
disposition=CASDisposition(
 debug=0x888bfc196:TKCASA_GEN_ACTION_NOT_FOUND,
 reason=abort,
 severity=2, status='The specified action was not
found,
status_code=2720406),
performance=CASPerformance(cpu_system_time=0.0,
cpu_user_time=0.0,
data_movement_bytes=0, data_movement_time=0.0,
elapsed_time=0.000279, memory=50080,
memory_os=8441856,
memory_quota=12111872, system_cores=32,
system_nodes=1,
system_total_memory=202931654656))
CAS ('server-name.mycompany.com', 5570, 'username',
 protocol='cas', name='py-session-1',
 session='292319d5-151f-f241-b27c-c3b6a93c1814')
```

由此可见，处理 CAS 操作的结果与使用任何其他 Python 框架的工作流相同。您连接到 CAS 主机，运行 CAS 操作（可以使用关键字参数、提前构建参数，或混合使用多种方法），检查返回状态，并处理返回的类字典 CASResults 对象。

现在我们了解了工作流的基础知识，让我们看看如何将其他操作集和操作添加到 CAS 会话中。

## 使用 CAS 操作集

在前面的章节中，我们已经看到 CAS 会话可以访问多个操作集，每个操作集包含多个操作。但是，我们迄今为止看到的所有操作集在连接到 CAS 时都是自动安装的。我们尚未展示如何加载其他操作集，以便执行高级分析、机器学习、流数据分析等其他操作。

为了加载新的操作集，我们首先必须查看服务器上有哪些操作集可用。我们可以使用 actionsetinfo 操作来完成此任务。我们将使用 all=True 选项来查看服务器上安装的所有操作集，而不仅仅是当前已加载的操作集。

```
# Run the actionsetinfo action.
In [56]: asinfo = conn.actionsetinfo(all=True)
```

```
# Filter the DataFrame to contain only action sets that
# have not been loaded yet.
In [57]: asinfo = asinfo.setinfo[asinfo.setinfo.loaded ==
0]
```

```
# Create a new DataFrame with only columns between
# actionset and label.
In [58]: asinfo = asinfo.ix[:, 'actionset':'label']
```

```
In [59]: asinfo
Out[59]:
Action set information
```

| 索引 | 操作集 | 标签 |
|---|---|---|
| 0 | access | |
| 1 | aggregation | |
| 2 | astore | |
| 3 | autotune | |
| 4 | boolRule | |
| 5 | cardinality | |
| 6 | clustering | |
| 7 | decisionTree | |
| ... | ... | ... |
| 41 | svm | |
| 42 | textMining | |
| 43 | textParse | |
| 44 | transpose | |
| 45 | varReduce | |
| 46 | casfors | 服务：简单预测 |
| 47 | tkcestst | 会话测试 |
| 48 | cmpcas | |
| 59 | tkovrd | 预测覆盖 |
| 50 | qlimreg | QLIMREG CAS 操作库 |
| 51 | panel | 面板数据 |
| 52 | mdchoice | MDCHOICE CAS 操作库 |
| 53 | copula | CAS Copula 模拟操作库 |
| 54 | optimization | 优化 |
| 55 | localsearch | 本地搜索优化 |

[56 行 x 2 列]

根据您的安装和许可，列表因系统而异。一个非常有用的操作集是 simple 操作集，它应该在所有系统上自动可用。此操作集包含用于简单统计的操作，例如汇总统计（最大值、最小值、平均值等）、直方图、相关性和频率。要加载操作集，请使用 loadactionset 操作：

```
In [60]: conn.loadactionset('simple')
```

NOTE: 已添加操作集 'simple'。

Out[60]:

[actionset]

'simple'

+ 已用时间：0.0175s，用户时间：0.017s，内存：0.255mb

由此可见，此操作返回前面章节中描述的 CASResults 对象。它包含一个名为 actionset 的单个键，其中包含已加载的操作集的名称。通常，您不需要此返回值，但可以使用它来验证操作集是否已加载。如果您尝试加载出于某种原因（例如名称不正确、无许可或无授权）无法加载的操作集，则 CASResults 对象为空。


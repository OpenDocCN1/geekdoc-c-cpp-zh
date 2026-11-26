

现在我们已加载 simple 动作集，可以使用常规 Python 方法获取其帮助。

```
In [61]: conn.simple?
Type: Simple
String form: <swat.cas.actions.Simple object at
0x7f3cdcf7c0f0>
File: swat/cas/actions.py
Docstring:
Analytics
```

## 动作

- simple.correlation : 生成 Pearson 积矩相关系数矩阵
- simple.crosstab : 执行单向或双向列联表分析
- simple.distinct : 计算变量列表中变量的不同值的数量
- simple.freq : 为一个或多个变量生成频数分布
- simple.groupby : 根据变量列表中变量的组合构建 BY 组
- simple.mdsummary : 计算数值变量的多维汇总统计量
- simple.numrows : 显示 Cloud Analytic Services 表中的行数
- simple.paracoord : 为变量列表中的变量生成平行坐标图
- simple.regression : 执行最高 3 阶多项式的线性回归
- simple.summary : 生成数值变量的描述性统计量，例如样本均值、样本方差、样本量、平方和等等
- simple.topk : 基于用户指定的排序顺序，返回变量列表中每个变量的前 K 个和后 K 个不同值

加载动作集后，无法卸载。保持动作集加载的开销很小，因此此问题不会产生显著影响。

加载动作集基本上就是这些。我们的系统中仍然没有数据，因此暂时无法使用任何 simple 统计动作。让我们在下一节中回顾一些关于选项和错误处理的最终细节，随后的章节将介绍加载数据并在数据集上使用分析动作的方法。

## 详细信息

我们已介绍连接到 CAS 主机、运行 CAS 动作、处理 CAS 动作结果以及加载 CAS 动作集的总体工作原理。但是，还有一些我们未涉及的细节。虽然使用 SWAT 和 CAS 并非必须这些内容，但将它们纳入您的工具箱会非常有用。

## 获取帮助

尽管我们已经介绍了从 CAS 获取帮助的方法，但这是一个值得回顾的重要主题。SWAT 包中的每个对象都使用标准 Python 方法来公开文档。这包括 Python 中的 help 函数（例如 help(swat.CAS)）、IPython 和 Jupyter 中的 ? 后缀运算符（例如 swat.CAS?），以及任何使用 Python docstrings 的其他工具。

此外，动态加载的动作集和动作也支持相同的 Python、IPython 和 Jupyter 帮助系统钩子（例如 conn.summary?）。

请记住，对 CAS 对象和 SWAT 包中其他对象进行 Tab 键补全，可以快速提醒该对象的属性和方法。

这些帮助系统钩子应足以帮助您获取有关 SWAT 包中任何对象、CAS 动作集以及 CAS 动作及其参数的信息。如果需要更详细的信息，可在 SAS 网站上的官方 SAS Viya 文档中找到。

## 处理错误

本章前面已部分讨论过 CAS 动作错误的问题。处理 CAS 动作错误有两种方法：返回代码和异常。默认行为是公开返回代码，但可以将 SWAT 配置为引发异常。对于返回代码，它们可在 CAS 动作方法返回的 CASResults 对象的 severity 属性中找到。可能的值如下表所示：

| 严重程度 | 说明 |
| --- | --- |
| 0 | 动作执行时未生成警告或错误。 |
| 1 | 生成了警告。 |
| 2 | 发生了错误。 |

除了 severity 属性外，CASResults 对象还有一个名为 reason 的属性，它是一个字符串，包含警告或错误的一般原因。可能的原因如下表所示：

| 原因 | 说明 |
| --- | --- |
| ok | 动作执行时未生成警告或错误。 |
| abort | 动作已中止。 |
| authentication | 无法验证用户凭据。 |
| authorization | 由于权限设置，动作无法访问资源。 |
| exception | 动作执行期间发生了异常。 |
| expired-token | 身份验证令牌已过期。 |
| io | 发生了输入/输出错误。 |
| memory | 内存不足。 |
| network | 网络故障。 |
| session-retry | 动作已重新启动，已返回的结果应被忽略。 |
| unknown | 原因未知。 |

最后两个需要注意的属性是 status 和 status_code。CASResults 的 status 属性包含描述动作结果的人类可读格式消息。status_code 是一个数字代码，如果需要进一步协助，可以提供给技术支持。该代码包含可能对技术支持确定问题来源有用的信息。

## 使用 CAS 动作异常

如前所述，当 CAS 动作中发生错误或警告时，SWAT 可以引发异常。这是通过在 SWAT 包中设置选项来启用的。我们尚未介绍 SWAT 选项。这将在本章下一节中介绍。但是，启用异常的最简单方法是提交以下代码：

```
In [62]: swat.options.cas.exception_on_severity = 2
```

当响应的严重程度为 2 时，这会导致 SWAT 抛出 swat.SWATCASActionError 异常。要在警告和错误时引发异常，请将选项值设置为 1。将其设置为 None 会禁用此功能。

swat.SWATCASActionError 异常包含多个属性，这些属性包含引发异常时的上下文信息。属性如下表所示：

| 属性 | 说明 |
| --- | --- |
| message | CAS 动作的格式化状态消息。 |
| response | 包含来自 CAS 主机最终响应的 CASResponse 对象。 |
| connection | 动作运行所在的 CAS 连接对象。 |
| results | 直到异常发生点的编译结果。 |

message 属性只是响应的 status 属性的同一值。response 属性是我们尚未讨论过的一个对象：CASResponse。在对 CAS 对象使用 CAS 动作方法时，不会看到此对象。它在编译 CAS 动作结果时在幕后使用，然后被丢弃。可以使用更高级的方法来遍历来自 CAS 的响应，直接处理 CASResponse 对象，但这本书将在后面部分才会讨论。目前，只需知道 CASResponse 对象具有多个属性，包括名为 disposition 的属性，该属性包含与 CASResults 对象相同的结果代码字段。

swat.SWATCASActionError 的 connection 属性包含执行动作的 CAS 连接对象。最后，results 属性包含直到该点编译的结果。通常，这是一个 CASResults 对象，但 CAS 动作方法上还有我们尚未讨论的选项，会导致其他数据值插入到该属性中。

捕获 swat.SWATCASActionError 就像捕获任何其他 Python 异常一样。您使用 try/except 块，其中 except 语句指定 swat.SWATCASActionError（或其任何父类）。在以下代码中，我们尝试获取不存在动作的帮助。动作调用被包装在 try/except 块中，其中 except 语句将异常捕获为变量 err。在 except 部分，将打印异常的 message 属性。当然，您可以使用任何其他字段以您偏好的任何方式处理异常。

```
In [63]: try:
    ...:     out = conn.help(action='nonexistent')
    ...: except swat.SWATCASActionError as err:
```


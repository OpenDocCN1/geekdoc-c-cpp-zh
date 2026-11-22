

## Information Decision Definition Process

### Context
组织需要一个信息流程来支持其一项活动。

### Problem
组织需要改进其运营决策流程的一致性和质量。

组织希望将业务规则插入到运营信息流程中。

### Example
MCHS Trading 认为应每六个月左右检查一次客户的联系方式。某些联系方式比较稳定，例如家庭住址，而电子邮件地址则往往变化更快。

MCHS Trading 已使用 INFORMATION PATTERN DISCOVERY PROCESS 创建了一个分析模型，用于检测联系方式是否可能已更改。该模型使用上次检查联系方式的时间——以及客户正在进行的订单类型等知识——来指示应验证客户的哪些联系方式。MCHS Trading 决定，当客户使用任何渠道时，此分析模型最多每 3 个月运行一次。

### Forces
- 人们常忘记做辅助任务——大多数人都很忙，专注于自己的主要任务。他们常常会跳过妨碍主要任务的额外任务——尤其是如果这些任务不会被注意到时。因此，通常有必要自动化这些任务，或自动化提示他人执行这些任务的提醒。
- 某些决策很复杂——决策可能包含许多步骤和许多可能的分支才能得出最终结果。

### Solution
将业务规则与数据挖掘结果相结合，创建一个可纳入运营活动的自动化决策流程。

数据挖掘（或信息模式发现过程）工具使 DATA SCIENTIST 能够生成分析模型。将分析模型与 BUSINESS ANALYST 创建的业务规则相结合，得到一个决策模型，该模型可作为决策步骤插入到运营信息流程中。参见图 7.17。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_555_0.png)

### Consequences
### Benefits:
- 一致的决策可以部署到多个渠道和业务线中。
- 业务规则可根据需要轻松更新和重新部署。

### Liabilities:
- 应捕获决策模型的结果并定期评估，以确保其提供最佳结果。分析模型和决策模型可能都需要随时间进行优化。

### Example Resolved
MCHS Trading 设计了一个决策模型，将分析模型与一条业务规则相结合，该规则确保客户最多每 3 个月才被要求验证一次其联系方式是否仍然正确。

### Known Uses
决策模型可以纳入运营业务流程中。结合规则和分析的决策模型是实时预测分析的常见方法。分析通常比单靠规则效果更好，而业务规则定义了控制分析何时运行的策略。

### Related Patterns
INFORMATION PATTERN DISCOVERY PROCESS 创建分析模型。INFORMATION PATTERN DETECTING PROCESS 运行分析模型或决策模型。信息决策定义过程在 INFORMATION ANALYTICS NODE 中运行。

## Information Pattern Detecting Process

### Context
组织需要一个信息流程来支持其一项活动。

### Problem
组织收集的信息中，关键预测指标出现在哪里？预测指标是信息值的组合，暗示某个事件在近期可能发生。越早检测并采取行动，组织就越有效。

### Example
MCHS Trading 有兴趣了解电话响应的可用性和及时性如何影响其邮购业务和客户呼叫中心服务。

### Forces
- 关键预测指标在不断变化——需要持续监控和调整，以满足当前的运营需求。

### Solution
针对组织的信息运行分析模型或决策模型，以检测组织信息中何时出现预测特定结果的模式。信息模式检测过程（参见图 7.18）接收来自信息触发器的上下文，并将其与信息集合中的信息相结合，以调用分析模型或决策模型。模型的结果和用于调用它的信息存储在信息集合中，以便日后分析。结果传回触发器以采取行动。行动的结果会在已知时与模型的结果一起在稍后日期保存。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_557_0.png)

Figure 7.18 Information Pattern Detecting Process solution.

### Consequences
### Benefits:
- 组织可以更快、更一致地响应那些在问题发生或机会丧失之前可以检测和解决的情况。

### Liabilities:
- 检测预测指标的模型必须定期评估，以确保其仍然准确。随着预测指标随时间变化，通常需要对这些模型进行调整。

### Example Resolved
MCHS Trading 将信息模式检测过程与其新的信息流处理过程相关联。通过分析关于接听并将呼叫放入队列所需时间、路由呼叫以及与服务代表接洽所需时间的新信息，MCHS Trading 可以识别客户响应问题导致订单丢失或取消的频率。

### Known Uses
信息模式检测过程开始出现在需要从现有信息中提取价值的大型组织中。此类处理的示例包括事件预测，例如交通分析、疾病或网络病毒传播。

### Related Patterns
信息模式检测过程使用的分析模型由 INFORMATION PATTERN DISCOVERY PROCESS 和 INFORMATION DECISION DEFINITION PROCESS 创建和配置。它设计为在多种类型的 INFORMATION NODES 中运行，尽管信息用户不直接与该信息流程交互，但他们确实使用其结果。

## Search Processes

表 7.8 中描述的流程涵盖搜索技术。搜索在由各种信息节点托管的分散且不一致的信息集合上运行。搜索功能的目的是定位信息用户指定的主题或问题的潜在相关信息。

搜索处理大致按顺序进行：
- INFORMATION CRAWLING PROCESS 是一个批处理流程，用于审查待搜索的信息，并构建信息位置及其内容的地图。这会频繁运行，以跟上信息的变化。
- INFORMATION INDEXING PROCESS 获取信息爬取过程的输出，并创建将潜在主题映射到所找到信息的索引。
- INFORMATION SEARCH PROCESS 是向信息用户提供用户界面以输入主题或问题的流程。它使用搜索索引向用户返回潜在相关信息列表。然后用户手动审查返回的列表，决定使用什么和忽略什么。

Table 7.8 Search Information Process Pattern Summaries

| 图标 | 模式名称 | 问题 | 解决方案 |
|---|---|---|---|
| [Icon] | INFORMATION CRAWLING PROCESS | 所有有趣的信息位于何处？ | 运行搜索爬虫以构建信息位置地图。 |
| [Icon] | INFORMATION INDEXING PROCESS | 组织在每个主题上存储什么类型的信息？ | 构建将主题链接到文件/位置的索引。 |
| [Icon] | INFORMATION SEARCH PROCESS | 特定类型的信息位于何处？ | 提供用户界面，允许个人请求涵盖特定主题的文件列表。 |


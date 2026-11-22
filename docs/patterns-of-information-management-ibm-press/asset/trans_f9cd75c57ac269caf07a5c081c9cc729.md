

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_461_0.png)

图 6.12 有序整合解决方案。

### 后果

### 优点：

- 排序确保信息在整个信息流中得到适当排序并可用。
- 源信息节点和目标信息节点的复杂性降低。
- 信息流可以标准化并在多种条件下复用。
- 可以适应对信息节点访问的变化。

### 劣势：

- 有序信息流会增加信息节点之间的延迟，因为信息必须等待特定的排序，尤其是当信息流中的传入组件数量变得更加复杂时。
- 排序需要跨信息流（尤其是源信息节点）的协调时序。
- 每当对信息集进行更改或向信息供应链添加新源时，可能需要重新编码流中的流程。
- 必须维护排序规则，且可能无法轻易响应不断变化的业务条件。

### 示例已解决

MCHS Trading 的报告中心已修改，以支持有序整合，其中它按特定顺序（订单、发票、付款）接收和处理事务。

### 已知用途

信息流描述了信息如何从一个信息集移动到另一个信息集。支持它们的技术可能是 ETL 引擎、消息引擎或 ESB。用途包括以下内容：

- 将来自多个来源的信息排序到 APPLICATION NODE 或 EVENT CORRELATION NODE
- 获取并合并或整合信息集
- 填充和维护存储在 INFORMATION WAREHOUSE、INFORMATION MART 或 INFORMATION ASSET HUB 中的信息集
- 将来自传入信息节点的消息转换并传递到操作应用程序，特别是在必须理解和维护消息顺序的情况下（例如，在更新或取消订单之前先创建订单）

### 相关模式

信息流用于实现 INFORMATION PROVISIONING。它们与 INFORMATION PAYLOADs 协同工作，并包括在 INFORMATION BROKER 中执行的预配 INFORMATION PROCESSES。这些信息流程可能在 STAGING AREA 中存储中间结果，并使用 LOOK-UP TABLES 转换值。信息流程还可以在其实现中包含 INFORMATION REENGINEERING、INFORMATION GUARD 和 INFORMATION PROBE 模式作为步骤。

INFORMATION IDENTIFICATION 模式可以提供有关信息流中每个信息节点所用信息结构的信息。

当需要基于来自多个系统的所有当前可用信息进行整合（且一个系统中的值不限制或确定另一个系统提供的值）时，应改用 SYNCHRONIZED CONSOLIDATION 模式。

## 独立整合

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_462_0.png)

### 上下文

一个组织正在设计位于不同信息节点的信息集之间信息应如何流动。

### 问题

信息节点需要在信息可用时立即从多个信息节点获取信息。

### 示例

MCHS Trading 需要在收到来自 E-Shop 和 Mail-Shop 的订单后立即履行订单，以确保客户订单的及时录入并保持准确的库存水平。

### 驱动力

- 来自多个来源的整合信息——信息必须从多个源信息节点分组或整合，然后才能在目标信息节点中使用。
- 时序各异——必须按照不同的时间表从多个源信息节点处理信息。
- 必须将时间延迟最小化——源信息节点和目标信息节点之间的延迟必须最小化或不存在。

### 解决方案

当信息可用时，独立地从每个信息节点流式传输信息。在接收信息节点中整合它们的值。参见图 6.13。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_463_0.png)

图 6.13 独立整合解决方案。

### 后果

### 优点：

- 独立整合消除了跨信息流的同步和排序要求。
- 独立信息流可以最小化信息节点之间的延迟。
- 信息流可以标准化并在多种条件下复用。
- 可以适应对信息节点访问的变化。

### 劣势：

- 信息流可能会增加信息节点之间的延迟，尤其是当信息流中的组件变得更加复杂时。
- 为了处理独立处理，源信息节点和目标信息节点的复杂性可能会增加。
- 每当对信息集进行更改或向信息供应链添加新源时，可能需要重新编码流中的流程。
- 必须维护处理每个信息源的规则，且可能无法轻易响应不断变化的业务条件。

### 示例已解决

在 MCHS Trading 的订单事务系统中，所有订单事务都在收到时从 E-Shop 和 Mail-Shop 独立传递。订单事务系统具有从排队所有传入请求的信息代理中读取这些事务的流程。

### 已知用途

信息流描述了信息如何从一个信息集移动到另一个信息集。支持它们的技术可能是 ETL 引擎、消息引擎或 ESB。用途包括以下内容：

- 获取并合并或整合信息集到 APPLICATION NODE
- 填充和维护存储在 INFORMATION WAREHOUSE、INFORMATION MART 或 INFORMATION ASSET HUB 中的信息集
- 将来自多个传入信息节点的消息转换并传递到特定操作应用程序或 APPLICATION NODES

### 相关模式

信息流用于实现 INFORMATION PROVISIONING。它们与 INFORMATION PAYLOADs 协同工作，并包括在 INFORMATION BROKER 中执行的预配 INFORMATION PROCESSES。这些信息流程可能在 STAGING AREA 中存储中间结果，并使用 LOOK-UP TABLES 转换值。信息流程还可以在其实现中包含 INFORMATION REENGINEERING、INFORMATION GUARD 和 INFORMATION PROBE 模式作为步骤。

INFORMATION IDENTIFICATION 模式可以提供有关信息流中每个信息节点所用信息结构的信息。

如果所有信息值都必须集合在一起才能从多个来源进行准确整合，请使用 SYNCHRONIZED CONSOLIDATION 模式。如果值的顺序或序列对整合至关重要，请使用 ORDERED CONSOLIDATION 模式。

## 分发信息流

表 6.8 中的最后一组信息流模式涵盖了如何从单个源将信息分发到多个信息节点。

### 表 6.8 分布式信息流模式摘要

| 图标 | 模式名称 | 问题 | 解决方案 |
| :--- | :--- | :--- | :--- |
| [Diagram] | SYNCHRONIZED DISTRIBUTION | 信息需要可靠地分发到多个下游信息节点。 | 使用一种预配信息流程，即使在发生故障和重启的情况下，也能将信息发送到多个节点。 |
| [Diagram] | PARTITIONED DISTRIBUTION | 来自信息节点的信息必须根据分类规则分发到多个下游信息节点。 | 将适当的信息提取并存储到临时信息集中，每个目标一个。从适当的信息集转换并传递到每个目标。 |
| [Diagram with 1, 2] | ORDERED DISTRIBUTION | 信息需要按预定义顺序可靠地分发到多个下游信息节点。 | 使用一种预配信息流程，即使在发生故障和重启的情况下，也能按给定顺序将信息发送到多个节点。 |
| [Diagram] | INDEPENDENT DISTRIBUTION | 信息需要按照不同的时间表分发到不同的下游节点。 | 使用独立的 INFORMATION REQUESTS 或 INFORMATION FLOWS 从每个节点传输信息。 |


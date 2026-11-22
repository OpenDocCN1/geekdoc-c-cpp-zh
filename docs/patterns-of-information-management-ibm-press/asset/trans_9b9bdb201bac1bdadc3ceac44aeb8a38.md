

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_673_0.png)

图 9.21 信息监控解决方案。

作为信息供应链功能的一部分，原始源信息节点中的信息事件需要被清除。这可能是发送事件向集中式信息节点的信息流的一部分，或通过定期调度的 INFORMATION ARCHIVING PROCESS 实现。使用信息归档流程会使事件在短时间内保留在原位，以便本地 INFRASTRUCTURE OPERATOR 监控本地信息节点中发生的情况，同时仍能实现集中式监控。

每个信息探测器将其检测到的事件写入本地 INFORMATION EVENT STORE，以提供事件的历史视图。该存储可以通过 REMOTE INFORMATION SERVICE 访问，以便 CASCADING INFORMATION SUPPLY CHAIN 将有趣的事件汇总到中央监控信息节点的信息事件存储中。该节点托管信息流程，以审查和处理接收到的事件。

## 后果

- **优势：**
  - 监控信息的一致性、可靠性和质量，可改善组织用于关键决策的信息，从而带来成本节约、风险降低或潜在的收入机会。此类监控操作成为更广泛 INFORMATION GOVERNANCE PROGRAM 的一个方面。
  - 此方法可从广泛的来源收集详细信息。

## 劣势：

- 正在经历故障或资源短缺的信息节点，可能无法以足够快的速度转发其收集的信息，从而避免被传入的信息淹没。

- 捕获信息与处理信息之间存在时间延迟。对于时间敏感型事件，这可能非常重要，在这种情况下，最好直接从源查询事件信息，而不是使用信息流将其移动到汇总信息集合中。

- 监控流程必须与业务流程和规则的变化保持同步，这可能会增加实施此类变更的时间和成本。

## 示例解析

MCHS Trading 在其每个信息节点上设置 INFORMATION PROBES，以监控为其信息供应链做出贡献的信息流程：

- 每个信息节点均受监控以确保可用性。
- 每个信息节点监控其信息流程是否成功完成。
- 每个信息流都包含一个信息探测器，用于计算其已处理的信息负载。
- Order-Tracking 信息节点监控订单是否及时处理。

每个信息探测器将其检测到的事件写入本地 INFORMATION EVENT STORE。这些事件汇总到 MCHS Trading 系统的主操作员控制台的事件存储中。信息节点的可用性，以及它们检测到的任何意外事件，均发送到操作员控制台以供审查和处理。操作员控制台是一个 EVENT CORRELATION NODE，能够过滤事件并检测常见模式，从而减轻基础设施操作员的负载。

## 已知用途

信息监控通常由具有强烈业务需求（例如法规要求或客户服务）的组织实施，以确保特定类型的信息正确。在这些环境中，仅监控错误是不够的。监控必须积极证明所有正确的信息都已包含，来自权威来源，并且未被不适当的值污染。

## 相关模式

INFORMATION PROBE 模式详细说明了可以通过存储转发配置收集的信息类型。

BUFFERED ROUTING 信息流模式描述了一种在信息节点之间传输大量信息的机制。

CONSOLIDATING INFORMATION SUPPLY CHAIN 模式描述了如何将信息引入监控应用程序。

运行 INFORMATION MONITORING PROCESS 的 EVENT CORRELATION NODE 为集中式监控中心提供了有效的实现。

## 信息解决方案摘要

上述描述的信息解决方案应被视为入门集——还有更多！需要记住的重要一点是，信息解决方案始终在棕地环境中实施。因此，它们必须与现有系统和信息集成、增强或合并。通常需要广泛利益相关者的支持，并且必须在项目早期仔细考虑现有系统的状态，以避免不愉快的意外。大多数信息所有者认为他们的信息比实际情况更好。任何信息质量问题的原因可能是信息用户的做法、信息流程中的实施不佳，或信息供应不可靠/缺失。您越早了解这些问题，就越有可能修复它们，而不是让它们破坏信息解决方案。

## 最后的想法

信息管理是一个复杂的话题。它深深植根于 IT 的每个部分，每个人、程序和组件都在信息的正确处理和使用中发挥着作用。一本书无法捕捉其丰富性和多样性，但我们希望已提供一个框架来思考这些问题，并制定能为您的组织创造价值的方法。

随着时间的推移，新模式将出现，我们将积累更多现有模式的经验。要了解最新进展，请访问：https://www.ibm.com/developerworks/mydeveloperworks/groups/service/html/communityview?communityUid=80999d32-11d5-4f68-a06e-6625f3c78233

> "生活中没有什么是需要害怕的，只有需要理解的。现在是理解更多的时候了，这样我们就能减少恐惧。"
> ——玛丽·居里

## 术语表

| 主题 | 描述 | 相关模式 |
|---|---|---|
| 活动 | 由个人、IT 系统或两者共同执行的一项工作。组织内的许多活动都有明确定义——有人定义了该类工作将如何执行。定义明确的活动有明确的信息需求，并且通常通过 IT 系统支持具有成本效益。但是，总是存在需要通过临时活动由人员处理的意外事件和情况。 | INFORMATION PROCESS |
| 适配器 | 用于从信息节点提取或加载信息的额外软件。 | INFORMATION BROKER, INFORMATION TRIGGER |
| 分析 | 使用算法和信息来描述一种情况。 | INFORMATION ANALYTICS NODE |
| 应用程序 | 支持组织活动某一方面的信息流程和相关信息的集合。 | APPLICATION NODE |
| 属性 | 关于某事物可以记录的一种属性类型。例如，MCHS Trading 客户的属性可能包括客户姓名、客户地址、客户人口统计信息等。 | INFORMATION ELEMENT, INFORMATION ENTRY |
| 权威来源 | 已知是特定类型信息最佳来源的信息集合。 | INFORMATION GOVERNANCE PROGRAM |
| 大数据 | 由于其数量（量）、速度（到达率）、多样性（不同主题——通常是非结构化和混合的）和真实性（质量）而需要专用服务器进行处理的大量数据。 | HISTORICAL SYSTEM OF RECORD, MAP-REDUCE NODE, STREAMING ANALYTICS NODE |
| 业务信息 | 运营组织所需的信息。 | INFORMATION ELEMENT, SUBJECT AREA DEFINITION |
| 商业智能 | 了解和改善组织运营情况所需的信息。它通常结合报告和分析。 | INFORMATION REPORTING, NEXT BEST ACTION |
| 业务事务 | 为外部方执行的请求或短期合同。 | INFORMATION ACTIVITY, DAISY CHAIN PROVISIONING |
| 代码值 | 代表短语或选项的数字或字母组合。代码值用于在记录属性值时创建一致性，从而围绕属性实现决策、验证和语言翻译。 | LOOKUP TABLES, INFORMATION CODE, INFORMATION VALUES PROFILE |
| 汇总 | 从多个来源收集信息的过程。 | INFORMATION FLOW |
| 上下文 | 关于收集信息的环境相关方面的描述。这可能包括涉及的人员、他们正在执行的活动、发生的时间和地点以及所做的假设等详细信息。 | INFORMATION CONTEXT |
| 覆盖范围 | 信息集合支持的属性集，相对于组织认为对于该主题领域有用的可能属性。 | LOCAL COVERAGE, CORE COVERAGE, EXTENDED COVERAGE, COMPLETE COVERAGE |
| 数据 | 尚未在组织的信息集合中被理解、分类、关联和存储的一组事实。 | INFORMATION ELEMENT |
| 数据集市 | 以维度结构组织以支持特定用例或相关用例的信息集合。它可以被视为为特定目的提取的数据仓库子集。 | INFORMATION MART |
| 数据集 | 信息的逻辑集合。 | INFORMATION COLLECTION |
| 数据仓库 | 配置为支持大型基于集合的查询的数据库，这类查询是商业智能活动（如分析和报告）的典型特征。 | INFORMATION WAREHOUSE |
| 数据库 | 存储在特殊用途服务器（称为数据库服务器）中的相关信息表的集合。 | INFORMATION STORE |


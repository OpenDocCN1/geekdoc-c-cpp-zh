

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_75_0.png)

图 2.10 添加新客户详细信息。

现有客户详细信息可通过以下路径更改：

- 当人员在 E-Shop 中更新其账户信息时
- 当人员通过邮购渠道创建订单并使用不同的个人信息（例如新地址）时
- 当人员致电呼叫中心，无论是要下新订单还是请求更新时

更新的影响更为广泛，因为更新必须分发到所有直接存储这些客户详细信息的系统，以及可能持有该客户活跃订单的任何信息集合。（参见图 2.11。）

删除操作可从 Customer-Care 或 E-Shop 发生。当客户通过 Customer-Care 应用程序被移除时，他或她也会从 E-Shop 中移除。从 E-Shop 移除账户是对客户详细信息记录的更新，用于移除该账户。（参见图 2.12。）

从本练习中得出的结论是，每当存在多个需要保持同步的主信息记录时，都需要大量思考来确保信息流正确——并且此分析必须按操作逐一进行。另一方面，MCHS Trading 因此获得了客户详细信息的权威来源，并能够提供更好的客户服务。

MCHS Trading 用于管理客户详细信息的信息解决方案模式称为 SYNCHRONIZED MASTERS。在下一个项目中，MCHS Trading 希望扩展其新的 Customer-Care 应用程序，以支持订单的跟踪、更新和取消。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_76_0.png)

图 2.11 更新客户详细信息的影响。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_76_1.png)

图 2.12 删除客户详细信息。

## 了解订单状态

在建立 Customer Hub 后，Customer-Care 应用程序可以查看和更新所有客户的信息，任何更改都将传播到其他信息节点。

MCHS Trading 的下一个项目是专注于客户订单的状态。当客户登录 E-Shop 或致电呼叫中心时，他们应该能够查找任何未完成订单的状态并对其进行更改。

Customer-Care 使用 AGILE BUSINESS PROCESSES 实现。图 2.13 显示了 MCHS Trading 希望实现的取消订单流程示例。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_77_0.png)

图 2.13 取消订单敏捷业务流程。

在当前解决方案中，订单从其订单接收应用程序（E-Shop、Mail-Shop 和 Stores）流向 Shipping，然后流向 Invoicing。参见图 2.14。订单存储在所有这些系统中，但只有当前正在处理订单的系统才具有当前状态。例如，

- 如果订单刚通过 E-Shop 创建，它仅出现在 E-Shop 的订单信息集合中。
- 稍后，当 Shipping 正在处理订单时，原始订单仍将存储在 E-Shop 中，外加 Shipping 中包含交付状态信息的更新副本。
- 最后，当订单交付时，将订单的新副本添加到 Invoicing 的订单信息集合中，以涵盖支付和会计详细信息。E-Shop 仍保留原始订单，Shipping 知道在所有货物交付之前发生了什么，但两个应用程序都没有订单的最终状态。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_78_0.png)

图 2.14 订单详细信息的位置。

此情况的另一个有趣方面是，每个信息节点维护关于订单的不同属性，以适应其正在执行的工作类型。通常，这些是附加属性。图 2.15 说明了这一点。订单的基本详细信息由 E-shop 创建并发送到 Shipping。Shipping 不会更改这些属性。相反，它通过新属性扩展信息条目以捕获运输和仓库详细信息——从而生成 HYBRID USAGE 信息集合。

Invoicing 也为订单拥有混合用途信息集合，但它拥有的附加属性与支付相关。

在所有情况下，每个信息节点管理订单详细信息的方式都遵循 INFORMATION ACTIVITY 模式。信息条目在工作开始时创建，在工作进行过程中更新，一旦工作完成就不再进行进一步更新。复杂之处在于，整个订单处理业务事务分布在多个信息节点中，没有一个节点拥有完整的图景。因此，实现取消订单将是一项挑战。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_79_0.png)

图 2.15 E-Shop 拥有主用途集合，Shipping 拥有混合用途集合。

MCHS Trading 选择在名为 Order-Tracking 的新 INFORMATION ACTIVITY HUB 信息节点中托管其客户订单的综合视图。它接收来自订单处理中涉及的所有信息节点的事件。因此，Order-Tracking 能够累积来自每个订单处理节点的订单状态和所有属性。结果是订单处理业务事务的完整图景，就好像它是在单个信息集合上运行一样。（参见图 2.16。）

在建立 Order-Tracking 后，取消订单信息流程可以通过向 Order-Tracking 发出信息服务调用来实现——以查找当前状态——并在适当时向 Shipping 发出调用以取消订单。（参见图 2.17。）它还为运行分析和向 Reporting Hub 提供信息提供了一个中心位置。

到这一点，您可能已经注意到，一种一致的方法正在浮现。MCHS Trading 已创建共享信息存储库，以支持其运营的集成视图，同时允许现有应用程序继续运行。这些存储库在多个渠道中提供一致性。它们也是投资于提高信息质量的理想场所。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_80_0.png)

图 2.16 流向 Order-Tracking 的事件。

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_80_1.png)

图 2.17 带有对 Order-Tracking 和 Shipping 调用的取消订单流程。

## 交付信息质量改进

到目前为止，MCHS Trading 一直在创建基础设施以支持其共享信息的综合存储。现在它转向实施特定的信息质量改进。信息质量管理是 INFORMATION GOVERNANCE PROGRAM 中的一项关键学科，其实践遵循信息治理成熟度模型。2

“单一客户视图”项目确保了全面且综合的客户信息集合现在从 Customer Hub 流向 Reporting Hub。客户管理部门在 Decision-Center 中托管了一个 INFORMATION REPORTING PROCESS，用于跟踪客户忠诚度和保留率的关键绩效指标。（参见图 2.18。）

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_81_0.png)

图 2.18 下游信息报告中出现问题。

客户管理部门的 INFORMATION USERS 发现报告中的信息存在问题——例如，报告之间的总计不匹配、信息缺失以及意外情况（例如未成年人持有忠诚卡）。考虑到 MCHS Trading 早期在 Customer Hub 上的投资，这令人惊讶。问题是，如果在 Mail-shop、Customer-Care 或 E-Shop 中输入了错误信息，它只是被综合并直接分发到报告中。

为了有效管理客户并从 Customer Hub 获得稳固的投资回报，MCHS Trading 需要识别信息质量问题，并在信息通过客户详细信息供应链分发之前在源头解决它们。

信息质量改进需要业务部门和 IT 之间的协作努力，特别是因为订单接收系统中的 INFORMATION OWNERS 坚持

2. IBM Data Governance Maturity Model. http://www-935.ibm.com/services/uk/cio/pdf/leverage_wp_data_gov_council_maturity_model.pdf, pg.8.


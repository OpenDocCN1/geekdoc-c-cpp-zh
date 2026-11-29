

## 表 14.4 由 CertifyIt 模型生成的测试用例，初始状态 = 门关闭状态

## 表 14.4（续）由 CertifyIt MBT 模型生成的测试用例，初始状态 = 门关闭状态

| 测试用例编号 | 测试步骤 | 当前状态 | 输入事件 | 输出事件（动作） | 下一状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 步骤 1 | s2: 门关闭 | e1: 控制信号 | a1: 启动驱动电机上升 | s6: 门正在打开 |
|  | 步骤 2 | s6: 门正在打开 | e1: 控制信号 | a3: 停止驱动电机 | s4: 门停止上升 |
|  | 步骤 3 | s4: 门停止上升 | e1: 控制信号 | a1: 启动驱动电机上升 | s6: 门正在打开 |
| 2 | 步骤 1 | s2: 门关闭 | e1: 控制信号 | a1: 启动驱动电机上升 | s6: 门正在打开 |
|  | 步骤 2 | s6: 门正在打开 | e3: 触及上轨道末端 | a3: 停止驱动电机 | s1: 门打开 |
|  | 步骤 3 | s1: 门打开 | e1: 控制信号 | a1: 启动驱动电机下降 | s5: 门正在关闭 |
|  | 步骤 4 | s5: 门正在关闭 | e2: 触及下轨道末端 | a3: 停止驱动电机 | s2: 门关闭 |
| 3 | 步骤 1 | s2: 门关闭 | e1: 控制信号 | a1: 启动驱动电机上升 | s6: 门正在打开 |
|  | 步骤 2 | s6: 门正在打开 | e3: 触及上轨道末端 | a3: 停止驱动电机 | s1: 门打开 |
|  | 步骤 3 | s1: 门打开 | e1: 控制信号 | a1: 启动驱动电机下降 | s5: 门正在关闭 |
|  | 步骤 4 | s5: 门正在关闭 | e1: 控制信号 | a3: 停止驱动电机 | s3: 门停止下降 |
|  | 步骤 5 | s3: 门停止下降 | e1: 控制信号 | a1: 启动驱动电机下降 | s5: 门正在关闭 |
| 4 | 步骤 1 | s2: 门关闭 | e1: 控制信号 | a1: 启动驱动电机上升 | s6: 门正在打开 |
|  | 步骤 2 | s6: 门正在打开 | e3: 触及上轨道末端 | a3: 停止驱动电机 | s1: 门打开 |
|  | 步骤 3 | s1: 门打开 | e1: 控制信号 | a1: 启动驱动电机下降 | s5: 门正在关闭 |
|  | 步骤 4 | s5: 门正在关闭 | e4: 激光束中断 | a4: 启动驱动电机上升 | s6: 门正在打开 |
| 5 | 步骤 1 | s2: 门关闭 | e2: 触及下轨道末端 | 未授权 | s2: 门关闭 |
| 6 | 步骤 1 | s1: 门打开 | e3: 触及上轨道末端 | 未授权 | s1: 门打开 |
| 7 | 步骤 1 | s2: 门关闭 | e4: 激光束中断 | 未授权 | s2: 门关闭 |

![](img/0096fa764a08ff27c5cf778d518ab893_307_0.png)

图 14.9 CertifyIt 生成的测试用例。

```
/*
REQUIREMENTS:
	control signal
*/
public class SendControlSignal_c6_be_41 extends TestCase {
	private AdapterImplementation adapter;

	public void setUp() throws Exception {
	adapter = new Adapter();
	adapter.setUp(garageDoorClosed);
	}

	public void testSendControlSignal_c6_be_41() throws Exception {
	adapter.SendControlSignal(controlDevice);
	adapter.checkState(garageDoorClosed, Door_opening);
	adapter.SendControlSignal(controlDevice);
	adapter.checkState(garageDoorClosed, Door_stopped_going_up);
	adapter.SendControlSignal(controlDevice);
	adapter.observeDoorPosition(garageDoorClosed, Door_opening);
	}

	public void tearDown() throws Exception {
	adapter.closeAdapter();
	}
}
```

图 14.10 车库门控制器——测试用例 1 的 JUnit 导出。

```
@Override
public void SendControlSignal(ControlDevice device){
    currentState = getConcreteControlSignalValue(device);
}
```

```
@Override
public void observeDoorPosition(GarageDoorController controller,
    State expected_State) {
    Assert.assertTrue(currentState == (expected_State));
}
```

```
case Door_closing:
    return GarageDoorState.Door_closing;
case Door_down:
    return GarageDoorState.Door_down;
case Door_opening:
    return GarageDoorState.Door_opening;
case Door_stopped_going_down:
    return GarageDoorState.Door_stopped_going_down;
case Door_stopped_going_up:
    return GarageDoorState.Door_stopped_going_up;
case Door_up:
    return GarageDoorState.Door_up;
```

图 14.11 车库门控制器适配层（用于 DoorUp）。

## 14.4 供应商建议：Yest 与 CertifyIt 的最佳实践

本节简要概述了 Smartesting 对其两款产品 Yest 和 CertifyIt 的建议。这两款工具面向不同的目标用户群体；它们针对不同的待覆盖测试目标，因此需要不同的技能。

Yest 面向测试分析、测试设计和测试实施阶段的职能测试人员。它从业务流程和规则的轻量级建模开始，使用简单的图形化表示法（业务流程建模、判定表和判定树）。Yest 可以采用迭代方式使用。用户可以从初始建模和/或测试用例开始，然后对齐各项产物：测试目标、业务流程、业务规则和测试用例。这种迭代方法将最大化 Yest 所支持的测试分析以及设计和实施活动的效率。

CertifyIt 需要一定的技术技能，因此使用该工具最有效的方式是配备专职用户，就像测试自动化一样。将 CertifyIt 引入现有的测试流程，也意味着将该工具引入现有的工具链。因此，为了实现无缝集成，还必须对 CertifyIt 进行定制（主要是发布器）。我们建议让 Smartesting 参与这一过程，以获得快速且高效的投资回报。

## 参考文献

- [Jorgensen 2014] Jorgensen, Paul. Software Testing: A Craftsman's Approach，第四版. CRC Press, Taylor and Francis Group, Boca Raton, Florida, 2014. ISBN 978-1-4665-6068-0.
- [Kramer 2016] Kramer, Anne and Legeard, Bruno. Model-Based Testing Essentials-Guide to the ISTQB® Certified Model-Based Tester Foundation Level. John Wiley and Sons, Hoboken, New Jersey, 2016. ISBN 9781119130017.
- [Utting 2007] Utting, Mark and Legeard, Bruno. Practical Model-Based Testing: A Tools Approach. Morgan Kaufmann, San Francisco, 2007. ISBN-10: 0-12-372501-1.

![](img/0096fa764a08ff27c5cf778d518ab893_310_0.png)

## Taylor & Francis

### Taylor & Francis Group

http://taylorandfrancis.com

## 第 15 章

## TestOptimal

### 15.1 引言

本章的大部分材料由 TestOptimal 的员工提供，或（经许可）取自公司网站。TestOptimal LLC 位于美国明尼苏达州罗切斯特附近。其产品线非常全面。公司网站（http://testoptimal.com/）列出了以下特性：

- MBT 建模——（扩展）有限状态机（EFSM）/状态图（UML），以及控制流图（CFG）/活动图（UML）
- 超级状态与子模型——将较大的模型组织和划分为较小的可重用库组件
- 图——模型图、序列图、覆盖图和消息序列图（MSC）
- 模型导入/合并——UML XML 模型以及其他基于 XML 的图建模格式（GraphXML 和 GraphML）
- 测试用例生成——随机遍历、最优序列器、变异路径、优先级路径以及 mCase（自定义测试用例）序列器
- 脚本——mScript（基于 XML 的脚本）
- 数据驱动测试（DDT）——将数据驱动测试嵌入模型中，并使用外部数据源生成测试用例
- 行为驱动测试（BDT）——BDT 风格的测试设计与测试自动化，并提供升级到 MBT 的路径（测试版）
- JDBC/ODBC 支持——提供对关系数据库的访问，以读取、写入、存储和验证测试结果
- WebSvc/RESTful——测试 RESTful Web 服务
- 集成——ALM、Java IDE（Eclipse、NetBeans）、JUnit、批处理/cron、REST Web 服务以及远程代理，用于与其他测试自动化工具（如 QTP）集成
- 跨浏览器——在 IE、Firefox、Chrome、Opera 和 Safari 上测试 Web 应用程序
- 可扩展性——定制插件功能以测试各种类型的应用程序
- 调试——设置断点、单步执行模型、在调试期间进行可视化高亮显示、自动记录导致失败的测试步骤
- 负载测试——虚拟用户以及对生产负载的真实模拟
- 仪表板/KPI——详细和汇总的测试/需求覆盖率、失败与性能统计、图表和报告。可配置的关键绩效指标（KPI）
- IDE Web 应用——基于浏览器的应用程序和移动客户端
- 安全性——基于 LDAP 和文件的 HTTP 认证，以防止未经授权的访问
- 需求可追溯性——将需求标记到状态、迁移或 mScript
- 测试数据生成——多种生成测试数据的方式，包括成对组合、组合算法以及基于模式的数据生成
- 模型动画——在模型上可视化迁移的遍历过程
- 同时测试多种类型的应用程序——同步测试 Web 应用程序、Windows 应用程序和后端进程

### 15.1.1 产品架构

TestOptimal 的各项特性被精心集成到架构中，如图 15.1 所示。

### 15.1.2 TestOptimal 产品套件

TestOptimal 套件是一套用于功能（基于规格说明）测试和负载/性能测试的 MBT 工具包。它包括以下产品：

- BasicMBT——支持用于手工测试或离线测试的建模和测试用例生成。生成的测试用例保存为文本文件或 Excel 电子表格。
- ProMBT——支持基于 Web 和用户界面应用程序的建模与测试自动化。支持数据驱动测试和组合测试，并可连接后台数据库。还可以基于规则进行测试数据设计，以优化测试效率。
- EnterpriseMBT——支持并发系统建模以及自动化负载和性能测试。


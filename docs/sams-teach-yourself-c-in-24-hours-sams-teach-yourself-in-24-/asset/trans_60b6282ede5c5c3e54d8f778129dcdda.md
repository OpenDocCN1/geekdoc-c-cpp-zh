

HeatSensor 应该有一个 reportAlarm() 函数吗？所有传感器都需要报告警报的能力。这很好地表明 reportAlarm() 应该是 Sensor 的虚拟成员函数，并且 Sensor 可能是一个抽象基类。HeatSensor 可能会调用 Sensor 更通用的 reportAlarm() 成员函数；重写的函数将仅填充它独有资格提供的详细信息。

你可能需要参考 Addison-Wesley 出版的 Matt Weisfeld 编著的《面向对象思想过程》第三版（ISBN: 0-672-33016-4），以获取关于面向对象概念的更多信息。

## 添加更多类

当传感器报告警报条件时，它们希望向负责拨打电话报警的对象和日志提供大量信息。你很可能希望创建一个 Condition 类，其构造函数接受若干测量值。根据测量值的复杂程度，这些值也可能是对象，也可能是整数等简单标量值。

Condition 对象可能会被传递给中央警报对象，或者 Condition 对象可能被子类化为 Alarm 对象，后者本身知道如何采取紧急行动。也许没有中央对象；相反，可能有知道如何创建 Condition 对象的传感器。有些 Condition 对象知道如何记录自身；其他对象可能知道如何联系警察。

设计良好的事件驱动系统不一定需要中央协调器。可以想象传感器之间相互独立地接收和发送消息对象，设置参数，获取读数，监控房屋。当检测到故障时，会创建一个 Alarm 对象来记录问题（例如，通过向 Log 对象发送消息），并采取适当行动。

## 事件循环

要模拟这样的事件驱动系统，你的程序需要创建一个事件循环。事件循环通常是一个无限循环，例如 while(true)，它从操作系统获取消息（鼠标单击、键盘按键等），并逐个分发它们，返回循环直到满足退出条件。清单 22.1 中的 SimpleEvent 程序展示了一个简单的事件循环。

## 清单 22.1 SimpleEvent.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Condition
4: {
5: public:
6: Condition() { }
7: virtual ~Condition() { }
8: virtual void log() = 0;
9: };
10:
11: class Normal : public Condition
12: {
13: public:
14: Normal() { log(); }
15: virtual ~Normal() { }
16: virtual void log()
17: { std::cout << "Logging normal conditions ...\n"; }
18: };
19:
20: class Error : public Condition
21: {
22: public:
23: Error() { log(); }
24: virtual ~Error() { }
25: virtual void log() { std::cout << "Logging error!\n"; }
26: };
27:
28: class Alarm : public Condition
29: {
30: public:
31: Alarm();
32: virtual ~Alarm() { }
33: virtual void warn() { std::cout << "Warning!\n"; }
34: virtual void log() { std::cout << "General alarm log\n"; }
35: virtual void call() = 0;
36: };
37:
38: Alarm::Alarm()
39: {
40: log();
41: warn();
42: }
43:
44: class FireAlarm : public Alarm
45: {
46: public:
47: FireAlarm() { log(); };
48: virtual ~FireAlarm() { }
49: virtual void call() { std::cout << "Calling fire department!\n"; }
50: virtual void log() { std::cout << "Logging fire call\n"; }
51: };
52:
53: int main()
54: {
55: int input;
56: int okay = 1;
57: Condition *pCondition;
58: while (okay)
59: {
60: std::cout << "(0) Quit (1) Normal (2) Fire: ";
61: std::cin >> input;
62: okay = input;
63: switch (input)
64: {
65: case 0:
66: break;
67:
68: case 1:
69: pCondition = new Normal;
70: delete pCondition;
71:
72: case 2:
73: pCondition = new FireAlarm;
74: delete pCondition;
75: break;
76: default:
77: pCondition = new Error;
78: delete pCondition;
79: okay = 0;
80: break;
81: }
82: return 0;
83: }
```

SimpleEvent 程序将三个选项之一作为输入。以下是程序的一次运行示例：

```
(0) Quit (1) Normal (2) Fire: 1
Logging normal conditions ...
(0) Quit (1) Normal (2) Fire: 2
General alarm log
Warning!
Logging fire call
(0) Quit (1) Normal (2) Fire: 0
```

第 58-81 行的简单循环使用户可以输入模拟传感器正常报告和火灾报告的输入。请注意，此报告的效果是生成一个 Condition 对象，其构造函数调用各种成员函数。

如果不注意对象的构造顺序，从构造函数中调用虚拟成员函数可能会导致令人困惑的结果。例如，在第 72 行创建 FireAlarm 对象时，构造顺序为 Condition、Alarm、FireAlarm。

Alarm 构造函数调用 log()，但被调用的是 Alarm 的 log()，而不是 FireAlarm 的，尽管 log() 被声明为虚拟。

这是因为在 Alarm 构造函数运行时，不存在 FireAlarm 对象。稍后，当 FireAlarm 本身被构造时，其构造函数再次调用 log()，此时调用的是 FireAlarm::log()。

## PostMaster：案例研究

这是另一个用于练习面向对象分析的问题：你已被 Defective Software 聘请，启动一个新的软件项目，并雇佣一支 C++ 程序员团队来实现你的程序。Sam Snet 是新产品开发副总裁，是你的新老板。他希望你设计并构建 PostMaster，这是一个从各种不相关的电子邮件提供商读取电子邮件的实用程序。潜在客户是一位使用多个电子邮件产品的商务人士（例如，Gmail、Hotmail 和 Lotus Notes）。

客户将能够教 PostMaster 如何连接到每个电子邮件提供商。PostMaster 将获取邮件，然后以统一的方式呈现，使客户能够组织邮件、回复、在服务之间转发邮件等等。

PostMaster Professional 计划作为 PostMaster 版本二开发，已经被提上日程。它将添加一个行政助理模式，使用户能够指定另一个人阅读部分或全部邮件，处理日常通信等等。营销部门还猜测，一个人工智能组件可能会增加 PostMaster 的功能，根据主题和内容关键字及关联对邮件进行预排序和优先级排序。

还讨论了其他增强功能，包括处理不仅限于邮件，还包括讨论组（例如 Internet 新闻组和邮件列表）的能力。很明显，Acme 对 PostMaster 寄予厚望，你面临严格的时间限制以将其推向市场，尽管你似乎拥有几乎无限的预算。

### 量两次，切一次

你布置办公室并订购设备；你的首要任务是为产品制定一份良好的规格说明。在考察市场后，你决定建议将开发集中在单一平台上，并着手在 Linux、Mac OS 和 Windows 之间做出选择。

你与 Snet 进行了许多艰难的会议。很明显没有正确的选择，因此你决定将前端——即用户界面（UI）——与后端——即通信和数据库部分——分开。为了快速启动，你决定先为 Windows 编写，随后是 Mac OS，也许还有 Linux。

这个简单的决定对你的项目有巨大的影响。你很快意识到，你需要一个类库或一系列类库来处理内存管理、各种用户界面，以及可能的通信和数据库组件。

Snet 坚信项目的成败取决于是否有一个有清晰愿景的人，因此他要求你在雇佣任何程序员之前先进行初始架构分析和设计。你着手分析这个问题。

### 分而治之

你很快意识到，你实际上不止一个问题需要解决。你将项目划分为以下几个重要子项目：

- 通信：软件通过调制解调器拨号连接到电子邮件提供商，或通过网络连接的能力。
- 数据库：存储数据并从磁盘检索数据的能力。
- 电子邮件：读取各种电子邮件格式并向每个系统写入新消息的能力。
- 编辑：为创建和操作消息提供一流编辑器。
- 平台问题：每个平台带来的各种 UI 问题。
- 可扩展性：为增长和增强功能进行规划。
- 组织与排期：管理各个开发人员及其代码相互依赖关系。每个小组必须制定并发布进度计划，然后据此进行规划。高级管理层和营销部门需要知道产品何时准备就绪。

你决定雇佣一名经理来处理其中一项工作，即组织与排期。然后你雇佣高级开发人员来帮助你分析和设计，并管理剩余领域的实现。这些高级开发人员将创建以下团队：

- 通信：负责拨号和网络通信。他们处理数据包、流和位，而非具体的电子邮件消息。
- 消息格式：负责将每个电子邮件提供商的消息转换为标准形式（PostMaster 标准），并转换回来。该团队还负责将这些消息写入磁盘，并在需要时从磁盘读取。
- 消息编辑器：该小组负责每个平台上产品的整个 UI。编辑器的工作是确保接口与


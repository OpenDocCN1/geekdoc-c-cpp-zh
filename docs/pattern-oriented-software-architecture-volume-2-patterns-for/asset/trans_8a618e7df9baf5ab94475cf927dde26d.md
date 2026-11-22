

总而言之，上文讨论的七种不同模式和惯用法——Wrapper Facade、Reactor、Component Configurator、Interceptor、Extension Interface、Scoped Locking 和 Double-Checked Locking Optimization——显然适用于并发和网络范围之外的领域。如果你分析设计良好的软件系统，可能会发现这些或其他 POSA2 模式适用的其他领域。虽然本书主要在开发并发和网络系统的背景下介绍了这些模式，但认识到这些模式可以帮助解决其他领域中反复出现的问题很重要。

### 6.4 模式语言与模式系统

前几节探讨了本书中所介绍模式的模式语言方面。然而，除了为构建分布式对象计算中间件以及并发和网络应用程序定义模式语言的基础之外，我们还可以将本书中的模式组织成一个模式系统 [POSA1]。例如，我们可以用本书中模式所涵盖的问题领域来扩展 [POSA1] 中定义的模式系统：服务访问与配置、事件处理、同步和并发。然后我们可以相应地重新分类这些模式。

这种分类方案为对模式空间进行分类提供了一个有趣的概念练习。每个模式都可以被分类并分配到多维矩阵的一个单元中，矩阵的每个维度表示特定的模式属性。如果必须解决孤立的问题，这种分类法可以实现对潜在有用的基于模式的解决方案的快速访问。下表展示了一种将本书中的模式，以及来自 [GoF95] [POSA1] [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] 的选定模式，组织成并发和网络模式系统的方式。

| | 架构模式 | 设计模式 | 惯用法 |
|---|---|---|---|
| 基线架构 | Broker<br>Layers<br>Microkernel | | |
| 通信 | Pipes and Filters | Abstract Session [Pyy99]<br>Command Processor<br>Forwarder-Receiver<br>Observer [GHJ95]<br>Remote Operation [KT98]<br>Selector [Rie96+97] | |
| 初始化 | | Active Object<br>Client Dispatcher-Server<br>Eventor [JHV99]<br>Locator [JKO0]<br>Object Lifetime Manager [LOS99] | |
| 服务访问与配置 | Interceptor | Component Configurator<br>Extension Interfaces<br>Half Object plus Protocol [Mes95]<br>Manager-Agent [KT98]<br>Proxy<br>Wrapper Facade | |
| 事件处理 | Proactor<br>Reactor | Acceptor Facade<br>Asynchronous Completion Token<br>Event Notification [Rie96]<br>Observer [GHJ95]<br>Publisher-Subscriber | |
| 同步 | Object Synchronizer [SPM99] | Balking [Lee99a]<br>Code Locking [McK95]<br>Condition Locking [McK95]<br>Guarded Suspension [Lea99a]<br>Double-Checked Locking Optimization [Lemer]<br>Reader/Writer Lock [Lea99c]<br>Scoped Locking [Lea99a]<br>Strategic Locking [Lemer]<br>Thread-Safe Interface | Scoped Locking |
| 并发 | Half-Sync/Half-Async<br>Leader/Followers | Active Object<br>Master-Slave<br>Monitor Object<br>Producer-Consumer [Grand98]<br>Scheduler [Lea99a]<br>Two-phase Termination [Grand98]<br>Thread-Specific Storage | |

然而，根据特定领域或属性对模式进行分类，在一定程度上无法捕捉特定模式集之间存在的关系和相互依赖性。这些关系和相互依赖性会影响模式在其他模式存在下的适用性，因为并非每个模式都能以有意义的方式与其他每个模式组合。

## 模式的过去、现在与未来

> "预测很难，尤其是关于未来的预测。"
> 约吉·贝拉，棒球名人堂哲学家

科学哲学家詹姆斯·伯克喜欢指出，历史很少按正确顺序或在正确时间发生，但历史学家的工作是让它看起来仿佛如此。编写一系列面向模式的软件架构（POSA）书籍的一个好处是，我们有机会重新审视早期的预测，总结实际发生的情况，并探讨其发生的原因。

本章重新审视了1996年关于“模式将走向何方”的预测，该预测发表于POSA系列第一卷《模式体系》[POSA1]。我们讨论了模式在过去四年中实际采取的方向，分析了模式目前的状况，并在事后诸葛亮的视角下修订了我们对其未来的愿景。

### 7.1 过去四年发生了什么

在《模式体系》[POSA1] 中，我们预测了模式可能如何演变。四年后，我们再次浏览本书中对应章节的相同部分，总结实际发生的情况。我们引用了该期间的大量相关工作，尽管我们的列表并不详尽。更多参考资料可在 http://hillside.net/patterns/ 上找到。

### 模式

1996年，我们预测在未来几年中，许多软件开发领域的大量模式将被（重新）发现和记录。我们期望这些模式能填补模式文献中的许多空白。我们预测的这一部分确实已经实现，尽管文献中仍存在空白，特别是在分布式、容错、事务、实时和嵌入式系统、中间件及应用程序方面。

过去四年中，模式文献的数量显著增长。例如，美国和欧洲的 PLoP 和 EuroPLoP 模式会议已繁荣发展，并扩展到多个新场所，包括美国的 ChiliPLoP 和澳大利亚的 KoalaPLoP。这些会议基于“写作工作坊”格式 [POSA1] [CW99]。在写作工作坊中，作者们互相阅读对方的模式和模式语言，讨论其优缺点，以帮助改进内容和风格。

过去四年中，出现了涵盖广泛主题的模式图书，包括：

- 来自软件开发多个领域的模式编辑合集 [PLoPD3] [PLoPD4] [Ris98] [Ris00a] [Ris00b]。
- 马丁·福勒关于医疗保健和企业财务领域分析模式的开创性著作 [Fow97a]。
- 本书——面向并发和网络对象的模式——侧重于并发和网络中间件框架及应用软件的架构模式和设计模式。


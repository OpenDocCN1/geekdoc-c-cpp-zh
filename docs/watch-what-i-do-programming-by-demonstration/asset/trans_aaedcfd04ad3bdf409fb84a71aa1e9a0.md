

## 演示式界面工作台

通用编程。此外，包含演示式方面的商业产品，例如带有自动填充功能的 Excel 4.0 或带有代理的 NewWave 4.0，正在大众市场上涌现。

尽管每个 PBD 系统都是从头开始编写的，需要繁琐的编码，但大多数这些原型共享常见组件，其中包括高级事件、跟踪记录功能和机器学习机制。AIDE 项目试图为开发者提供一个与应用程序无关的基于 Smalltalk 的环境，以便快速实现 PBD 感知应用程序。在下一节中，我们描述 AIDEWORKBENCH。然后，我们概述 SPIL，这是一个使用此工作台构建的通用面向对象图形编辑器，并给出了可以通过演示创建的宏示例。最后，我们讨论用户如何在基于 AIDE 的应用程序中表达其意图。

与应用程序用户界面的交互会生成一系列基本的鼠标和键盘操作，也称为 _低级事件_（例如 mouseMove、mouseButtonDown、keyPressed...）。直到 AppleEvent 架构出现之前，大多数应用程序直接确定其对给定传入事件流的响应，从而阻止其他应用程序与它们高效通信。例如，像 MacroMaker 这样的宏记录器控制应用程序的唯一方法是向其发送低级事件。但在新的 AppleEvent 架构中，应用程序的用户界面通过 AppleEvent 管理器向应用程序主体发送高级 AppleEvents 以供执行。这种输入处理模型对通用 PBD 系统非常有意义。确实，_高级事件_（HLE）是表示应用程序命令（例如 drawLineFrom: (17,55) to: (187,140)）的一种更丰富的方式，比相应的低级事件流（此处为：mouseButtonDown、mouseMove、mouseMove、...、mouseMove、mouseButtonUp）更丰富。HLE 更容易被学习算法操作，并且不仅仅依赖于窗口坐标（即，记录一个低级事件，例如单击文件 "foo.bar"，只有在文件图标的绝对坐标保持不变时才能再次执行）。_事件管理器_ 接收来自任何应用程序的 HLE，从而实现跨应用程序跟踪记录，并可以通过向应用程序发送 HLE 来控制它们。

AIDEWORKBENCH 旨在帮助软件开发人员将高级宏记录功能集成到他们的应用程序中。为此，开发人员必须遵循我们的输入处理模型，将 AideEvents（特定格式的 HLE）发送到 AideEvent 管理器（一个包含推理引擎的事件管理器）。

## AIDEWORKBENCH 的架构

我们的架构（参见图 1）与 AppleEvent 模型相似，即基于 AIDE 的应用程序负责将低级事件流映射到 AideEvent 并将其发送到 AideEvent 管理器。AideEvent 管理器存储 HLE，在必要时将其与其他 HLE 合并以形成更高级别的事件，检查是否应由该事件调用宏（如果是，则执行），并要求应用程序执行与其关联的命令。到这一点为止，数据流与 AppleEvent 相似。但在 AppleEvent 模型中，AppleEvent 管理器的目的是协助应用程序解析复杂的对象说明符，而 AideEvent 管理器的目标是通过泛化用户跟踪来创建程序。因此，基于 AIDE 的应用程序与 AideEvent 管理器之间的对话在教学宏或执行宏时有所不同。

在教学模式下（即正在记录宏），AideEvent 管理器要求基于 AIDE 的应用程序使用上下文信息丰富事件，即为 HLE 提供语义的信息。因此，在文字处理器中，与选择单词命令相关的上下文可能包含单词本身、它从行首和行末的位置、其样式等。然后，AideEvent 管理器查找循环并泛化 HLE。

在宏执行模式下，AideEvent 管理器从宏定义中获取泛化的 AideEvents，要求基于 AIDE 的应用程序返回此类事件的实例化（从泛化事件中获得的“常规”HLE，应用程序随后可以执行），存储它，并将其传递给基于 AIDE 的应用程序以供执行。

图 1. AideWorkbench 的架构。

![](img/51caaf34f55bf35295cd6b52b928f8ff_408_0.png)

图 1. AideWorkbench 的架构。

基于 AIDE 的应用程序与 AideEvent 管理器之间的对话通过交换 AideEvents 进行。接下来将描述这些 AideEvents、AideMacros、AideEvent 管理器和泛化过程。

### AideEvents

AideEvents 构成了我们系统的核心，因为它们传达了正在执行的命令的高级信息。AideEvent 是一个带有名称（描述关联命令）、发送方（生成它的应用程序）以及一组参数的 Smalltalk 对象，这些参数包括用于执行和撤销命令的参数，以及上下文信息（关于事件执行后应用程序状态的信息）。此外，每个事件都引用发送方类中定义的特定方法，以便执行/反转、泛化/实例化自身，或提供上下文信息。AideEvents 由应用程序中实现的触发方法向 AideEvent 管理器报告。这些方法定义在 HLE 记录之外，因为它们的目的是创建 HLE 记录。

```
AideEvent new
name: 'Resize'; "event name"
sender: aGraphicEditor; "application which generated this event"
doArgs: #(4 9 94 79); "arguments used by the doMth (new frame)"
undoArgs: #(4 9 54 29); "arguments used by the undoMth (old frame)"
contextArgs: #(90 70 9/5 7/2); "contextual information provided by the contextMth. Here, the new size and the ratio between the new size and the old size"
doMth: #resizeDo; "name of a method defined in the sender's class in charge of performing the command. In this example, resizing an object in the window"
undoMth: #resizeUndo; "name of a method defined in the sender's class responsible for reversing the command. In this case, restoring the object size"
generalizeMth: #resizeGen; "name of a method defined in the sender's class returning a generalized event by coalescing it with another one (overrides the default behavior)"
instantiateMth: #resizeInst; "name of a method defined in the sender's class returning an instantiation of a generalized event"
contextMth: #resizeCtx; "name of a method defined in the sender's class filling the contextArgs slot"
mergeMth: #resizeMrg; "name of a method defined in the sender's class that tries to merge this event with previous ones"
```

在此示例中，触发方法将测试是否单击了对象句柄，如果是，则在鼠标按钮释放前绘制橡皮筋矩形。然后，它将生成一个 HLE，其中 do/undo 参数槽将被填充，并将其发送到 AideEvent 管理器进行处理。

AideEvents 的工作方式非常简单：当它们收到来自 AideEvent 管理器的 do、undo、fillContextArgs、generalize 或 instantiate 等消息时，它们只需调用应用程序的相应方法。

此外，AideEvents 可以由其他 AideEvents 组成，从而允许多级撤销/重做并增加推理引擎的鲁棒性。聚合 HLE 的想法来自 David Kosbie 的模型（参见第 22 章）。例如，连续移动同一对象将创建一个从对象原始位置到其最后位置的“全局移动”AideEvent，并且此全局事件将包含基本移动 AideEvent。这允许用户在移动对象后调整其位置，而不会干扰推理引擎，该引擎只会考虑“全局移动”HLE。AideEvents 被执行并与更高级别的 AideEvent 合并，直到到达不可合并的事件。事件合并为更高级别事件的方式由 HLE mergeMth 槽中引用并在发送方类中定义的方法描述。我们使用与 [Kurlander 90] 中相同的正则表达式规则：

- (select)*; select "合并选择事件"
- (move)*; move "合并对同一对象操作的移动事件"
- (resize)*; resize "合并对同一对象操作的调整大小事件"
- x

### 作为用户定义 AideEvents 的 AideMacros

AideMacros 是用户定义的过程，作用于有序参数集合。我们几乎不区分 AideEvents 和 AideMacros。它们都有名称、参数，可以执行和撤销，等等。事实上，AideMacro 类被实现为 AideEvent 的子类。教学宏是通过选择“记录新宏”或“给出另一个示例”菜单选项来启动的，给出名称，在具体示例上演示宏，最后选择“停止录制”菜单项。在我们的系统中，用户可以通过在应用程序的“宏菜单”中选择宏来显式调用宏，还可以将 AideEvent 与宏关联。在最后一种情况下，每当相应的 AideEvent 被发送到事件管理器时，宏都会被触发，无论是在此 HLE 之前、之后还是代替此 HLE（而在 Kosbie 的架构中，宏可以


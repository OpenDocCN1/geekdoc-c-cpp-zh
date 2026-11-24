

表 2.1: gWidgets API 中提供或使用的通用函数。

| 方法 | 描述 |
| :--- | :--- |
| svalue, svalue<- | 获取或设置小部件的主属性 |
| size<- | 以像素为单位设置小部件的首选大小请求 |
| show | 如果小部件不可见则显示它 |
| dispose | 销毁小部件或其父级 |
| disabled, enabled<- | 调整对用户输入的敏感度 |
| visible, visible<- | 显示或隐藏对象或对象的一部分 |
| focus<- | 将焦点设置到小部件 |
| insert | 将文本插入多行文本小部件 |
| font<- | 设置小部件的字体 |
| update | 更新小部件值 |
| isExtant | R 对象是否引用仍然存在的 GUI 对象 |
| [, [<- | 引用数据存储中的值 |
| length | 数据存储的长度 |
| dim | 数据存储的维度 |
| names | 数据存储的名称 |
| dimnames | 数据存储的维度名称 |
| getToolkitWidget | 返回用于低级使用的底层工具包小部件 |

(在此例中为按钮)，以及 action 用于传递由 action 参数指定的任何值。

例如，回调中的典型惯用法是

```
prop <- svalue(h$obj)
```

这将对象的主属性赋值给 prop。某些工具包通过回调的 ... 参数传递额外参数，因此为了可移植性，签名的这一部分不是可选的。对某些处理程序调用，额外信息通过列表 h 传递。例如，在放下目标回调中，组件 $dropdata 保存拖放值。

虽然通常最好将小部件的构建与处理程序的定义分开，但可以通过构造函数的 handler 参数传入主事件的处理程序。该参数连同 action 参数将被传递给小部件的 addHandlerChanged 方法。

该包提供了一系列通用方法（表 2.2），用于为 addHandlerChanged 之外的不同事件添加回调，addHandlerChanged 用于为小部件的典型事件（例如单击按钮）分配回调。我们将这些方法称为“addHandlerXXX”，其中

## 2. gWidgets：概述

XXX 描述事件。当对该小部件的多个事件感兴趣时，这些方法很有用。例如，对于单行文本小部件（如我们示例中的 `txt_pattern`），`addHandlerChanged` 方法设置一个回调以在用户完成编辑时响应，而由 `addHandlerKeystroke` 设置的处理程序在每次按键时被调用。

作为将处理程序和构造函数结合的示例，我们可以通过以下方式指定搜索按钮：

```
search_button <- gbutton("Search", cont = group,
    handler = function(h,...) {
        pattern <- glob2rx(svalue(h$action$txt))
        file_names <- dir(svalue(h$action$dir),
            pattern, recursive = TRUE)
        if(length(file_names))
            svalue(h$action$results) <- file_names
        else
            galert("No matching files found", parent = w)
    },
    action = list(txt = txt_pattern, dir = start_dir,
        results = search_results)
)
```

通过 action 参数传入其他小部件，我们可以避免担心任何潜在的作用域问题。

addHandlerXXX 方法返回一个 ID。该 ID 可与 removeHandler 方法一起用于移除回调，或与 blockHandler 和 unblockHandler 方法一起用于暂时阻止处理程序被调用。

如果这些方法不足且不关心工具包可移植性，则可以使用 addHandler 通用方法指定工具包特定的信号，然后可以使用 addHandler 通用方法指定工具包特定的回调。

### 2.4 对话框

gWidgets 包提供了一些构造函数，用于快速创建一些基本对话框以显示消息或收集信息。这些大多是模态对话框，它们控制事件循环，不允许 GUI 的其他部分处于活动交互状态。因此，在 gWidgets 中，模态对话框的构造函数不返回可通过其方法操作的对象，而是返回对话框的用户响应。例如，稍后描述的 gfile 对话框是一个模态对话框，它弹出一个用于选择文件的方式，返回所选文件路径或 NA。它的用法如下：

```
if(!is.na(f <- gfile())) source(f)
```

表 2.2: gWidgets API 中用于添加回调的通用函数。

| 方法 | 描述 |
| :--- | :--- |
| addHandlerChanged | 当小部件值“更改”时的主处理程序调用。“更改”的解释取决于小部件。 |
| addHandlerClicked | 设置在用（左）鼠标单击小部件时的处理程序。可通过 h 列表的 x 和 y 组件返回单击位置。 |
| addHandlerDoubleclick | 设置在双击小部件时的处理程序。 |
| addHandlerRightclick | 设置在右键单击小部件时的处理程序。 |
| addHandlerKeystroke | 设置在按键时的处理程序。如果可能，键组件将设置为此值。 |
| addHandlerFocus | 设置在小部件获得焦点时的处理程序。 |
| addHandlerBlur | 设置在小部件失去焦点时的处理程序。 |
| addHandlerExpose | 设置在小部件首次绘制时的处理程序。 |
| addHandlerUnrealize | 设置在小部件从屏幕上取消绘制时的处理程序。 |
| addHandlerDestroy | 设置在小部件被销毁时的处理程序。 |
| addHandlerMouseMotion | 设置在鼠标移过小部件时的处理程序。 |
| addDropSource | 指定小部件作为放下源。 |
| addDropMotion | 设置在项目拖过小部件时调用的处理程序。 |
| addDropTarget | 设置在放下事件时调用的处理程序。添加 dropdata 组件。 |
| addHandler | （非跨工具包）允许指定图形工具包的底层信号和处理程序。 |
| removeHandler | 从小部件移除处理程序。 |
| blockHandler | 暂时阻止处理程序被调用。 |
| unblockHandler | 恢复已被阻止的处理程序。 |
| addHandlerIdle | 在空闲期间调用处理程序。 |
| addPopupmenu | 将弹出菜单绑定到小部件。 |
| add3rdMousePopupmenu | 将弹出菜单绑定到右键单击。 |

表 2.3: gWidgets 中基本对话框的构造函数表。

| 构造函数 | 描述 |
| :--- | :--- |
| gmessage | 用于显示消息的对话框。 |
| galert | 用于显示消息的不突兀（非模态）对话框。 |
| gconfirm | 确认对话框。 |
| ginput | 允许用户输入的对话框。 |
| gbasicdialog | 灵活的模态对话框。 |
| gfile | 文件和目录选择对话框。 |

在示例中，我们使用两个非模态对话框：gfilebrowse 用于选择目录；galert 用于在搜索未找到文件时显示临时消息。在此，我们描述可用于显示消息或收集少量文本的对话框。gfile 对话框在 4.4 节中描述，gbasicdialog（其实现类似于容器）在 3.1 节中描述。

信息对话框是简单的一行命令。例如，此命令将弹出一个确认对话框，允许用户选择一个值，该值将作为 TRUE 或 FALSE 返回：

```
gconfirm("Yes or no? Click one.")
```

信息对话框具有 message 参数（用于消息）、title 参数（用于窗口标题）和 icon 参数（用于指定图标，其值为 "info"、"warning"、"error" 或 "question" 之一）。按钮将出现在对话框底部，由构造函数的选择决定。parent 参数用于将对话框定位在指定的 gWidgets 实例附近。否则，位置将由窗口管理器控制。

除了 galert 之外，对话框都具有用于调用处理程序的标准 handler 和 action 参数，但通常在编程时使用返回值更简单。

**消息对话框** 最简单的对话框由 gmessage 生成，用于显示消息。用户有一个取消按钮来关闭对话框。

```
gmessage("Message goes here", title = "example dialog")
```

**警告对话框** galert 对话框与 gmessage 类似，但旨在不那么突兀，因此是非模态的。它不会获取焦点，并在一段时间后消失。


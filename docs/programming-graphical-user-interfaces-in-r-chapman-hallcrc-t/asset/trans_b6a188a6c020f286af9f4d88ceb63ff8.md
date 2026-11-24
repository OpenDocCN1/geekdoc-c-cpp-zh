

![](img/b954c997605e3b9e63bd4fa3699aae4a_30_0.png)

Figure 1.6: 这张来自 Tibco's Spotfire Web 播放器的屏幕截图展示了一个表格小部件（左下角），显示了图形中汇总的案例。右侧栏过滤表格中的案例。

## 显示数据

Table and tree widgets support the display and manipulation of tabular and hierarchical data, respectively. More arbitrary data visualization, such as statistical plots, can be drawn within a GUI window. All the toolkits we discuss have some means to embed R's graphics.

表格小部件和树小部件分别支持表格数据和层次数据的显示与操作。更多任意的数据可视化，例如统计图，可以在 GUI 窗口中绘制。我们讨论的所有工具包都有某种方式来嵌入 R 的图形。

### Tabular display

### 表格显示

A _table widget_ shows tabular data, such as a data frame, in which each column has a specific data type and cell-rendering strategy. Table widgets handle the display, sorting, and selection of records from a dataset. Depending on the configuration of the widget, cells may be editable. Figure 1.6 shows a table widget in a Spotfire web player demonstration.

_表格小部件_ 显示表格数据，例如数据框，其中每个列都有特定的数据类型和单元格渲染策略。表格小部件处理来自数据集的记录的显示、排序和选择。根据小部件的配置，单元格可能是可编辑的。Figure 1.6 展示了 Spotfire Web 播放器演示中的一个表格小部件。

### Tree widgets

### 树小部件

So far, we have seen how list boxes display homogeneous vectors of data, and how table widgets display tabular data, such as that in a data frame. Other widgets support the display of more complex data structures. If the data has a hierarchical structure, then a tree widget may be appropriate for its display. Examples of hierarchical data in R are directory structures, the components of a list, or class hierarchies. The object browser in JGR uses a tree widget to show the components of the objects in a user session (Figure 1.7). The root node of the tree is the “data” folder, and each data object in the global workspace is treated as an offspring of this root node. For the data frame iraq, its variables are considered as offspring of the data frame. In this case these variables have no further offspring, as indicated by the “page” icon.

到目前为止，我们已经了解列表框如何显示同质数据向量，以及表格小部件如何显示表格数据，例如数据框中的数据。其他小部件支持显示更复杂的数据结构。如果数据具有层次结构，则树小部件可能适合其显示。R 中层次数据的示例包括目录结构、列表的组件或类层次结构。JGR 中的对象浏览器使用树小部件来显示用户会话中对象的组件（Figure 1.7）。树的根节点是“data”文件夹，全局工作区中的每个数据对象都被视为该根节点的后代。对于数据框 iraq，其变量被视为数据框的后代。在这种情况下，这些变量没有更多的后代，如“page”图标所示。

## Displaying and editing text

## 显示和编辑文本

The letter P in WIMP stands for “pointer,” so it is not surprising that WIMP GUIs are designed around the pointing device. The keyboard is generally relegated to a secondary role, in part because it is difficult to type and move the mouse at the same time. For statistical GUIs, especially when integrating with the command-line interface of R, the flexibility afforded by arbitrary text entry is essential for any moderately complex GUI. Toolkits generally provide separate widgets for text entry depending on whether the editor supplies a single line or multiple lines.

WIMP 中的字母 P 代表“指针”，因此 WIMP GUI 围绕指针设计并不奇怪。键盘通常被置于次要地位，部分原因是难以同时打字和移动鼠标。对于统计 GUI，尤其是与 R 的命令行界面集成时，任意文本输入提供的灵活性对于任何中等复杂度的 GUI 都是必不可少的。工具包通常根据编辑器提供单行还是多行，为文本输入提供不同的小部件。

### Single lines of text

### 单行文本

A text-entry widget for editing a single line of text is found in the KDE print dialog (Figure 1.2). It specifies the page range. Specifying a complex page range, which might include gaps, would require a complex point-and-click interface. In order to avoid complicating the GUI for a feature that is rarely useful, a simple language has been developed for specifying page ranges. There is overhead involved in the parsing and validation of such a language, but it is still preferable to the alternative.

用于编辑单行文本的文本输入小部件出现在 KDE 打印对话框中（Figure 1.2）。它指定页面范围。指定可能包含间隔的复杂页面范围将需要复杂的点击式界面。为了避免为一个很少有用的功能使 GUI 复杂化，已经开发出一种用于指定页面范围的简单语言。解析和验证这种语言涉及开销，但这仍然优于替代方案。

### Text-editing boxes

### 文本编辑框

Figure 1.8 shows three multiline text entries in an Rcmdr window. It provides an R console and status message area. The “Output Window” demonstrates the utility of formatting attributes. In this case, attributes specify the color of the commands, so that the input can be distinguished from the output.

Figure 1.8 显示了 Rcmdr 窗口中的三个多行文本输入。它提供了一个 R 控制台和状态消息区域。“输出窗口”展示了格式属性的实用性。在这种情况下，属性指定命令的颜色，以便可以将输入与输出区分开。

### Guides and feedback

### 指南和反馈

Some widgets display information but do not respond to user input. Their main purpose is to guide the user through the GUI and to display feedback and status messages. Communicating application status, such as during

有些小部件显示信息但不响应用户输入。它们的主要目的是引导用户浏览 GUI 并显示反馈和状态消息。在

![](img/b954c997605e3b9e63bd4fa3699aae4a_32_0.png)

Figure 1.7: The object browser in the JGR GUI uses a tree widget to display the possibly hierarchical nature of R objects.

Figure 1.7: JGR GUI 中的对象浏览器使用树小部件来显示 R 对象可能的层次性质。

long-running calculations or when errors occur, is an often overlooked but critically important feature of any effective GUI.

长时间计算期间或发生错误时传达应用程序状态，是任何有效 GUI 一个常被忽视但至关重要的功能。

### Labels

### 标签

A label is a widget for placing text into a GUI that is typically not intended for editing, or even for selecting with a mouse. The main role of a label is to describe another component of the GUI. Most toolkits support rich text in labels. Figure 1.8 shows labels marked in red and blue in tcltk.

标签是一种用于在 GUI 中放置文本的小部件，通常不打算编辑，甚至不打算用鼠标选择。标签的主要作用是描述 GUI 的另一个组件。大多数工具包在标签中支持富文本。Figure 1.8 显示了 tcltk 中标记为红色和蓝色的标签。

### Status bars

### 状态栏

A statusbar displays general status messages, as well as feedback on actions initiated by the user, such as progress or errors. Messages replace the previous message and may disappear after a certain period of time. In the traditional document-oriented GUI, statusbars are placed at the bottom.

状态栏显示一般状态消息，以及用户发起的操作的反馈，例如进度或错误。消息会替换之前的消息，并可能在一段时间后消失。在传统的面向文档的 GUI 中，状态栏位于底部。

Related to status bars are info bars or alert boxes, which allow a programmer to display a transient message dialog that emerges from either the top or bottom of the application window. An example is the Firefox dialog that asks whether Firefox should remember a password entered on the previous page. It appears just below the toolbar and disappears automatically as the user continues to browse.

与状态栏相关的是信息栏或警告框，它们允许程序员显示一个短暂的消息对话框，该对话框从应用程序窗口的顶部或底部弹出。一个示例是 Firefox 对话框，询问 Firefox 是否应记住上一页输入的密码。它出现在工具栏下方，并在用户继续浏览时自动消失。

### Tooltips

### 工具提示

A tooltip is a small window that is displayed when a user hovers the mouse over a tooltip-enabled widget. Tooltips are an embellishment for providing extra information about a particular piece of content displayed by a widget. A common use case is to guide new users of a GUI. Many toolkits support the display of interactive hypertext in a tooltip, which allows the user to request additional details.

工具提示是当用户将鼠标悬停在启用工具提示的小部件上时显示的一个小窗口。工具提示是一种装饰，用于提供关于小部件显示的特定内容的额外信息。常见用例是引导 GUI 的新用户。许多工具包支持在工具提示中显示交互式超文本，这允许用户请求更多详细信息。

### Progress bars

### 进度条

A progress bar indicates progress on a particular task, which may or may not be bounded. A bounded progress bar usually reports progress in terms of percentage completed. Progress bars should be familiar, as they are often displayed during software installation and while downloading a file. For long-running statistical procedures they can give useful feedback that something is happening.

进度条指示特定任务的进度，该进度可能有界也可能无界。有界进度条通常以完成百分比报告进度。进度条应该很熟悉，因为它们通常在软件安装和文件下载期间显示。对于长时间运行的统计过程，它们可以提供有用的反馈，表明有事情正在发生。

## 1.4 Containers

## 1.4 容器

The KDE print dialog of Figure 1.2 contains many of the widgets we discussed in the previous section. Before we can create such a dialog, we need to discuss the positioning of widgets on the screen. This process is called widget layout.

Figure 1.2 中的 KDE 打印对话框包含我们在上一节讨论过的许多小部件。在创建这样的对话框之前，我们需要讨论屏幕上小部件的定位。此过程称为小部件布局。

A layout emerges from the organization of the widgets into a hierarchy, in which a parent widget positions its children within its allocated space. The top-level window is parentless and forms the root of the hierarchy. A parent visually contains its children and thus is usually called a container. This design is natural, because almost every GUI has a hierarchical layout. It is easy to apply a different layout strategy to each region of a GUI, and when a parent is added or removed from the GUI, so are its children.

布局源于将小部件组织成层次结构，其中父小部件在其分配的空间内定位其子项。顶级窗口没有父级，并构成层次结构的根。父级在视觉上包含其子项，因此通常称为容器。这种设计很自然，因为几乎每个 GUI 都有层次布局。可以轻松地为 GUI 的每个区域应用不同的布局策略，并且当父级从 GUI 中添加或删除时，其子项也是如此。

It is sometimes tempting for novices to assign simply a fixed position and dimensions for every widget in a GUI. However, such static layouts do not scale well to changes in the state of the application or simply changes in the window size dictated by the window manager. Thus, it is strongly encouraged to delegate the responsibility of layout to a layout manager, which dynamically calculates the layout as constraints change. Depending on the toolkit, the layout manager might be the container itself, or it might be a separate object to which the container delegates.

初学者有时会想为 GUI 中的每个小部件简单地分配固定位置和尺寸。然而，这种静态布局不能很好地适应应用程序状态的变化，或者窗口管理器规定的窗口大小的变化。因此，强烈建议将布局责任委托给布局管理器，它会在约束变化时动态计算布局。取决于工具包，布局管理器可能是容器本身，也可能是容器委托的单独对象。

Regardless, the type of layout is generally orthogonal to the type of container. For example, a container might draw a border around its children, and this would be independent of how its children are laid out. The rest of this section is divided into two parts: container widgets and layout algorithms. We will continually refer back to the KDE print dialog example as we proceed.

无论如何，布局类型通常与容器类型独立。例如，容器可能在其子项周围绘制边框，这与其子项的布局方式无关。本节的其余部分分为两部分：容器小部件和布局算法。在继续进行时，我们将不断回到 KDE 打印对话框示例。

### Top-level windows

### 顶级窗口

The top-level window of a GUI is the root of the container hierarchy. All other widgets are contained within it. The conventional main application window will consist of a menubar, a toolbar and a status bar. The primary content of the window is inserted between the toolbar and the status bar, in an area known as the client area or content area. In the case of a dialog, the content usually appears above a row of buttons, each of which represents a possible response. The print dialog conforms to the dialog convention. The print options fill the content area, and there is a row of buttons at the bottom for issuing a response, such as "Print."

GUI 的顶级窗口是容器层次结构的根。所有其他小部件都包含在其中。传统的主应用程序窗口将由菜单栏、工具栏和状态栏组成。窗口的主要内容插入在工具栏和状态栏之间，在一个称为客户区或内容区的区域中。在对话框的情况下，内容通常出现在一排按钮上方，每个按钮代表一个可能的响应。打印对话框符合对话框惯例。打印选项填充内容区域，底部有一排按钮用于发出响应，例如“打印。”

A window is typically decorated with a title and buttons to iconify, maximize, or close. In the case of the print dialog, the top-level window is entitled "Print – KDE." Besides the text of the title, the decorations are generally the domain of the window manager (often part of the operating system). The application controls the contents of the window.

窗口通常带有标题以及用于最小化、最大化或关闭的按钮进行装饰。在打印对话框的情况下，顶级窗口的标题为“Print – KDE”。除了标题文本外，装饰通常由窗口管理器（通常是操作系统的一部分）管辖。应用程序控制窗口的内容。

Once a window is shown, its dimensions are managed by the user, through the window manager. Thus, the programmer must size the window before it becomes visible. This is often referred to as the "default"

一旦窗口显示，其尺寸将通过窗口管理器由用户管理。因此，程序员必须在窗口可见之前设置其大小。这通常被称为“默认”


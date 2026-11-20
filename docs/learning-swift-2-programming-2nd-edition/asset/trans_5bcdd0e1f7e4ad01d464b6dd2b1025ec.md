

## 表格视图

我们在屏幕底部有这个表格，它存储与之前学习会话相关的数据。要更新该表格，必须使用随表格提供的一些基本表格代理方法。最简单的做法是设置标题。当我们获得更多数据时，希望在标题中显示它——例如“2 个学习会话”来指示总学习会话数。

添加以下方法，它来自表格视图，因为我们正在采用其协议：

单击此处查看代码图片

```swift
func tableView(tableView: UITableView,
    titleForHeaderInSection section: Int) -> String? {
    let sessionCount = StudySessionManager.sharedInstance.sessions.count
    var sessionsPlural = "s"
    if sessionCount == 1 {
        sessionsPlural = ""
    }
    return "\(sessionCount) study session\(sessionsPlural)"
}
```

方法 tableView: titleForHeaderInSection: section 将作为表格的主标题，因为我们只有一个部分。我们设置该标题的文本，但有一个注意事项。我们希望获得单词“session”的复数形式。此方法返回一个字符串可选值，因为你可以返回想要显示在标题中的文本。当然，因为它是可选值，如果你想要空白标题，可以返回 nil，或者只需返回一个空字符串。

既然说到部分，我们应该将此表格的部分数量设置为总共一个部分：

单击此处查看代码图片

```swift
func numberOfSectionsInTableView(tableView: UITableView) -> Int {
    return 1
}
```

我们只是使用表格可用的方法来设置表格中的部分数量。如果我们是一个更复杂的应用，可以在表格中设置部分，并在此处设置部分数量。既然这不是我们想要实现的，我们就不会这样做。

我们还需要知道每个部分中有多少行，因此我们将向 StudySessionManager 查询这些答案。我们当然必须使用内置方法来回答我们正在尝试渲染的表格的这个问题。当表格想要知道会有多少行时，它会查看此方法：

单击此处查看代码图片

```swift
func tableView(tableView: UITableView,
    numberOfRowsInSection section: Int) -> Int {
    return StudySessionManager.sharedInstance.sessions.count
}
```

在告诉表格每个部分中会有多少行时，在我们的情况中，我们想知道总共有多少行，因为我们只有一个部分。

最终且最重要的是，该方法告诉表格在当前单元格索引处渲染哪个单元格：

单击此处查看代码图片

```swift
func tableView(tableView: UITableView,
    cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
    let cell = studySessionTable.dequeueReusableCellWithIdentifier("studySessionCell")!
    let dateDiff = NSDate().timeIntervalSince1970 - StudySessionManager.sharedInstance.sessions[indexPath.row].createdAt
    var formattedTime = NSDateComponentsFormatter().stringFromTimeInterval(dateDiff)!
    if formattedTime.rangeOfString(":") == nil {
        formattedTime = "\(formattedTime) seconds ago"
    } else {
        formattedTime = "\(formattedTime) ago"
    }
    cell.textLabel?.text = formattedTime
    return cell
}
```

当表格需要知道如何渲染当前单元格、该单元格中包含什么文本以及其他详细信息时，会调用此方法。在我们的情况中，我们决定格式化自该学习会话创建以来的时间，并以一种不错的小格式显示该时间。如果数字仅为秒，我们只显示这些秒。如果时间也包含分钟，我们显示秒和分钟，并更改措辞以使其更合理。我们在这里使用新的 NSDateComponentsFormatter 进行一些日期功夫，这使得格式化日期变得容易得多。要获取已过去的时间量，我们取自 1970 年的时间戳（自 1970 年以来的秒数；参见 Unix 时间），我们将其用作当前时间，并减去创建该会话的时间。通过减去这两个数字，我们应该得到自该会话创建以来已过去的时间。

最后要做的是正确格式化该时间，我们使用 `stringFromTimeInterval` 来完成。此方法几乎神奇地为我们处理一切。只要你以正确的格式将正确的数据传递给此方法，它就可以几乎神奇地返回一个格式良好的字符串。在此方法结束时，必须返回你创建的单元格，以便库可以将其放入其所属的表格中。要记住的一件事是，如果你有成百上千行，Apple 并不会一次性渲染所有这些行；相反，它只渲染可见的行，以保持事物整洁并快速运行。还要注意，在添加此方法后，我们已经消除了所有错误。

此时你可以运行你的应用，你会注意到你有一个功能齐全的学习计时器。随意将其用于你自己的学习。另外，请务必玩转不同的方面，随心所欲地自定义应用。如果你能添加一个用户可以自行设置的自定义时间，那将很棒。另外，如果用户可以设置目标——例如，如果他想完成十个学习会话——当他做到时祝贺他。

## 摘要

在本章中，你学习了如何制作一个基本应用，在此过程中了解了表格视图和不同的协议。你学习了如何使用代码设置按钮样式以使其美观。你了解了约束，以及如何确保你的应用无论在什么设备上都看起来很棒。你还学习了如何使用一些较新的库来格式化时间。

## 索引

### 符号

- &（与符号）
  - 按位与，115-116
  - 按引用调用函数，50
  - 值下溢/上溢，119-120
- <<（按位左移运算符），118
- >>（按位右移运算符），118
- ^（插入符号），按位异或，117
- /* */（注释），8
- &&（双与符号），与运算符，24
- ==（双等号），相等运算符，121, 149
- //（双正斜杠），注释，8
- ||（双竖线），或运算符，24
- ...（省略号）
  - 闭区间，19
  - 可变参数，49-50
- =（等号），赋值运算符，122
- !（感叹号），可选项，13-15
- @objc 属性，145-146
- |（竖线），按位或，116-117
- +（加号），连接字符串，11
- ?（问号），可选项，9, 12
- ..<（范围运算符），半开区间，20
- ;（分号），6
- []（方括号表示法）
  - 数组元素，访问，33-34
  - 字典，访问，37
  - 字典值，设置，37
- () 语法，字符串中的变量，10-11
- ~（波浪号），按位非，114-115
- _（下划线）
  - 外部函数参数，48
  - 数字中，10
- 0b 前缀，113

### A

- 访问修饰符，属性访问修饰符，71
- 访问
  - 通过下标访问类，110
  - 访问数组中的元素，33-34, 110-111
  - 通过 for 循环访问索引，21-22
  - 访问枚举中的原始值，60-61
  - 通过 for 循环访问字符串，21
  - 元组，15
  - 访问字典中的值，37-39, 111
- 添加
  - 向游戏添加背景图像，89-91
  - 添加约束，209-211
  - 向数组添加元素，34
  - 向字典添加值，37
- 与符号（&）
  - 按位与，115-116
  - 按引用调用函数，50
  - 值下溢/上溢，119-120
- 锚点，设置，91-92
- 与运算符
  - 按位操作，115-116
  - 双与符号（&&），24
- 动画
  - 碰撞检测，176-180
  - 基于物理的游戏中的动画，197-198
  - 使用 SKAction 类，180-185
- 匿名函数，43
- Any 类型，9-10
- AnyObject 类型，32-33
- AppDelegate 类，136
- append() 方法，32, 34
- AppKit，205
- ApplicationDelegate，176
- 应用
  - 添加约束，209-211
  - 单视图应用程序，206-207
  - Storyboard，205
  - 用户界面
    - 连接到代码，211-212
    - 创建，208-209
    - 为其编写代码，212-218
- ARC（自动引用计数），99-100
  - 强引用循环，100-102
    - 在闭包中，104-106
  - unowned 关键字，102-104
  - weak 关键字，102
- 参数。另请参阅 参数
  - 调用函数，44-46
  - 在闭包中，97
- 数组
  - AnyObject 类型在数组中，32-33
  - 连接，34
  - 声明，31-32
    - 使用泛型，155-157
  - 元素
    - 访问，33-34, 110-111
    - 插入，34
    - 迭代，35
    - 预填充，35


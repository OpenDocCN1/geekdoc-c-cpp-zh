
### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 6 章对应的文件夹。

## 配方：构建更好的文本编辑器（第二部分）

从 iOS 6 开始，文本视图和文本字段支持带属性的文本字符串（即支持样式而不仅仅是纯文本的字符串）。这使你能够创建功能丰富、支持多种字体、样式和颜色的文本视图和字段。

在 iOS 7 之前，除了简单样式之外，大部分此类功能都严重依赖 Core Text。借助 Text Kit，这种支持得到了简化并扩展。对于简单的文本编辑器，只需很少的工作即可添加对基本样式的支持：粗体、斜体和下划线。

### 启用带属性的文本

要处理样式请求，你必须更改一个标志，使文本视图能够处理带属性的（换言之，带样式的）文本。将 allowsEditingTextAttributes 属性设置为 YES。这样做之后，会发生几件事：

-   文本视图开始更新其 attributedText 属性。此属性使你能够将文本视图的内容作为带属性的字符串检索。
-   该视图开始响应一系列特殊的 UIResponder 方法，这些方法会为选中文本切换粗体、斜体和下划线。这些方法将在下一节中详细说明。
-   该视图的交互式用户界面菜单开始显示新选项，允许用户使用粗体、斜体和下划线为当前选择设置样式。

### 控制属性

在 iOS 6 中，NSObject 提供了控制若干文本属性的方法。这些方法旨在供 UIResponder 子类使用，并且是 UIResponderStandardEditActions 非正式协议的一部分。该协议为 iOS 用户界面声明了常见的编辑命令。

我们关注的方法包括 toggleBoldface:、toggleItalics: 和 toggleUnderline:。这三个方法会将样式应用于当前文本选择；如果样式已经应用，则将其移除。

要允许这些更新，你只需告诉响应者（在本例中是一个文本视图）启用文本属性编辑。相关的文本视图或文本字段会完成所有繁重的工作。你只需使用栏按钮操作即可实现这些调用。

配方 6-8 演示了如何将这些功能构建到你的 iOS 应用程序中。图 6-8 展示了本配方构建的界面。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_277_0.png)

图 6-8 UIResponderStandardEditActions 协议定义了常见的文本编辑命令，你可以将它们封装到用户界面中。键盘附件视图除了提供自动出现在系统菜单中的 BIU 选项外，还提供了一键访问。附件视图允许你全选（Sel），或应用（或移除）粗体（B）、斜体（I）和下划线（U）。

### 其他响应者功能

注意附件栏上的 Sel 选项，它位于 BIU（粗体、斜体和下划线）选项的左侧。这个栏按钮通过用于样式切换的同一 UIResponderStandardEditActions 协议添加了“全选”功能。编辑方法包括以下内容：

-   copy:、cut:、delete: 和 paste: 用于基本编辑
-   select: 和 selectAll: 用于选择
-   toggleBoldface:、toggleItalics: 和 toggleUnderline: 用于样式更新

该协议还允许你通过 makeTextWritingDirectionLeftToRight: 和 makeTextWritingDirectionRightToLeft: 方法控制书写方向。

## 配方 6-8 增强文本编辑器

```objc
// Handy bar button macros
#define BARBUTTON_TITLE(TITLE, SELECTOR) { [UIBarButtonItem alloc] \
initWithTitle:TITLE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR}
#define BARBUTTON_TARGET(TARGET, TITLE, SELECTOR) \
{[UIBarButtonItem alloc] initWithTitle:TITLE \
style:UIBarButtonItemStylePlain target:TARGET action:SELECTOR}
#define SYSBARBUTTON_ITEM(ITEM, SELECTOR) {[UIBarButtonItem alloc] \
initWithBarButtonSystemItem:ITEM target:self action:SELECTOR}
#define SYSBARBUTTON_SYSTEMITEM(ITEM, TARGET, SELECTOR) \
{[UIBarButtonItem alloc] initWithBarButtonSystemItem:ITEM \
target:TARGET action:SELECTOR}
```

```objc
// Choose which items to enable and disable on the toolbar
- (void)loadAccessoryView
{
    NSMutableArray *items = [NSMutableArray array];

    BOOL canUndo = [textView.undoManager canUndo];
    UIBarButtonItem *undoItem = SYSBARBUTTON_SYSTEMITEM(
        UIBarButtonSystemItemUndo, self, @selector(undo));
    undoItem.enabled = canUndo;
    [items addObject:undoItem];
```

```objc
    BOOL canRedo = [textView.undoManager canRedo];
    UIBarButtonItem *redoItem = SYSBARBUTTON_SYSTEMITEM(
        UIBarButtonSystemItemRedo, self, @selector(redo));
    redoItem.enabled = canRedo;
    [items addObject:redoItem];
```

```objc
    // Add select all
    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TARGET(textView, @"Sel", @selector(selectAll:))];
```

```objc
    // Add style buttons
    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TARGET(textView,
        @"B", @selector(toggleBoldface:))];
    [items addObject:BARBUTTON_TARGET(textView,
        @"I", @selector(toggleItalics:))];
    [items addObject:BARBUTTON_TARGET(textView,
        @"U", @selector(toggleUnderline:))];

    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TITLE(@"Done", @selector(leaveKeyboardMode))];

    toolbar.items = items;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 6 章对应的文件夹。

## 配方：文本输入过滤

有时你可能希望确保用户只输入某个字符子集。例如，你可能想创建一个仅接受数字、不处理字母的文本字段。虽然你可以使用谓词将最终输入与正则表达式进行匹配测试（NSPredicate 类的 MATCH 运算符支持正则表达式值，并在配方 6-10 中进行了演示），但对于过滤数据，在输入每个新字符时将其与合法字符集进行检查会更容易。

UITextField 委托可以在输入这些字符时捕获它们，并决定是否将每个字符添加到活动文本字段中。可选的 textField:shouldChangeCharactersInRange:replacementString: 委托方法返回 YES 以允许新输入的字符，或返回 NO 以不允许它（或它们）。实际上，它是逐字符工作的，在用户每次敲击键盘后调用。然而，在 iOS 5 支持剪贴板的情况下，当文本粘贴到文本字段时，替换字符串理论上可能更长。

配方 6-9 会在新字符串中查找任何不允许的字符。当找到这些字符时，它会拒绝该输入，使文本字段保持未编辑状态。它会完全拒绝粘贴混合了允许和不允许字符的文本。

本配方考虑了四种场景：仅字母的文本输入、数字、带允许小数点的数字，以及字母数字混合字符。你可以根据需要使用任何合法字符集来调整此示例。

第三种输入类型，即带小数点的数字，使用了一个小技巧来确保只输入一个小数点。一旦它在关联的文本字段中发现句点字符，它就会将其接受的字符集从包含句点的集合切换为不包含句点的集合。用户可以通过粘贴绕过这一点。即使你认为用户不太可能这样做，也要针对这种可能性进行设计。通过重写文本字段的 canPerformAction:withSender: 方法，专门排除此操作，从而禁止粘贴。

以下代码片段确保用户无法粘贴到文本字段中。当被查询 paste: 操作时，它返回 no。类似的保护措施在字段有可选文本（hasText）时提供选择（select 和 select all）。cut 和 copy 选项要求用户选择包含有效的非空选择范围：

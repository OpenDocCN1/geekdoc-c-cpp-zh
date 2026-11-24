

## 9. RGtk2: 使用数据模型的小部件

```
[1] "Lorem ipsum dolor sit amet ..."
```

insert 方法将在指定迭代器处插入文本：

```
buffer$insert(bounds$start, "prefix")
```

delete 方法将删除两个迭代器之间的文本。一个重要的观察是，我们始终将实际迭代器（即列表的 iter 组件）传递给上述方法。传递原始列表将不起作用。

接下来，我们介绍用于更新迭代器的方法。我们可以将迭代器向前或向后移动，在特定类型的地标处停止。支持的地标包括字符（forwardChar、forwardChars、backwardChar 和 backwardChars）、单词（forwardWordEnd 和 backwardWordStart）以及句子（backwardSentenceStart 和 forwardSentenceEnd）。还有各种方法，例如 insideWord，用于确定迭代器的文本上下文。示例 9.11 展示了上述方法的一些用法，特别是这些方法如何更新迭代器而不是返回一个新迭代器。

### 示例 9.11：查找用户单击的单词

此示例展示了如何找到与鼠标单击对应的迭代器。在回调中，我们获取鼠标按钮按下事件的 X 和 Y 坐标，找到相应的迭代器，并检索周围的单词：

```
gSignalConnect(view, "button-press-event",
 f=function(view, event, ...) {
 start <- view$getIterAtLocation(event$getX(),
 event$getY())$iter
 end <- start$copy()
 start$backwardWordStart()
 end$forwardWordEnd()
 val <- start$getText(end)
 print(val)
 return(FALSE) # call next handler
 })
```

### 标记

文本标记跟踪文档中相对于其他文本的位置，并在缓冲区修改后保留。我们可以将标记视为夹在两个字符之间的不可见对象。一个示例是文本光标，其位置由标记表示。

标记按名称标识。我们检索名为 "insert" 的光标标记：

```
insert <- buffer$getMark("insert")
```

要访问标记处的文本，我们需要相应的迭代器：

```
insert_iter <- buffer$getIterAtMark(insert)$iter
bounds_start$getText(insert_iter)
```

```
[1] "Lorem ipsum dolor sit amet ..."
```

标记具有 "left" 或 "right" 的重力，默认为 "right"。如果在具有右重力的标记处插入文本，则标记会移动到插入末尾。具有左重力的标记不会移动。如果将其与文本光标的行为联系起来，这很直观，文本光标具有右重力。出于显而易见的原因，当用户通过键入插入文本时，光标始终会前进。我们以编程方式演示这一点：

```
insert_iter$getOffset()
```

```
[1] 36
```

```
buffer$insert(insert_iter, "at insertion point")
buffer$getIterAtMark(insert)$iter$getOffset()
```

```
[1] 54
```

自定义标记使用其名称、重力和位置创建。我们为文档开头创建一个：

```
mark <- buffer$createMark(mark.name = "start",
                      where = buffer$getStartIter()$iter,
                      left.gravity = TRUE)
```

如果将 left.gravity 设置为 "TRUE"，则在插入文本时迭代器不会移动。

### 标签

标签是放置在文本缓冲区特定区域上的注释。要创建标签，我们调用 createTag 方法，该方法为要应用于文本的每个属性接受一个参数。在这里，我们创建三个标签：一个用于粗体文本，一个用于斜体文本，一个用于大号文本：

```
tag_bold <- buffer$createTag(tag.name="bold",
         weight=PangoWeight["bold"])
tag_emph <- buffer$createTag(tag.name="emph",
         style=PangoStyle["italic"])
tag_large <- buffer$createTag(tag.name="large",
         font="Serif normal 18")
```

接下来，我们将标签与一个或多个文本区域关联：

```
iter <- buffer$getBounds()
buffer$applyTag(tag_bold, iter$start, iter$end) # iters update
buffer$applyTagByName("emph", iter$start, iter$end)
```

### 选择和剪贴板

选择由文本缓冲区定义为 "insert" 和 "selection_bound" 标记之间的区域。虽然我们可以直接移动标记，但调用 selectRange 更高效且更方便。在这里，我们选择第一个单词：

```
start_iter <- buffer$getStartIter()$iter
end_iter <- start_iter$copy(); end_iter$forwardWordEnd()
buffer$selectRange(start_iter, end_iter)
```

GtkTextBuffer 提供了一些用于与剪贴板交互的便捷方法：copyClipboard、cutClipboard 和 pasteClipboard。要使用这些方法，我们首先需要一个剪贴板对象：

```
clipboard <- gtkClipboardGet()
```

然后，例如，我们可以复制所选文本（第一个单词）并将其粘贴到末尾：

```
buffer$copyClipboard(clipboard)
buffer$pasteClipboard(clipboard,
override.location = buffer$getEndIter()$iter,
default.editable = TRUE)
```

default.editable 参数指示粘贴的文本应可编辑。如果我们将 NULL 传递给 override.location 参数，插入将发生在光标处。

### 插入非文本项目

如果需要，我们可以将图像和/或小部件插入文本缓冲区。insertPixbuf 方法将插入一个 GdkPixbuf 对象。缓冲区会将图像计为一个字符，尽管 getText 显然不会返回图像。

任意子小部件（如按钮）也可以插入。首先，我们必须使用 createChildAnchor 在文本缓冲区中创建一个锚点：

```
anchor <- buffer$createChildAnchor(buffer$getEndIter()$iter)
```

要添加小部件，我们调用 textview 方法 addChildAtAnchor：

```
button <- gtkButton("click me")
view$addChildAtAnchor(button, anchor)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_211_0.png)

图 9.7：使用 gtkTextView 小部件实现的基本 R 终端。

### 示例 9.12：一个简单的命令行界面

此示例展示了如何使用 textview 小部件创建一个简单的命令行界面（图 9.7）。虽然很少有统计应用程序会包含命令行小部件，但该示例很熟悉，并展示了该小部件的几个不同但有用的方面。

我们首先定义 textview 小部件并检索其缓冲区。然后我们为缓冲区指定等宽字体：

```
view <- gtkTextView()
buffer <- view$getBuffer()
font <- pangoFontDescriptionFromString("Monospace")
view$modifyFont(font) # widget wide
```

我们将使用几个格式标签，如下定义。我们不需要将标签对象作为工作区中的变量，因为我们稍后将按名称引用它们。

```
buffer$createTag(tag.name = "cmdInput")
buffer$createTag(tag.name = "cmdOutput",
weight = PangoWeight["bold"])
buffer$createTag(tag.name = "cmdError",
weight = PangoStyle["italic"], foreground = "red")
buffer$createTag(tag.name = "uneditable", editable = FALSE)
```

我们定义一个标记来指示新输入命令的开始；另一个标记跟踪缓冲区的末尾。

```
start_cmd <- buffer$createMark("start_cmd",
buffer$getStartIter()$iter,
left.gravity = TRUE)
bufferEnd <- buffer$createMark("bufferEnd",
buffer$getEndIter()$iter)
```

需要两种类型的提示：一种用于输入新命令，另一种用于续行。此函数根据其参数添加其中一种：

```
add_prompt <- function(obj, prompt = c("prompt", "continue"),
                       set_mark = TRUE)
{
  prompt <- match.arg(prompt)
  prompt <- getOption(prompt)
  end_iter <- obj$getEndIter()
  obj$insert(end_iter$iter, prompt)
  if(set_mark)
  {
    obj$moveMarkByName("start_cmd", end_iter$iter)
    obj$applyTagByName("uneditable", obj$getStartIter()$iter,
                       end_iter$iter)
  }
}
add_prompt(buffer) ## place an initial prompt
```

此辅助方法将命令的输出写入文本缓冲区：

```
add_output <- function(obj, output, tag_name = "cmdOutput") {
  end_iter <- obj$getEndIter()
  if(length(output) > 0)
  {
    apply(output, function(i) {
      obj$insertWithTagsByName(end_iter$iter, i, tag_name)
      obj$insert(end_iter$iter, "\n", len=-1)
    })
  }
}
```

我们没有安排截断大输出，但这将是一个不错的补充。通过传入标签名称，我们可以指定这是正常输出还是错误消息。

下一个函数使用 start_cmd 标记和缓冲区末尾来提取当前命令。"regex" 用于解析多行命令。

```
find_cmd <- function(obj) {
  end_iter <- obj$getEndIter()
  start_iter <- obj$getIterAtMark(start_cmd)
  cmd <- obj$getText(start_iter$iter, end_iter$iter, TRUE)
  regex <- paste("\n", getOption("continue"), "] ", sep = "")
  cmd <- unlist(strsplit(cmd, regex))
  cmd
}
```

以下函数获取当前命令并使用 evaluate 包对其进行求值。它使用一个技巧（涉及 grep！）来区分不完整的命令和真正的语法错误。

```
require(evaluate)
eval_cmd <- function(view, cmd) {
  buffer <- view$getBuffer()
  out <- try(evaluate::evaluate(cmd, .GlobalEnv),
```


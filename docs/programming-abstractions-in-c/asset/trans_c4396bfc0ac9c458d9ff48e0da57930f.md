

最后一步是更改缓冲区结构中的光标字段，使其也指向新单元，从而得到以下配置：

![](img/0b1a45d6f24e03accf8c3b950de16661_599_0.png)

当程序从 insertCharacter 方法返回时，临时变量 cp 会被释放，从而得到以下最终缓冲区状态：

![](img/0b1a45d6f24e03accf8c3b950de16661_599_1.png)

这表示缓冲区的内容

A B C D

insertCharacter 方法的以下实现是对前几个图中所示非正式步骤的简单 C++ 代码翻译：

```
void EditorBuffer::insertCharacter(char ch) {
    Cell *cp = new Cell;
    cp->ch = ch;
    cp->link = cursor->link;
    cursor->link = cp;
    cursor = cp;
}
```

由于该方法内部没有循环，insertCharacter 方法现在以常数时间运行。

## 链表缓冲区中的删除

要删除链表中的一个单元，只需将其从指针链中移除即可。假设缓冲区的当前内容为

A B C

其图形表示如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_600_0.png)

删除光标后的字符意味着你需要消除包含 B 的单元，方法是更改包含 A 的单元的 link 字段，使其指向后面的下一个字符。要找到该字符，你需要从当前单元沿 link 字段继续，直到下一个 link 字段。因此必要的语句是

```
cursor->link = cursor->link->link;
```

执行此语句后，缓冲区处于以下状态：

![](img/0b1a45d6f24e03accf8c3b950de16661_600_1.png)

由于包含 B 的单元不再可通过链表结构访问，因此调用 delete 释放其存储是良好的策略，如 deleteCharacter 的以下实现所示：

```
void EditorBuffer::deleteCharacter() {
    if (cursor->link != NULL) {
        Cell *oldCell = cursor->link;
        cursor->link = cursor->link->link;
        delete oldCell;
    }
}
```

请注意，你需要一个像 oldCell 这样的变量来保存即将释放的单元的指针副本，同时调整链指针。如果不保存此值，调用 delete 时将无法引用该单元。

## 链表表示中的光标移动

EditorBuffer 类的其余操作只是移动光标。你将如何在链表缓冲区中实现这些操作？其中两个操作——moveCursorForward 和 moveCursorToStart——在链表模型中很容易执行。例如，要向前移动光标，你只需从当前单元获取 link 字段，并通过将其存储在缓冲区的 cursor 字段中使该指针成为新的当前单元。完成此操作所需的语句只是

```
cursor = cursor->link;
```

例如，假设编辑器缓冲区包含

![](img/0b1a45d6f24e03accf8c3b950de16661_601_0.png)

光标位于开头，如所示。缓冲区的列表结构图则为

![](img/0b1a45d6f24e03accf8c3b950de16661_601_1.png)

执行 moveCursorForward 操作的结果为

![](img/0b1a45d6f24e03accf8c3b950de16661_601_2.png)

当然，当到达缓冲区末尾时，你将无法再向前移动。moveCursorForward 的实现必须检查这种情况，因此完整的方法定义如下：

```
void EditorBuffer::moveCursorForward() {
    if (cursor->link != NULL) {
        cursor = cursor->link;
    }
}
```

将光标移动到缓冲区开头同样容易。无论光标在哪里，你都可以通过将 start 字段复制到 cursor 字段，始终将其恢复到缓冲区开头。因此，moveCursorToStart 的实现只是

```
void EditorBuffer::moveCursorToStart() {
    cursor = start;
}
```

然而，moveCursorBackward 和 moveCursorToEnd 操作更复杂。例如，假设光标位于包含字符 ABC 的缓冲区末尾，而你想向后移动一个位置。在其图形表示中，缓冲区如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_602_0.png)

鉴于 EditorBuffer 的结构，没有常数时间策略来备份指针。问题在于，根据你所能看到的信息，你没有简单的方法来找出哪个单元位于当前单元之前。指针允许你从指针沿链向其指向的对象，但无法反转方向。仅给定一个单元的地址，就不可能找出哪些单元指向它。就指针图而言，这种限制的效果是，你可以从箭头基部的点移动到箭头指向的单元，但绝不能从箭头返回其基部。

在缓冲区的列表结构表示中，你必须根据缓冲区结构本身可见的数据来实现每个操作，该结构包含 start 和 cursor 指针。仅查看 cursor 字段并沿从该位置可访问的链进行跟踪似乎不太有希望，因为该链上可到达的唯一单元是缓冲区中的最后一个单元。然而，start 指针让你可以访问整个链表链。同时，你显然需要考虑 cursor 字段的值，因为你需要从该位置向后移动。

在放弃希望之前，你需要认识到找到当前单元之前的单元是可能的。只是无法以常数时间完成。如果你从缓冲区开头开始，沿链跟踪所有单元，你最终会遇到一个单元，其 link 字段指向与 EditorBuffer 本身中的 cursor 字段相同的单元。这个单元必须是列表中的前一个单元。找到它后，你只需将 EditorBuffer 中的 cursor 字段更改为指向该单元，这将产生向后移动光标的效果。

通过跟踪链接指针，一次一个单元地遍历链表中的值是一种非常常见的操作，通常称为遍历或走读列表。要遍历表示缓冲区的列表，你首先声明一个指针变量并将其初始化为列表的开头。因此，在此示例中，你可以写

```
Cell *cp = start;
```

要找到光标前面的字符，你希望沿列表向下走，只要 cp 的 link 字段与 cursor 不匹配，就通过每个 link 字段将 cp 从一个单元移动到下一个单元。因此，你可以继续代码，添加以下 while 循环：

```
Cell *cp = start;
while (cp->link != cursor) {
    cp = cp->link;
}
```

当 while 循环退出时，cp 被设置为光标前的单元。与向前移动一样，你需要保护此循环，防止其尝试移出缓冲区的限制，因此 moveCursorBackward 的完整代码如下：

```
void EditorBuffer::moveCursorBackward() {
    Cell *cp = start;
    if (cursor != start) {
        while (cp->link != cursor) {
            cp = cp->link;
        }
        cursor = cp;
    }
}
```

出于完全相同的原因，你可以通过遍历整个链表直到检测到 NULL 指针来实现 moveCursorToEnd，如以下代码所示：

```
void EditorBuffer::moveCursorToEnd() {
    while (cursor->link != NULL) {
        cursor = cursor->link;
    }
}
```

## 链表模式

专业 C++ 程序员可能会使用 `for` 循环而不是 `while` 来实现 `moveCursorBackward`。在 C++ 中，每当你有一个重复操作，可以轻松指定初始化、用于判断是否继续的测试以及从一个周期移动到下一个周期的排序操作时，首选的迭代结构是 `for` 循环，它允许你将所有这些想法放在一个地方。在 `moveCursorBackward` 示例中，你拥有所有三个部分，因此可能会将内部循环编码如下：

```
for (cp = start; cp->link != cursor; cp = cp->link) {
    /* Empty */
}
```

关于这个循环首先要注意的是，循环体根本不执行任何操作。`for` 循环完全是为了对指针变量 `cp` 产生影响而执行，没有其他操作需要执行。在 C++ 中，这种情况出人意料地经常出现。虽然你可以通过在 `for` 标题行末尾加上分号来表示空循环体，但本文将始终包含注释以强调循环体没有效果，如本示例所示。

由于 `for` 循环在处理链表时非常有用，因此识别用于操作列表结构的标准 `for` 循环模式非常重要。在 C++ 程序中，遍历链表的模式在概念上类似于遍历数组元素的模式。如你所知，对有效大小为 `n` 的数组中的每个元素执行操作的模式如下：

```
for (int i = 0; i < n; i++) {
    ... code using a[i] ...
}
```

对于链表，相应的习惯用法是

```
for (Cell *cp = list; cp != NULL; cp = cp->link) {
    ... code using cp ...
}
```


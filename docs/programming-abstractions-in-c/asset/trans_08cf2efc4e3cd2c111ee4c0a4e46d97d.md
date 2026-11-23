

## 完成缓冲区实现

完整的 EditorBuffer 类包含三个尚未实现的操作：构造函数、析构函数和 showContents 方法。在构造函数中，唯一的麻烦是你需要记住哨兵单元的存在。代码必须分配即使在空缓冲区中也存在的哨兵单元。不过，一旦记住这个细节，代码就相当简单了。

```
EditorBuffer::EditorBuffer() {
    start = cursor = new Cell;
    start->link = NULL;
}
```

析构函数的实现稍微微妙一些。当析构函数被调用时，它负责释放类分配的任何内存，其中包括链表链中的每个单元。鉴于前面讨论的 for 循环惯用法，你可能会想将该循环编写如下：

```
for (Cell *cp = start; cp != NULL; cp = cp->link) {
    delete cp;
}
```

![](img/0b1a45d6f24e03accf8c3b950de16661_605_0.png)

这里的问题是，代码试图在每个块被释放后使用该块内的 link 指针。一旦你对指向记录的指针调用 delete，就不再允许查看该记录内部。这样做很可能导致错误。为避免此问题，你需要在释放每个单元的同时，在单独的变量中保持在列表中的位置；本质上，你需要一个立足点。因此，~EditorBuffer 的正确代码稍微复杂一些，形式如下：

```
EditorBuffer::~EditorBuffer() {
    Cell *cp = start;
    while (cp != NULL) {
        Cell *next = cp->link;
        delete cp;
        cp = next;
    }
}
```

缓冲区类的链表实现完整代码出现在图 13-8 中。

### 图 13-8 基于列表的编辑器缓冲区实现

```
/* File: ListBuffer.cpp
 * This file implements the EditorBuffer class using a linked
 * list to represent the buffer.
 */
#include <iostream>
#include "buffer.h"
using namespace std;

/*
 * Implementation notes: EditorBuffer constructor
 * ----------------------------------------------
 * This function initializes an empty editor buffer represented as a
 * linked list. In this representation (which is described in more detail
 * in the buffer.h file), the empty buffer contains a dummy cell whose
 * data field is never used. The constructor must therefore allocate this
 * dummy cell and set the internal pointers correctly.
 */
EditorBuffer::EditorBuffer() {
   start = cursor = new Cell;
   start->link = NULL;
}

/*
 * Implementation notes: EditorBuffer destructor
 * ---------------------------------------------
 * The destructor must delete every cell in the buffer. Note that the loop
 * structure is not exactly the standard for loop pattern for processing
 * every cell within a linked list. The complication that forces this
 * change is that the body of the loop can't free the current cell and
 * later have the for loop use the link field of that cell to move to
 * the next one. To avoid this problem, this implementation copies the
 * link pointer before calling delete.
 */
EditorBuffer::~EditorBuffer() {
   Cell *cp = start;
   while (cp != NULL) {
      Cell *next = cp->link;
      delete cp;
      cp = next;
   }
}
```

### 图 13-8 基于列表的编辑器缓冲区实现（续）

```
/* Implementation notes: moveCursor methods
 * The four methods that move the cursor have different time complexities
 * because the structure of a linked list is asymmetrical with respect to
 * moving backward and forward.  The moveCursorForward and moveCursorToStart
 * methods operate in constant time.  By contrast, the moveCursorBackward
 * and moveCursorToEnd methods each require a loop that runs in linear time.
 */
void EditorBuffer::moveCursorForward() {
    if (cursor->link != NULL) cursor = cursor->link;
}

void EditorBuffer::moveCursorBackward() {
    Cell *cp = start;
    if (cursor != start) {
        while (cp->link != cursor) {
            cp = cp->link;
        }
        cursor = cp;
    }
}

void EditorBuffer::moveCursorToStart() {
    cursor = start;
}

void EditorBuffer::moveCursorToEnd() {
    while (cursor->link != NULL) {
        cursor = cursor->link;
    }
}

/* Implementation notes: insertCharacter
 * The steps required to insert a new character are:
 * 1. Allocate a new cell and put the new character in it.
 * 2. Copy the pointer indicating the rest of the list into the link.
 * 3. Update the link in the current cell to point to the new one.
 * 4. Move the cursor forward over the inserted character.
 */
void EditorBuffer::insertCharacter(char ch) {
    Cell *cp = new Cell;
    cp->ch = ch;
    cp->link = cursor->link;
    cursor->link = cp;
    cursor = cp;
}
```

### 图 13-8 基于列表的编辑器缓冲区实现（续）

```
/*
 * Implementation notes: deleteCharacter
 *
 * The steps necessary to delete a character are:
 * 1. Remove the current cell by pointing to its successor.
 * 2. Free the cell to reclaim the memory.
 */
void EditorBuffer::deleteCharacter() {
   if (cursor->link != NULL) {
      Cell *oldCell = cursor->link;
      cursor->link = cursor->link->link;
      delete oldCell;
   }
}
/*
 * Implementation notes: showContents
 *
 * The first for loop uses the standard linked-list pattern to loop through
 * the cells in the linked list.  The second loop marks the cursor position.
 */
void EditorBuffer::showContents() {
   for (Cell *cp = start->link; cp != NULL; cp = cp->link) {
      cout << ' ' << cp->ch;
   }
   cout << endl;
   for (Cell *cp = start; cp != cursor; cp = cp->link) {
      cout << " ";
   }
   cout << " ^" << endl;
}
```

## 链表缓冲区的计算复杂度

从前一节的讨论中，可以轻松地向复杂度表中添加另一列，显示作为缓冲区中字符数函数的基本编辑操作的成本。包含所有三种实现数据的新表出现在表 13-4 中。

不幸的是，链表结构表示的表中仍然包含两个 O(N) 操作：moveCursorBackward 和 moveCursorToEnd。这种表示的问题是，link 指针对实施强加了一个首选方向：向前移动很容易，因为指针沿着向前方向移动。

表 13-4 三种缓冲区模型的计算复杂度

| 操作 | 数组 | 栈 | 链表 |
|---|---|---|---|
| moveCursorForward | O(1) | O(1) | O(1) |
| moveCursorBackward | O(1) | O(1) | O(N) |
| moveCursorToStart | O(1) | O(N) | O(1) |
| moveCursorToEnd | O(1) | O(N) | O(N) |
| insertCharacter | O(N) | O(1) | O(1) |
| deleteCharacter | O(N) | O(1) | O(1) |

## 双向链表

好消息是这个问题很容易解决。为了绕过链接只能单向运行的问题，你只需要使指针对称。除了每个单元中指示下一个单元的指针外，你还可以包含一个指向前一个单元的指针。由此产生的结构称为 *双向链表*。

双向链表中的每个单元都有两个链接字段，一个 *prev* 字段指向前一个单元，一个 *next* 字段指向下一个单元。出于在实现基本操作时会变得清晰的原因，如果哨兵单元的 *prev* 字段指向缓冲区末尾，并且最后一个单元的 *next* 字段指回哨兵单元，那么操作结构会简化。

如果使用此设计，缓冲区的双向链表表示如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_609_0.png)

此图中有相当多的指针，这使得容易混淆。另一方面，该结构拥有你实现每个基本编辑操作所需的所有信息，且均可在常数时间内完成。然而，实际实现被留作练习，以便你可以加深对链表的理解。


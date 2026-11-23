

### 图 13.4 基于数组的编辑器缓冲区实现（续）

```cpp
/*
 * Implementation notes: insertCharacter and deleteCharacter
 * Each of the functions that inserts or deletes characters must shift
 * all subsequent characters in the array, either to make room for new
 * insertions or to close up space left by deletions.
 */
void EditorBuffer::insertCharacter(char ch) {
   if (length == capacity) expandCapacity();
   for (int i = length; i > cursor; i--) {
      array[i] = array[i - 1];
   }
   array[cursor] = ch;
   length++;
   cursor++;
}

void EditorBuffer::deleteCharacter() {
   if (cursor < length) {
      for (int i = cursor + 1; i < length; i++) {
         array[i - 1] = array[i];
      }
      length--;
   }
}

/*
 * Implementation notes: showContents
 * This method prints the contents of the buffer with one space between
 * each character to leave room for a caret on the next line to indicate
 * the position of the cursor.
 */
void EditorBuffer::showContents() {
   for (int i = 0; i < length; i++) {
      cout << ' ' << array[i];
   }
   cout << endl;
   cout << string(2 * cursor, ' ') << "^" << endl;
}
```

The extra space in the array, however, is entirely at the end. To insert a character in the middle, you need to make room for that character at the current position of the cursor. The only way to get that space is to shift the remaining characters one position to the right, leaving the buffer structure in the following state:

然而，数组中的额外空间完全位于末尾。要在中间插入字符，需要在光标当前位置为该字符腾出空间。获得该空间的唯一方法是将剩余字符向右移动一位，使缓冲区结构处于以下状态：

![](img/0b1a45d6f24e03accf8c3b950de16661_585_0.png)

The resulting gap in the array gives you the space you need to insert the x, after which the cursor advances so that it follows the newly inserted character, leaving the following configuration:

数组中由此产生的间隙为你提供了插入 x 所需的空间，之后光标前进，紧跟在新插入的字符之后，留下以下配置：

![](img/0b1a45d6f24e03accf8c3b950de16661_585_1.png)

The deleteCharacter operation is similar in that it requires a loop to close the gap left by the deleted character.

deleteCharacter 操作类似，它需要一个循环来关闭被删除字符留下的间隙。

## 基于数组的编辑器的计算复杂度

In order to establish a baseline for comparison with other representations, it is important to determine the computational complexity of the array-based implementation of the editor. As usual, the goal of the complexity analysis is to understand how the execution time required for the editing operations varies qualitatively as a function of the problem size. In the editor example, the number of characters in the buffer is the best measure of problem size. For the editor buffer, you therefore need to determine how the size of the buffer affects the running time of each of the editing operations.

为了与其他表示方式进行比较建立基准，确定编辑器基于数组的实现的计算复杂度非常重要。像往常一样，复杂度分析的目标是了解编辑操作所需的执行时间如何作为问题大小的函数定性变化。在编辑器示例中，缓冲区中的字符数是衡量问题大小的最佳指标。因此，对于编辑器缓冲区，你需要确定缓冲区的大小如何影响每个编辑操作的运行时间。

For the array-based implementation, the easiest operations to understand are the ones that move the cursor. As an example, the method moveCursorForward has the following implementation:

对于基于数组的实现，最容易理解的操作是移动光标的操作。例如，方法 moveCursorForward 具有以下实现：

```cpp
void EditorBuffer::moveCursorForward() {
    if (cursor < length) cursor++;
}
```

Even though the method checks the length of the buffer, it doesn't take long to realize that the execution time of the method is independent of the buffer length. This method executes precisely the same operations no matter how long the buffer is: there is one test and, in almost all cases, one increment operation. Because the execution time is independent of N, the moveCursorForward operation runs in O(1) time. The same analysis holds for the other operations that move the cursor, none of which involve any operations that depend on the length of the buffer.

尽管该方法检查缓冲区的长度，但不难意识到该方法的执行时间与缓冲区长度无关。无论缓冲区有多长，该方法都执行完全相同的操作：有一次测试，并且在几乎所有情况下，有一次递增操作。因为执行时间与 N 无关，moveCursorForward 操作在 O(1) 时间内运行。同样的分析适用于其他移动光标的操作，这些操作都不涉及任何依赖于缓冲区长度的操作。

But what about insertCharacter? In the array-based implementation of the EditorBuffer class, the insertCharacter method contains the following for loop:

但是 insertCharacter 呢？在 EditorBuffer 类的基于数组的实现中，insertCharacter 方法包含以下 for 循环：

```cpp
for (int i = length; i > cursor; i--) {
    array[i] = array[i - 1];
}
```

If you insert a character at the end of the buffer, this method runs pretty quickly, because there is no need to shift characters to make room for the new one. On the other hand, if you insert a character at the beginning of the buffer, every character in the buffer must be shifted one position rightward in the array. Thus, in the worst case, the running time for insertCharacter is proportional to the number of characters in the buffer and is therefore O(N). Because the deleteCharacter operation has a similar structure, its complexity is also O(N). The computational complexities for each of the editor operations appear in Table 13-2.

如果在缓冲区末尾插入字符，该方法运行速度相当快，因为不需要移动字符来为新字符腾出空间。另一方面，如果在缓冲区开头插入字符，缓冲区中的每个字符都必须在数组中向右移动一位。因此，在最坏情况下，insertCharacter 的运行时间与缓冲区中的字符数成正比，因此是 O(N)。因为 deleteCharacter 操作具有类似的结构，其复杂度也是 O(N)。每个编辑器操作的计算复杂度见表 13-2。

The fact that the last two operations in the table require linear time has important performance implications for the editor program. If an editor uses arrays to represent its internal buffer, it will start to run more slowly as the number of characters in the buffer becomes large. Because this problem seems serious, it makes sense to explore other representational possibilities.

表中最后两个操作需要线性时间，这一事实对编辑器程序有重要的性能影响。如果编辑器使用数组来表示其内部缓冲区，那么当缓冲区中的字符数量变大时，它将开始运行得更慢。由于这个问题似乎很严重，探索其他表示可能性是有意义的。

| 操作 | 数组 |
|---|---|
| moveCursorForward | O(1) |
| moveCursorBackward | O(1) |
| moveCursorToStart | O(1) |
| moveCursorToEnd | O(1) |
| insertCharacter | O(N) |
| deleteCharacter | O(N) |

## 13.4 基于栈的实现

The problem with the array implementation of the editor buffer is that insertions and deletions run slowly when they occur near the beginning of the buffer. When those same operations are applied at the end of the buffer, they run relatively quickly because there is no need to shift the characters in the internal array. This property suggests an approach to making things faster: force all insertions and deletions to occur at the end of the buffer. While this approach is completely impractical from the user's point of view, it does contain the seed of a workable idea.

编辑器缓冲区基于数组的实现的问题是，当插入和删除发生在缓冲区开头附近时，它们运行缓慢。当将相同的操作应用于缓冲区末尾时，它们运行相对较快，因为不需要移动内部数组中的字符。这一特性暗示了一种加快速度的方法：强制所有插入和删除都发生在缓冲区末尾。虽然从用户的角度来看，这种方法完全不切实际，但它确实包含一个可行想法的雏形。

The key insight necessary to make insertions and deletions faster is that you can divide the buffer at the cursor boundary and store the characters before and after the cursor in separate structures. Because all changes to the buffer occur at the cursor position, each of those structures behaves like a stack and can be represented by the CharStack class introduced in Chapter 12. The characters that precede the cursor are pushed on one stack so that the beginning of the buffer is at the base of the stack and the character just before the pointer is at the top. The characters after the cursor are stored in the opposite direction, with the end of the buffer at the base of the stack and the character just after the pointer at the top.

使插入和删除更快所需的关键洞察是，你可以在光标边界处划分缓冲区，并将光标前后的字符存储在单独的结构中。因为对缓冲区的所有更改都发生在光标位置，这些结构中的每一个都表现得像一个栈，并可以由第 12 章中介绍的 CharStack 类表示。光标前的字符被压入一个栈中，使得缓冲区的开头位于栈底，而指针前的字符位于栈顶。光标后的字符以相反方向存储，缓冲区的末尾位于栈底，而指针后的字符位于栈顶。

The best way to illustrate this structure is with a diagram. Suppose that the buffer contains the string

说明此结构的最佳方法是使用图表。假设缓冲区包含字符串

![](img/0b1a45d6f24e03accf8c3b950de16661_587_0.png)

with the cursor sitting between the two L characters as shown. The two-stack representation of the buffer looks like this:

光标位于两个 L 字符之间，如图所示。缓冲区的双栈表示如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_587_1.png)

To read the contents of the buffer, it is necessary to read up the characters in the before stack and then down the characters in the after stack, as indicated by the arrow.

要读取缓冲区的内容，有必要先向上读取 before 栈中的字符，然后向下读取 after 栈中的字符，如箭头所示。

### 定义私有数据结构

Using this strategy, the instance variables for a buffer object are simply a pair of stacks, one to hold the characters before the cursor and another to hold the ones that come after it. For the stack-based buffer, the bufferpriv.h file declares only the two instance variables shown in Figure 13-5. Note that the cursor is not explicitly represented in this model but is instead simply the boundary between the two stacks.

使用此策略，缓冲区对象的实例变量只是一对栈，一个用于保存光标前的字符，另一个用于保存光标后的字符。对于基于栈的缓冲区，bufferpriv.h 文件仅声明图 13-5 所示的两个实例变量。请注意，光标在此模型中没有显式表示，而是仅仅是两个栈之间的边界。

### 图 13-5 基于栈的编辑器的 bufferpriv.h 内容

```cpp
/*
 * File: bufferpriv.h
 *
 * This file contains the private section of the EditorBuffer
 * class for the stack-based editor.
 */
/*
 * Implementation notes: Buffer data structure
 *
 * In the stack-based buffer model, the characters are stored in two
 * stacks. Characters before the cursor are stored in a stack named
 * "before"; characters after the cursor are stored in a stack named
 * "after". In each case, the characters closest to the cursor are
 * closer to the top of the stack. The advantage of this
 * representation is that insertion and deletion at the current
 * cursor position occurs in constant time.
 */
private:
/* Instance variables */
CharStack before;   /* Stack of characters before the cursor */
CharStack after;    /* Stack of characters after the cursor */
/* Make it illegal to copy editor buffers */
EditorBuffer(const EditorBuffer & value) { }
const EditorBuffer & operator=(const EditorBuffer & rhs) { return *this; }
```

### 实现缓冲区操作

In the stack model, implementing most of the operations for the editor is surprisingly easy. For example, moving backward consists of popping a character from the *before* stack and pushing it back on the *after* stack. Moving forward is entirely symmetrical. Inserting a character consists of pushing that character on the *before* stack. Deleting a character consists of popping a character from the *after* stack and throwing it away.

在栈模型中，实现编辑器的大多数操作出乎意料地容易。例如，向后移动包括从 *前* 栈弹出一个字符并将其推回 *后* 栈。向前移动完全是对称的。插入字符包括将该字符推入 *前* 栈。删除字符包括从 *后* 栈弹出一个字符并将其丢弃。

This conceptual outline makes it easy to write the code for the stack-based editor, which appears in Figure 13-6. Four of the commands—`insertCharacter`, `deleteCharacter`, `moveCursorForward`, and `moveCursorBackward`—contain no loops and therefore clearly run in constant time because the stack operations they call are themselves constant-time operations.

这种概念大纲使编写基于栈的编辑器的代码变得容易，代码出现在图 13-6 中。四个命令—`insertCharacter`、`deleteCharacter`、`moveCursorForward` 和 `moveCursorBackward`—不包含循环，因此显然在常数时间内运行，因为它们调用的栈操作本身也是常数时间操作。


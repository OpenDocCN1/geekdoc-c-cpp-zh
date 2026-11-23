
要存储栈元素，`charstackpriv.h` 文件的新版本需要跟踪多个变量。最重要的是，它需要一个指向动态数组的指针，该数组包含 `CharStack` 中的所有字符。它还需要跟踪已分配给该数组的元素数量，以便实现可以判断栈何时空间不足并需要重新分配其内部存储。由于该值指示数组在当前配置下可以存储多少个字符，它通常被称为动态数组的 `capacity`。最后，重要的是要记住，数组通常包含的字符少于其容量允许的数量。因此，该数据结构需要包含一个跟踪有效大小的变量。在私有部分中包含这三个实例变量，使得可以使用不比数组操作更复杂的方法来实现栈操作。修订后的 `charstackpriv.h` 文件的内容见图 12-4，相关实现见图 12-5。

![](img/0b1a45d6f24e03accf8c3b950de16661_548_0.png)

## 图 12-5 CharStack 类的实现

```
/*
 * File: charstack.cpp
 *
 * This file implements the CharStack class.
 */
#include "charstack.h"
#include "error.h"
#include "namespace.h"
/*
 * Constant: INITIAL_CAPACITY
 *
 * This constant defines the initial allocated size of the dynamic
 * array used to hold the elements. If the stack grows beyond its
 * capacity, the implementation doubles the allocated size.
 */
const int INITIAL_CAPACITY = 10;
/*
 * Implementation notes: CharStack constructor
 * ------------------------------------------
 * The constructor must allocate the array storage for the stack elements
 * and initialize the fields of the object.
 */
CharStack::CharStack() {
 capacity = INITIAL_CAPACITY;
 array = new char[capacity];
 count = 0;
}
/*
 * Implementation notes: ~CharStack
 * -------------------------------
 * The destructor frees any heap memory allocated by the class, which
 * is just the dynamic array of elements.
 */
CharStack::~CharStack() {
 delete[] array;
}
int CharStack::size() {
 return count;
}
bool CharStack::isEmpty() {
 return count == 0;
}
void CharStack::clear() {
 count = 0;
}
```

## 图 12-5 CharStack 类的实现（续）

```
/* Implementation notes: push
 * This function must first check to see whether there is enough room for
 * the character and expand the array storage if necessary.
 */
void CharStack::push(char ch) {
   if (count == capacity) expandCapacity();
   array[count++] = ch;
}

/* Implementation notes: pop, peek
 * These functions must check for an empty stack and report an
 * error if there is no top element.
 */
char CharStack::pop() {
   if (isEmpty()) error("pop: Attempting to pop an empty stack");
   return array[--count];
}

char CharStack::peek() {
   if (isEmpty()) error("peek: Attempting to peek at an empty stack");
   return array[count - 1];
}

/* Implementation notes: expandCapacity
 * This private method doubles the capacity of the elements array whenever
 * it runs out of space. To do so, it must copy the pointer to the old
 * array, allocate a new array with twice the capacity, copy the characters
 * from the old array to the new one, and finally free the old storage.
 */
void CharStack::expandCapacity() {
   char *oldarray = array;
   capacity *= 2;
   array = new char[capacity];
   for (int i = 0; i < count; i++) {
      array[i] = oldarray[i];
   }
   delete[] oldarray;
}
```

更有趣的变化发生在 `push` 方法中，该方法将新字符添加到栈顶。只要字符有空间，该方法就会将字符存储在第一个未使用的数组位置并递增 `count` 字段。只有当数组中没有剩余空间时，事情才会变得棘手。

在图 12-5 所示的实现中，`push` 方法将扩展动态数组的任务委托给私有方法 `expandCapacity`，其形式如下：

```
void CharStack::expandCapacity() {
    char *oldArray = array;
    capacity *= 2;
    array = new char[capacity];
    for (int i = 0; i < count; i++) {
        array[i] = oldArray[i];
    }
    delete[] oldArray;
}
```

从代码可以看出，`expandCapacity` 方法首先保存指向旧数组的指针。然后它分配一个容量是现有数组两倍的新数组，将旧数组中的所有字符复制到新数组中，最后释放旧数组的存储空间。

值得一提的另一个方法是析构函数，至少原因在于这是你见过的第一个析构函数。大多数析构函数的主要职责是释放类分配的任何堆内存。`expandCapacity` 方法确保每次数组扩展时都会释放旧存储空间。当 `CharStack` 准备被回收时，指向堆存储的唯一指针是存储在地址在实例变量 `array` 中的动态数组。因此，析构函数的实现如下：

```
CharStack::~CharStack() {
    delete[] array;
}
```

C++ 中使用析构函数并非解决内存分配问题的神奇方法。正如 `charstack.cpp` 实现所清楚表明的，你仍然需要密切关注内存管理，并确保实现释放其分配的任何堆内存。使用析构函数的优势在于，内存管理的复杂性对客户端是隐藏的。客户端可以声明一个 `CharStack`，使用一段时间，然后就不再关心它。`CharStack` 类的实现会在字符栈超出作用域后立即负责释放其使用的内存。

## CharStack 类的计算复杂度

在分析集合类的性能时，最重要的问题是每个操作的运行时间如何随集合中值的数量而变化。对于 `CharStack` 类，大多数方法都在常数时间内运行。唯一受栈大小影响的方法是 `push` 方法，它偶尔需要扩展数组的容量。

在本书到目前为止，复杂度分析一直关注特定算法在最坏情况下的表现。如果 `push` 操作需要扩展栈的容量，则该调用将在线性时间内运行，因此似乎 `push` 在最坏情况下的计算复杂度必须是 $O(N)$。然而，一个重要特征使得 `push` 操作不同于传统复杂度分析中出现的其他操作：最坏情况不可能每次都发生。特别是，如果向栈中压入一个项目触发了扩展，使得该特定调用在 $O(N)$ 时间内运行，那么压入下一个项目的成本保证为 $O(1)$，因为容量已经扩展。因此，在这种情况下，将扩展成本分摊到所有受益的 `push` 操作上是合理的。这种复杂度测量风格称为 **摊还分析**。

为了使此过程更易于理解，如果将 `push` 操作重复 $N$ 次（其中 $N$ 是某个大数），计算其总成本是有用的。无论是否扩展栈，每个 `push` 操作都会产生一些成本。如果使用希腊字母 $\alpha$ 表示该固定成本，则压入 $N$ 个项目的总固定成本为 $\alpha N$。然而，实现有时需要扩展内部数组的容量，这是一个线性时间操作，其成本为某个常数 $\beta$ 乘以栈上的字符数。就总运行时间而言，最坏的情况是扩展发生在最后一个周期。在这种情况下，最后一次 `push` 操作会产生额外的 $\beta N$ 成本。鉴于 `expandCapacity` 始终将数组大小加倍，当栈大小为 $N$ 的一半、四分之一等等时，容量也必须扩展。因此，压入 $N$ 个项目的总成本由以下公式给出：

```
total time = \alpha N + \beta (N/2 + N/4 + N/8 + ...)
```

平均时间只是这个总数除以 $N$，如下所示：

```
average time = \alpha + \beta (1 + 1/2 + 1/4 + 1/8 + ...)
```

尽管括号内的和取决于 $N$，但总和永远不会大于 2，这意味着平均时间受常数值 $\alpha + 2\beta$ 限制，因此是 $O(1)$。

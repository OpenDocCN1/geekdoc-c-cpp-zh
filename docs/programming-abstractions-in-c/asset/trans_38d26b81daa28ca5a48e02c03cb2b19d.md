

### 图 14-10 列表队列的 queueimpl.cpp 文件内容（续）

```cpp
/* Implementation notes: enqueue
 *
 * This method allocates a new list cell and chains it in at the tail of
 * the queue. If the queue is currently empty, the new cell must also
 * become the head pointer in the queue.
 */
template <typename ValueType>
void Queue<ValueType>::enqueue(ValueType elem) {
    Cell *cell = new Cell;
    cell->data = elem;
    cell->link = NULL;
    if (head == NULL) {
        head = cell;
    } else {
        tail->link = cell;
    }
    tail = cell;
    count++;
}
```

```cpp
/* Implementation notes: dequeue, peek
 *
 * These methods must check for an empty queue and report an error if
 * there is no first element. The dequeue method must also check for
 * the case in which the queue becomes empty and set both the head
 * and tail pointers to NULL.
 */
template <typename ValueType>
ValueType Queue<ValueType>::dequeue() {
    if (isEmpty()) error("dequeue: Attempting to dequeue an empty queue");
    Cell *cell = head;
    ValueType result = cell->data;
    head = cell->link;
    if (head == NULL) tail = NULL;
    count--;
    delete cell;
    return result;
}
```

```cpp
template <typename ValueType>
ValueType Queue<ValueType>::peek() {
    if (isEmpty()) error("peek: Attempting to peek at an empty queue");
    return head->data;
}

#endif
```

**enqueue** 实现必须将空队列作为特殊情况进行检查。如果 **head** 指针是 `NULL`，**enqueue** 必须同时设置 **head** 和 **tail** 指针，使其指向包含新元素的单元格。因此，如果将客户 _A_ 入队到空队列中，**enqueue** 操作结束时指针的内部结构如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_649_0.png)

如果再次调用 **enqueue**，**head** 指针不再是 `NULL`，这意味着实现不再需要为空队列执行特殊情况操作。相反，**enqueue** 实现使用 **tail** 指针查找链表的末尾，并在该位置添加新单元格。例如，如果在客户 _A_ 之后入队客户 _B_，则生成的结构如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_649_1.png)

## 14.5 实现向量

第 5 章介绍的 **Vector** 类是线性结构的另一个示例。在许多方面，**Vector** 类的实现与你在本章中已经看到的栈和队列抽象的实现相似。与这些结构一样，你可以使用多种内部表示来实现向量，这些表示在效率上有所不同，尽管数组是最常见的选择。此外，由于向量必须动态扩展，**Vector** 类的实现必须能够扩展其底层数组的容量，就像栈和队列的基于数组的实现一样。实现 **Vector** 类还会带来一些在栈和队列结构中未出现的新问题：

- **Vector** 类允许客户端插入和删除元素。
- **Vector** 类支持使用方括号进行选择，就像数组一样。

实现这些功能时出现的实现问题将在随后介绍 **vector.h** 接口的各个部分中描述，该接口显示为图 14-11，随后是图 14-12 中的 **vectorpriv.h** 私有部分。

### 图 14-11 Vector 类接口

```cpp
/* File: vector.h
 *
 * This interface exports the Vector template class, which provides an
 * efficient, safe, convenient replacement for the array type in C++.
 */
#ifndef _vector_h
#define _vector_h

/* Class: Vector<ValueType>
 *
 * This class stores an ordered list of values similar to an array. It
 * supports traditional array selection using square brackets, but also
 * supports inserting and deleting elements.
 */
template <typename ValueType>
class Vector {

public:
/* Constructor: Vector
 * Usage: Vector<ValueType> vec;
 *        Vector<ValueType> vec(n, value);
 * ----------------------------------------------------------
 * Initializes an empty vector.
 */
Vector();
Vector(int n, ValueType value = ValueType());

/* Destructor: ~Vector
 * Usage: (usually implicit)
 * ----------------------------------------------------------
 * Frees any heap storage allocated by this vector.
 */
~Vector();

/* Method: size
 * Usage: int nElems = vec.size();
 * ----------------------------------------------------------
 * Returns the number of elements in this vector.
 */
int size();
```

### 图 14-11 Vector 类接口（续）

```cpp
/*
 * Method: isEmpty
 *
 * Usage: if (vec.isEmpty()) . . .
 *
 * Returns true if this vector contains no elements.
 */
bool isEmpty();

/*
 * Method: clear
 *
 * Usage: vec.clear();
 *
 * Removes all elements from this vector.
 */
void clear();

/*
 * Method: get
 *
 * Usage: ValueType val = vec.get(index);
 *
 * Returns the element at the specified index in this vector.  This method
 * signals an error if the index is not in the array range.
 */
ValueType get(int index);

/*
 * Method: set
 *
 * Usage: vec.set(index, value);
 *
 * Replaces the element at the specified index in this vector with a new
 * value.  The previous value at that index is overwritten.  This method
 * signals an error if the index is not in the array range.
 */
void set(int index, ValueType value);

/*
 * Method: insertAt
 *
 * Usage: vec.insertAt(0, value);
 *
 * Inserts the element into this vector before the specified index.  All
 * subsequent elements are shifted one position to the right.  This method
 * signals an error if the index is outside the range from 0 up to and
 * including the length of the vector.
 */
void insertAt(int index, ValueType value);
```

### 图 14-11 Vector 类接口（续）

```cpp
/* Method: removeAt
 * Usage: vec.removeAt(index);
 * --------------------------
 * Removes the element at the specified index from this vector.  All
 * subsequent elements are shifted one position to the left.  This method
 * signals an error if the index is outside the array range.
 */
void removeAt(int index);

/* Method: add
 * Usage: vec.add(value);
 * --------------------
 * Adds a new value to the end of this vector.
 */
void add(ValueType value);

/* Operator: []
 * Usage: vec[index]
 * ------------------
 * Overloads [] to select elements from this vector.  This extension
 * enables the use of traditional array notation to get or set individual
 * elements.  This method signals an error if the index is outside the
 * array range.
 */
ValueType & operator[](int index);

#include "vectorpriv.h"
};

#include "vectorimpl.cpp"

#endif
```

### 图 14-12 vectorpriv.h 文件内容

```cpp
/*
 * File: vectorpriv.h
 *
 * This file contains the private section of the vector.h interface.
 */

/* Implementation notes: Vector data structure
 * The elements of the Vector are stored in a dynamic array of
 * the specified element type. If the space in the array is ever
 * exhausted, the implementation doubles the array capacity.
 */

private:

static const int INITIAL_CAPACITY = 10;

/* Instance variables */
ValueType *array; // A dynamic array of the elements
int capacity; // The allocated size of the array
int count; // The number of elements in use

/* Private method prototypes */

void expandCapacity();

/* Make it illegal to copy vectors */
Vector(const Vector & value) { }
const Vector & operator=(const Vector & rhs) { return *this; }
```

### 支持插入和删除

在任意索引位置插入和删除元素的能力并不特别难以实现，尤其是因为你已经在第 13 章关于编辑器缓冲区的讨论中看到了必要的技术。与基于数组的编辑器缓冲区的情况一样，向 Vector 中插入新元素需要将数组中所有后续元素向前移动。同样，删除元素需要将剩余元素向后移动以填补空缺。这些移位操作由 insertAt 和 removeAt 方法实现，这些方法出现在第 647 页的图 14-13 中。每种操作在最坏情况下都需要 O(N) 时间，最坏情况发生在插入或删除发生在数组开头附近时。


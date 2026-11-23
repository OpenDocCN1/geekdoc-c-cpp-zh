
词。最后一行将 count 初始化为零，以指示栈为空。

堆和栈的内容现在如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_556_0.png)

构造函数随后返回，使对象按图所示进行初始化。

下一次方法调用发生在 for 循环的第一个周期中，此时 i 的值为 0。这个周期会生成对 cstk.push 的调用，其参数等于字符 'A'。再次说明，push 是一个方法调用，因此栈帧将包含指针变量 this 以及参数 ch，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_556_1.png)

鉴于 count 不等于 capacity，此调用非常直接。字符 ch 被复制到动态数组中，并且 count 被递增，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_556_2.png)

`for` 循环的接下来九个周期以相同的方式进行，填满了栈中的可用容量：

![](img/0b1a45d6f24e03accf8c3b950de16661_557_0.png)

此时，对 `cstk.push` 的下一次调用会创建一个栈帧，其中 `count` 等于 `capacity`：

![](img/0b1a45d6f24e03accf8c3b950de16661_557_1.png)

此条件会生成对私有方法 `expandCapacity` 的调用，该方法声明局部变量 `oldArray` 和 `i`。这些变量连同当前对象的指针一起出现在此图顶部的栈帧中：

![](img/0b1a45d6f24e03accf8c3b950de16661_557_2.png)

expandCapacity 的操作足够有趣，有必要更详细地了解该过程。以下几行

```
char *oldArray = array;
capacity *= 2;
char *array = new char[capacity];
```

复制旧数组指针，然后分配一个容量为原始两倍的新动态数组：

![](img/0b1a45d6f24e03accf8c3b950de16661_558_0.png)

然后 for 循环将字符从旧数组复制到新数组中，留下以下配置：

![](img/0b1a45d6f24e03accf8c3b950de16661_558_1.png)

expandCapacity 函数体中的最后一条语句是

```
delete[] oldArray;
```

此语句释放旧数组存储，使内存在 `expandCapacity` 返回后呈现如下状态：

![](img/0b1a45d6f24e03accf8c3b950de16661_559_0.png)

现在数组中有空间了，`push` 方法可以像之前一样运行。`push` 返回后的状态如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_559_1.png)

主程序随后继续遍历字母表的其余部分，当 count 达到 20 时再次将容量翻倍。

此示例中唯一值得注意的其他事件发生在函数 `main` 返回时。此时，变量 `cstk` 超出作用域，这会触发对 `~CharStack` 析构函数的调用。析构函数确保在字符栈生命周期内分配的动态数组存储被返回到堆中。

## 12.4 复制对象

如图 12-4 和 12-5 所示，`CharStack` 类的实现尚未完全完成。只要你始终通过引用传递每个 `CharStack` 对象，并且永远不将一个 `CharStack` 值赋给另一个，一切都会正常工作。但是，如果你的最终代码通过值传递 `CharStack` 或尝试复制现有的 `CharStack`，你的程序可能会以某种不可预测的方式崩溃。

## 浅拷贝与深拷贝的区别

CharStack 类当前实现中问题的关键在于，C++ 对一个对象赋给另一个对象的解释方式，在很多情况下看起来合理，但如果该对象包含任何动态分配的内存，通常会惨遭失败。默认情况下，C++ 通过复制每个实例变量的值来将一个对象赋给另一个对象。如果这些值是常见的数据值——数字、字符等等——复制操作就会完全按照你的意愿执行。但是，如果值是指针，复制指针并不会实际复制底层值。C++ 的默认行为被称为浅拷贝，因为它并不深入表面之下。当你复制包含动态内存的对象时，通常还希望复制底层数据。该过程称为深拷贝。

为了更深刻地认识这个问题的重要性，请考虑如果调用以下代码会发生什么：

```
CharStack s1, s2;
s1.push('A');
s2 = s1;
```

你希望这个程序做的是将 s2 初始化为 s1 的副本，这意味着两个栈都会在独立栈的顶部包含字符 A。如果 C++ 使用深拷贝来初始化 s2，情况正好如此。但是，如果你允许 C++ 使用其默认的浅拷贝技术，执行这些语句几乎肯定会在程序的某个时刻引起问题。

了解这段代码工作原理的最简单方法是绘制一个堆-栈图，显示该语句序列结束时的内存状态。该图如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_560_0.png)

浅拷贝正确复制了 count 和 capacity 字段，但使每个结构中的 array 字段都指向同一个动态数组。如果你从栈 s2 弹出顶部字符，然后推入另一个字符，该操作也会改变 `s1` 的内容，如果栈应该是独立的副本，这不是你想要的。

更糟糕的是，当声明变量 `s1` 和 `s2` 的函数返回时，程序可能会崩溃。当这种情况发生时，两个变量都会超出作用域，每个变量都会触发对 `CharStack` 析构函数的调用。第一个析构函数调用会释放数组，第二个调用会尝试做同样的事情。释放同一块内存两次是非法的，但不能保证 C++ 会检测并报告错误。在某些机器上，第二次调用 `free` 会破坏堆的内部结构，这最终会导致程序失败。

如果你想复制一个 `CharStack`，使副本与原件独立，你需要进行深拷贝，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_561_0.png)

编写深拷贝代码并不难。有趣的挑战在于让 C++ 在你将一个 `CharStack` 赋给另一个时调用该代码。

## 赋值运算符与拷贝构造函数

在 C++ 中，你可以通过重新定义两个方法来更改默认的浅拷贝行为。其中一个方法是赋值运算符。第二个是构造函数的一种特殊形式，称为 `copy constructor`，它从现有对象初始化一个对象。在 C++ 中，赋值运算符仅在你向已存在的对象赋值时才会被调用。每当对象第一次被初始化时，C++ 都会调用拷贝构造函数。

默认情况下，赋值运算符和拷贝构造函数会创建一个浅拷贝，如前一节所述。如果你希望自己的类支持深拷贝，你只需为这两个方法提供新定义，以便同时复制堆中的数据。

在 C++ 中，重写拷贝构造函数和赋值运算符所需的定义充满了细节，如果你尝试从头编写这些定义，很容易出错。在大多数情况下，最好的方法是从已知可行的模式中复制这些方法，然后根据需要对你的类进行必要的更改。例如，为实现深拷贝而必须添加到 charstackpriv.h 文件的定义出现在图 12-7 中。

### 图 12-7 支持 CharStack 类深拷贝所需的定义

```
public:
/*
 * Copy constructor: CharStack
 *
 * Initializes the current object to be a deep copy of the argument.
 */
CharStack(const CharStack & cstk) {
    copyInternalData(cstk);
}

/* Operator: =
 *
 * Usage: s1 = s2;
 *
 * ----------------------------------------------------------
 * Assigns s2 to s1 so that the two stacks function as independent copies.
 * For the CharStack class, this kind of assignment requires making a
 * deep copy that includes the dynamic array.
 */
CharStack & operator=(const CharStack & rhs) {
    if (this != &rhs) {
        delete[] array;
        copyInternalData(rhs);
    }
    return *this;
}

private:

/* Private method: copyInternalData
 *
 * Copies all the data from the CharStack passed as an argument into
 * the current object, including the characters in the dynamic array.
 */
void copyInternalData(const CharStack & cstk) {
    array = new char[cstk.capacity];
    for (int i = 0; i < cstk.count; i++) {
        array[i] = cstk.array[i];
    }
    count = cstk.count;
    capacity = cstk.capacity;
}

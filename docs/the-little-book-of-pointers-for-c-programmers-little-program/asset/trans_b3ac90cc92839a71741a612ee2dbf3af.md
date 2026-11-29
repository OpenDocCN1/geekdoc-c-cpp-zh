
这意味着 *shallow_copy* 队列中的每个数据项（也就是每个结构体内部的 char 指针）都指向*相同的内存位置*，与原始队列中各结构体里的 char 指针一样。这是因为每个被复制结构体中指针的*值*与原始结构体中的指针是同一个值，即*相同的地址*。

因此，如果*源*队列（*original*）中元素 0 的数据指针指向一个起始地址为 0067DC8 的字符串（此处以十六进制表示），那么*被复制*队列（*shallow_copy*）中元素 0 的数据指针也指向起始地址为 0067DC8 的字符串。

![](img/5da56a5669fd4a8f8500f652890826b3_141_0.png)

那么当原始队列被销毁时会发生什么呢？让我们来看看……

```c
do {
    temp = dequeue(&original);
    if (temp != NULL) {
        free(temp->data);
        free(temp);
    }
} while (temp != NULL);
```

这段代码释放了每个结构体中数据指针所引用的字符串的内存。但我的 *shallow_copy* 队列中各结构体里的指针*仍然指向*那块内存。这就是为什么当我在原始队列被销毁*之后*尝试显示浅拷贝中的数据时，最终看到的是垃圾数据。

### 列表复制解决方案

让我们看看能否解决这个问题。下面是我创建并初始化 `deep_copy` 队列的方式：

```c
DeepShallowCopy

temp = original.first;
do {
    temp1 = (LISTITEM*)malloc(sizeof(LISTITEM));
    memcpy(temp1, temp, sizeof(LISTITEM));
    pdata = (char*)malloc(MAXBUFLEN);
    memcpy(pdata, temp->data, MAXBUFLEN);
    temp1->data = pdata;
    enqueue(&deep_copy, temp1);
    temp = temp->next;
} while (temp->next != original.first);
```

这段代码的开头与创建 `shallow_copy` 的代码一样。它使用 `memcpy()` 复制数据。但这一次还有另外一个步骤。这里我把之前声明的 `pdata` 变量用作指向 char 的指针。我分配了一个新的内存块来存放一些字符串数据。为简单起见，我在这里分配 10 个字节，如 `MAXBUFLEN` 常量所定义：

```c
pdata = (char*)malloc(MAXBUFLEN);
memcpy(pdata, temp->data, MAXBUFLEN);
```

然后我制作字符串数据的*新副本*，其地址现在由 `pdata` 引用。最后，我把这个字符串*新副本*的地址赋给我复制出的结构体的数据指针：

```c
temp1->data = pdata;
```

只有在完成这些之后，我才调用 `enqueue()` 把复制出的结构体加入队列，此时它的数据指针已指向字符串数据的一个新副本：

```c
enqueue(&deep_copy, temp1);
```

然后我就可以安全地删除原始队列，并释放这些结构体以及它们的数据指针所指向的字符串所占用的内存——因为我的新队列，那个真正的深拷贝，没有任何指针指向原始队列所引用过的任何数据项。

当我再次运行代码时，你可以看到确实如此：

```text
after deleting the original queue ...
the length of the deep copy queue is 3
data in deep copy queue is '0' at address 0014D7A0
data in deep copy queue is '1' at address 0014D9C0
data in deep copy queue is '2' at address 0014DAD8
```

原始队列被销毁后，深拷贝队列及其所有字符串数据依然完好无损。如果你查看它的数据项的地址，就能清楚地明白为什么会这样。

shallow_copy 中的数据指针引用的字符串地址与原始队列中的相同，而 deep_copy 中的数据指针引用的是原始字符串的副本，这些副本存储在内存中不同的地址上：

```text
data in original queue is '0' at address 00145430
data in original queue is '1' at address 00146088
data in original queue is '2' at address 0014D730

data in deep copy queue is '0' at address 0014D7A0
data in deep copy queue is '1' at address 0014D9C0
data in deep copy queue is '2' at address 0014DAD8

data in shallow copy queue is '0' at address 00145430
data in shallow copy queue is '1' at address 00146088
data in shallow copy queue is '2' at address 0014D730
```

由浅拷贝导致的 bug 可能很难追查。在某些情况下，正如我在这里展示的，你可能*以为*自己在做深拷贝，而实际上被复制列表中各个元素的指针指向的数据与原始列表中的指针相同。

### 错误的内存分配

分配错误数量的内存是灾难的根源。我们之前已经见过这个问题，但它非常重要，值得重复一遍：也就是说，分配内存时你必须确保分配的数量正确。想当然地认为自己知道某些数据需要多少内存是危险的。例如，如果你写了一段代码 `malloc(4)`，它对 4 字节的整数有效，但对 8 字节的 double 就行不通了。

正如第 6 章所解释的，由于数据对齐的方式，结构体的情况会变得更加复杂。改变结构体中字段的顺序，就会改变它所需的内存量。

例如，如果你声明了一个名为 MYSTRUCT 的结构体类型——它包含 24 字节的数据，那么像这样分配内存是不安全的：

```c
p = (MYSTRUCT*)calloc(COUNT, 24)
```

这是因为实际所需的内存量可能取决于结构体中字段的顺序。在某些情况下，你可能需要超过 24 字节的内存。因此，像这样分配内存时，使用 sizeof 运算符会更安全：

```c
p = (MYSTRUCT*)calloc(COUNT, sizeof(MYSTRUCT));
```

这里展示的示例可以在我的 *AddressArithmetic3* 示例程序中找到。如果你记不清这个问题的细节，不妨重新阅读第 6 章中关于数据类型按边界对齐的那些小节。

### 指针强制转换

当你转换一个指针时，你并没有真正改变任何东西。但错误的转换会引发问题。指针可以指向任何东西。但当你需要访问它所指向地址处的实际数据时，你可能需要把指针转换为正确的数据类型。强制转换写在圆括号中，像这样：

```c
p = (MYSTRUCT*)calloc(COUNT, 24);
```

这会把 calloc() 返回的通用指针转换为指向 MYSTRUCT 的指针。

![](img/5da56a5669fd4a8f8500f652890826b3_144_0.png)

### 什么是强制转换？

当你把一个类型转换为另一个类型时，你并没有真正*改变*一个类型为另一个类型。你所做的是给编译器一条指令，告诉它：你知道你要转换的东西将会是你所转换成的那个类型，所以它应该允许你把它当作那个类型来对待。

例如，如果你把指针 *p* 转换为指向某种特定类型的结构体，然后用这个指针去访问该结构的字段，编译器就不应该把它当作错误。

如果不转换指针 *p*，编译器就不知道它指向什么——它只知道这是一个指向*某个东西*的指针。它可能是任何东西。你的强制转换告诉它：它将专门指向一个 MYSTRUCT 结构体。从现在起，确保它确实指向那个东西就是你的责任了。

编译器假定你知道自己在做什么，所以你最好也确保自己真的知道。记住，强制转换并不是什么能把一种类型变成另一种类型的神奇东西。它是给编译器的一条指令，让它允许你把一种类型当作另一种类型来对待。

但如果你接着把 p 指向某个不是 MYSTRUCT 的东西，编译器是不会帮你解决的。你的程序极有可能就直接崩溃了。确保你所转换成的类型正是你的代码实际要使用的类型，这完全取决于你自己。

### 错误的强制转换

有时错误的强制转换可能不会立刻显现出来。例如，回头看看第 3 章的 GenericPointers 示例程序。我必须承认，当我第一次写它的时候，我把强制转换完全弄错了。

我把 gp 声明为通用指针——一个指向 void 的指针——然后我创建了一个字符串数组——指向 char 的指针——名为 words，接着遍历这个数组，在每一步都把 gp 转换为指向 char 的指针 (char*) gp，像这样：

```c
printf("item pointed to by gp is %s\n", *(char*)gp);
gp = (char*)gp + 1;
printf("item pointed to by gp is now %s\n", *(char*)gp);
```

而结果就是这样。

![](img/5da56a5669fd4a8f8500f652890826b3_145_0.png)

那么我哪里做错了吗？

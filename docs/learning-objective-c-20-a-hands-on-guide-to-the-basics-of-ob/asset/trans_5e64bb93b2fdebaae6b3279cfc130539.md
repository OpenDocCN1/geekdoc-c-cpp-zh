

```objc
1 NSMutableArray *displayList = ... // Array of graphic objects
2 GraphicObject *graphicObject;
3
4 NSEnumerator *enumerator =
5 [[NSArray arrayWithArray: displayList] objectEnumerator];
6
7 while ( graphicObject = [enumerator nextObject] )
8 {
9 if ( [graphicObject isBitmap] )
10 {
11 [displayList removeObject: graphicObject];
12 }
13 }
```

第 4 行和第 5 行的语句会创建 displayList 的一个自动释放（不可变）副本，并包含该副本的对象枚举器。然后使用枚举器遍历副本数组，同时对原始集合进行修改。重要的是，正在被枚举的数组（displayList 的副本）在枚举过程中不会被修改。

> Note 可以使用 allObjects 方法获取 NSSet（或 NSMutableSet）中所有对象的数组。可以使用 allValues 方法获取 NSDictionary（或 NSMutableDictionary）中所有对象的数组。在这两种情况下，生成数组中对象的顺序都是不确定的。

下面的示例展示了如何通过枚举原始 displayList 数组并构建一个临时数组（包含应移除的对象）来完成之前的任务：

```
NSMutableArray *displayList = ... // Array of graphic objects

GraphicObject *graphicObject;
NSMutableArray *tmpArray = [NSMutableArray array];

NSEnumerator *enumerator = [displayList objectEnumerator];

// Build an array of objects to remove
while ( graphicObject = [enumerator nextObject] )
{
if ( [graphicObject isBitmap] )
{
[tmpArray addObject: graphicObject];
}
}
```

```
// Remove the objects

[displayList removeObjectsInArray: tmpArray];
```

tmpArray 必须是 NSMutableArray，以便可以向其中添加对象。枚举完成后，可以安全地将 tmpArray 中的对象从 displayList 中移除。

## Fast Enumeration

Objective-C 2.0 添加了一种新语法，称为 for ... in，用于枚举集合。for ... in 结构比基于 NSEnumerator 的传统循环更容易编写且运行速度更快。考虑到这些优势，你应该使用这种语法，而不是基于 NSEnumerator 的 while 循环。但正如你在本节后面将看到的，NSEnumerator 在某些情况下仍然作为辅助类很有用。

for ... in 循环的基本形式是：

```
for ( type loopVariable in expression )
{
    statements
}
```

expression 必须求值为一个对象（通常是某种 Cocoa 集合类），该对象符合 NSFastEnumeration 协议。（如果一个类实现了指定的一组方法，则说明它符合某个协议。协议在第 13 章“Protocols”中介绍。）

当 for ... in 循环执行时，loopVariable 会被设置为集合中的第一个项目，然后执行循环体中的语句。然后对集合中的每个项目依次重复这些步骤。

下面的示例重用了前面各节中的代码，但已重写为使用 for ... in 循环：

```
NSMutableArray *displayList = ... // Array of graphic objects to draw
```

```
for ( GraphicObject *graphicObject in displayList )
{
    [graphicObject draw];
}
```

你也可以使用现有变量作为 for ... in 循环中的循环变量：

```
NSMutableArray *displayList = ... // Array of graphic objects to draw
GraphicObject *graphicObject;
```

```
for ( graphicObject in displayList )
{
    [graphicObject draw];
}
```

关于 for ... in 循环需要注意的一些重要事项：

- 可以使用 `break` 语句跳出循环，或使用 `continue` 语句跳到下一次迭代。
- 如果 `loopVariable` 是在 `for...in` 语句中声明的，那么在循环体外它是未定义的。
- 如果 `loopVariable` 是一个现有变量，在 `for...in` 语句之外声明，那么其在 `for...in` 循环后的值取决于循环如何结束。如果循环正常执行完毕，`loopVariable` 会被设置为 `nil`。
- 如果遇到 `break` 语句，`loopVariable` 将保留在执行 `break` 语句时的值。

Cocoa 集合类 NSArray、NSDictionary 和 NSSet，以及 NSEnumerator，都符合 NSFastEnumeration 协议。为什么是 NSEnumerator？有时，类会提供 NSEnumerator 的子类来执行特殊任务。例如，要按逆序遍历并绘制 displayList，你可以这样做：

```
NSMutableArray *displayList = ...; // Array of graphic objects to draw
for ( GraphicObject *graphicObject in
    [displayList reverseObjectEnumerator] )
{
    [graphicObject draw];
}
```

Fast Enumeration 让你的代码看起来更简洁，但它还提供了几个额外的优势，其中之一是速度。它是“快速”的。它经过优化，执行效率比手写循环更高。它通过有效地内联循环的部分来实现这一点：在底层，它一次请求许多对象，从而消除了许多消息分发或函数调用。

Fast Enumeration 也是安全的，因为它防止你在迭代集合时修改该集合。下面的代码：

```
NSMutableArray *displayList = ...; // Array of graphic objects
for ( GraphicObject *graphicObject in displayList )
{
    if ( [graphicObject isBitmap] )
    {
        [displayList removeObject: graphicObject];
    }
}
```

会导致运行时异常：

```
*** Terminating app due to uncaught exception 'NSGenericException',
reason:
*** Collection <__NSCFArray: 0x1032bD0> was mutated while being enumerated.
```

要修改集合，必须做类似于前一节所示的事情；例如：

```
NSMutableArray *displayList = ... // Array of graphic objects

NSEnumerator *myEnumerator = [displayList objectEnumerator];
NSArray *allTheObjects = [myEnumerator allObjects];

for ( GraphicObject *graphicObject in allTheObjects )
{
    if ( [graphicObject isBitmap] )
    {
        [displayList removeObject: graphicObject];
    }
}
```

## NSDictionary and Fast Enumeration

如果你不仔细阅读细则，这是一个潜在的“坑”。当 for...in 与 NSDictionary 对象一起使用时，它枚举的是字典的键，而不是对象。要快速枚举字典的对象，必须使用字典的对象枚举器，如下所示：

```
NSDictionary *myDictionary = ...

for ( id objectInDictionary in [myDictionary objectEnumerator] )
{
    ...
}
```

## An Example Using Fast Enumeration

这里是一个更广泛的示例，使用了我们刚才讨论的一些结构。这是一个名为 myls 的程序，模拟 Unix ls 命令的基本行为。

> Note
> ls 是用于列出文件和目录的 Unix 命令。如果你不熟悉 ls，请打开一个终端窗口（/Applications/Utilities/Terminal）并输入 man ls。或者直接尝试：输入 ls 并按 Return 键查看结果。

在构建清单 10.1 中的示例后，你可以在 Unix 提示符下输入 myls：

```
myls
```

myls 将列出当前目录中的文件。如果你输入：

```
myls foo
```

myls 将：

- 如果 foo 是目录，则列出 foo。
- 如果 foo 是文件，则回显“foo”。
- 如果 foo 不存在，则给出错误消息。

如果有多个参数，myls 会对每个参数重复此过程。

myls 使用 printf 而不是 NSLog 将输出发送到标准输出（终端窗口）而不是控制台。在几个地方，有必要使用 NSString 方法 stringWithUTF8String: 和 UTF8String: 在 C 字符串和 NSString 实例之间来回转换。

> Note
> 只要可能，应该使用 NSString 对象而不是 C 字符串。不幸的是，操作系统使用 C 字符串，因此在与操作系统通信时需要来回转换。

myls 还需要一个尚未介绍的 Foundation 对象：NSFileManager。

NSFileManager 是封装与操作系统交互的 Foundation 对象的示例。它是一个单例对象，提供以编程方式操作文件系统的方法。在获得文件管理器对象后，程序可以执行大多数你在终端窗口中可以对文件系统进行的操作。文件管理器可以创建、移动和删除文件及目录，列出目录，复制文件，检查文件是否存在，检查权限，创建符号链接，并获取当前工作目录。

> Note
> 在继续之前，你可能希望查看 NSFileManager 类的文档：http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/Classes/NSFileManager_Class/Reference/Reference.html。

首先要做的是使用 NSFileManager 类方法 defaultManager 获取文件管理器的单个实例：

```
NSFileManager *fileManager = [NSFileManager defaultManager];
```

然后可以使用文件管理器获取目录内容作为 NSString 对象数组：

```
NSArray *directoryContents =
[fileManager contentsOfDirectoryAtPath: @"*/Users/you*" error: NULL];
```


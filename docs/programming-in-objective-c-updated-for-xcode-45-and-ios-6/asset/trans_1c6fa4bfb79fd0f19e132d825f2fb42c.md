

## 第 17 章 内存管理

- 当你开发更复杂的应用程序（例如 Cocoa 应用程序）时，自动释放池可以在程序执行期间创建和销毁（对于 Cocoa 应用程序，每次发生事件时都会发生）。在这种情况下，如果你希望确保当自动释放池本身被释放时，你的对象能够幸免于自动释放，你需要显式地对其执行 retain 操作。所有引用计数大于其收到的自动释放消息数量的对象都将在池释放后存活。

- 如果你直接使用 alloc 或 copy 方法（或使用 allocWithZone:、copyWithZone: 或 mutableCopy 方法）创建对象，你有责任释放它。每次你对对象执行 retain 操作时，都应该对该对象执行 release 或 autorelease 操作。

- 你不必担心释放由前一条规则中未提及的方法返回的对象。这不是你的责任；那些方法应该已经对这些对象执行了 autorelease 操作。这就是为什么你最初需要在程序中创建自动释放池的原因。stringWithString: 等方法会通过向新创建的字符串对象发送 autorelease 消息，将其自动添加到池中。如果你没有设置池，你会收到一条消息，指出你尝试在没有池的情况下对对象执行 autorelease 操作。

### 垃圾回收

到目前为止，本书中你创建的程序都运行在内存托管的运行时环境中。前几节总结的内存管理规则适用于这种环境，在这种环境中，你需要处理自动释放池、与保留和释放对象相关的问题以及对象所有权。

从 Objective-C 2.0 开始，一种称为垃圾回收的替代内存管理形式可用。使用垃圾回收时，你不必担心保留和释放对象、自动释放池或保留计数。系统会自动跟踪哪些对象拥有哪些其他对象，并在程序执行期间需要空间时自动释放（或垃圾回收）不再被引用的对象。

如果事情可以如此简单，为什么我们不在整本书中都利用垃圾回收，跳过所有关于内存管理的讨论呢？有三个原因：首先，即使在支持垃圾回收的环境中，最好也要知道谁拥有你的对象，并跟踪你何时不再需要它们：这会让你在编写代码时更加严谨，因为你将理解对象之间的关系以及它们在程序中的生命周期。

第二个原因，如前面所述，是 iPhone 运行时环境不支持垃圾回收，因此在为该平台开发程序时你没有选择。

第三个原因适用于你计划编写库例程、插件或共享代码的情况。由于该代码可能被加载到支持垃圾回收或不支持垃圾回收的进程中，因此它必须能够在两种环境下工作。这意味着，你需要使用本书中描述的内存管理技术编写代码。这也意味着你需要在禁用和启用垃圾回收的情况下测试你的代码。

如果你决定使用垃圾回收，则必须在使用 Xcode 构建程序时将其打开。你可以通过“项目 > 编辑项目设置”菜单完成此操作。在“GCC 4.0 – 代码生成”设置下，你会看到一个名为“Objective-C 垃圾回收”的设置。将其从默认值“不支持”更改为“必需”，指定你的程序将在启用自动垃圾回收的情况下构建（参见图 17.1）。

![](img/baa6a987bf81f56f303131b940ee64a8_431_0.png)

### 图 17.1 启用垃圾回收。

启用垃圾回收后，你的程序仍然可以调用 retain、autorelease、release 和 dealloc 方法。但是，这些调用都将被忽略。这样一来，你可以开发一个既能在内存托管环境下运行，也能在垃圾回收环境下运行的程序。然而，这也意味着，如果你的代码需要在两种环境下运行，你就不能在提供的 dealloc 方法中执行任何工作。这是因为，如所述，启用垃圾回收时会忽略 dealloc 调用。

> **注意**
> 
> 本章描述的内存管理技术足以应付大多数应用程序。然而，在更高级的情况下，例如编写多线程应用程序时，你可能需要做更多工作。要了解这些问题以及与垃圾回收相关的其他问题，请参阅附录 D，“资源。”

## 练习

- 1. 编写一个程序来测试在字典中添加和删除条目对你添加和删除的对象的引用计数的影响。

- 2. 你认为 NSArray 的 replaceObjectAtIndex:withObject: 方法会对数组中被替换对象的引用计数产生什么影响？它会对放入数组中的对象产生什么影响？编写一个程序来测试它。然后查阅关于该方法的文档以验证你的结果。

- 3. 回到你在第一部分“Objective-C 语言”中使用的 Fraction 类。为方便起见，它列在附录 D，“资源”中。修改该类以在 Foundation 框架下工作。然后在各种 MathOps 类别方法中根据需要添加消息，将每次运算产生的分数添加到自动释放池中。完成后，你能写出这样的语句吗：
  `[[fraction add: fraction] print];`
  而不泄漏内存？请解释你的答案。

- 4. 回到第 15 章中的 AddressBook 和 AddressCard 示例。修改每个 dealloc 方法，使其在方法被调用时打印一条消息。然后运行一些使用这些类的示例程序，以确保在到达 main 的末尾之前，程序中使用的每个 AddressBook 和 AddressCard 对象都会收到 dealloc 消息。

- 5. 选择本书中的任意两个程序，在启用垃圾回收的情况下在 Xcode 中构建和运行它们。验证当垃圾回收开启时，retain、autorelease 和 release 等方法调用会被忽略。

## 第 18 章 对象复制

本章讨论了复制对象所涉及的一些细微差别。我们介绍了浅拷贝与深拷贝的概念，并讨论了如何在 Foundation 框架下制作副本。

第 8 章“继承”讨论了当你使用简单的赋值语句将一个对象赋给另一个对象时会发生什么，例如：

```
origin = pt;
```

在此示例中，origin 和 pt 都是我们像这样定义的 XYPoint 对象：

```
@interface XYPoint: NSObject
{
    int x;
    int y;
}
...
@end
```

请记住，赋值的效果只是将对象 pt 的地址复制到 origin。在赋值操作结束时，两个变量都指向内存中的同一位置。使用诸如

```
[origin setX: 100 andY: 200];
```

这样的消息更改实例变量，会更改 origin 和 pt 变量引用的 XYPoint 对象的 x,y 坐标，因为它们都引用内存中的同一个对象。

同样的情况也适用于 Foundation 对象。将一个变量赋给另一个变量只是创建对对象的另一个引用（但不会增加引用计数，如第 17 章“内存管理”中所述）。因此，如果 dataArray1 和 dataArray2 都是 NSMutableArray 对象，以下语句会从两个变量引用的同一个数组中删除第一个元素：

```
dataArray2 = dataArray1;
[dataArray2 removeObjectAtIndex: 0];
```

### copy 和 mutableCopy 方法

Foundation 类实现了名为 copy 和 mutableCopy 的方法，你可以使用它们来创建对象的副本。这是通过实现符合 <NSCopying> 协议的方法来制作副本的。如果你的类需要区分对象的可变副本和不可变副本，你还必须根据 <NSMutableCopying> 协议实现一个方法。你将在本节稍后学习如何做到这一点。

回到 Foundation 类的 copy 方法，给定前一节中描述的两个 NSMutableArray 对象 dataArray2 和 dataArray，语句

```
dataArray2 = [dataArray mutableCopy];
```

在内存中创建 dataArray 的新副本，复制其所有元素。随后，执行语句

```
[dataArray2 removeObjectAtIndex: 0];
```

会从 dataArray2 中删除第一个元素，但不会从 dataArray 中删除。程序 18.1 说明了这一点。

### 程序 18.1

```
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                             @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray)
        NSLog (@" %@", elem);
    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2)
        NSLog (@" %@", elem);

    // try a Copy, then remove the first element from the copy



- 4. 将上一练习中添加的行替换为以下行：
  CFRetain( ralph );
  重新构建并运行程序。会发生什么？为什么？

- 5. 插入以下行：
  CFRelease( ralph );
  直接放在以下行之后：
  CFRetain( ralph );
  重新构建并运行程序。会发生什么？为什么？

- 6. 从程序中删除以下行：
  CFRetain( ralph );
  CFRelease( ralph );
  ralph = nil;
  将 __weak 关键字添加到清单 15.1 中 norton 实例变量的声明。重新构建并运行程序。会发生什么？为什么？

## 块

块提供了一种方式，将一些可执行代码和上下文（各种变量）打包为单个实体，以便以后或在不同线程上执行。在其他语言中，块或类似构造有时被称为闭包或匿名函数。块是 Apple 提供的 C、Objective-C 2.0 和 C++ 扩展。Apple 已将块提交给 C 标准工作组，作为 C 的拟议扩展。在撰写本文时，块仅适用于 Mac OS X Snow Leopard (v 10.6) 和 iOS 4)。它们不适用于早期版本的 Mac OS X 或 iPhone iOS。

> **注意** 如果安装了 Plausible Blocks (PLBlocks)，则可以在 iPhone OS 3.x 和 Mac OS X Leopard (v 10.5) 上使用块。Plausible Blocks 是从 Apple 发布的开源 Darwin OS 代码反向工程移植而来，提供使用块所需的编译器和运行时。您可以从 http://code.google.com/p/plblocks/ 获取 Plausible Blocks。

交付一包工作在许多情况下都很有用，但块被采用的主要推动力之一是 Apple 的全新 Grand Central Dispatch (GCD) 功能。GCD 的设计旨在使并发编程更容易、执行更高效。本质上，GCD 是由操作系统为您管理的线程池。GCD 的理念是，操作系统对运行在您的 Mac 上的所有进程有全局视图，并根据需要分配资源（CPU、GPU 和 RAM）以使事情运行更高效。GCD 可以比用户空间程序做出更好的决策，关于使用多少线程以及何时安排它们执行。您使用块来提交工作单元供 GCD 执行。

> **注意** GCD 提供用于提交块的 C 接口。Cocoa 通过 NSOperationQueue、NSBlockOperation 和 NSInvocationOperation 类为 GCD 提供更高级别的接口。NSInvocationOperation 允许您以 NSInvocation 对象而不是块的形式提交工作单元，但如您将在 NSInvocation 部分看到，NSInvocation 对象设置起来有些困难。块使用起来要容易得多。

本章是块的入门。您将学习如何定义块、块如何访问其周围上下文中的变量、如何在自己的代码中使用块，以及关于块内存管理这个有些棘手的主题。本章还探讨了不谨慎的块用户可能遇到的一些陷阱。

在详细了解块之前，本章将绕道探讨两种早期的功能打包方式：函数指针和 Foundation 类 NSInvocation。

## 函数指针

当编译器遇到函数调用时，它会插入一条跳转指令到执行该函数的代码。（跳转指令会导致程序执行跳转到指定的代码，而不是执行跳转指令后面的那行代码。）要返回，函数会执行一条跳转指令回到原始函数调用后面的那行代码。在普通函数调用中，跳转指令的落点（因此被调用的函数）是静态的。它在编译时确定。但可以通过使用函数指针使函数调用变为动态。

以下行将 myFunctionPtr 声明为指向接受两个 int 作为参数并返回 int 的函数的指针：

```
int (*myFunctionPtr) (int, int);
```

图 16.1 显示了函数指针的结构。

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_344_0.png)

函数指针的一般形式是：

```
return_type (*name)(list of argument types);
```

函数指针是 C 语法中的难点。它们不是从左到右或从右到左阅读，而是从内向外阅读。更复杂的函数指针声明很快就会变成谜题，如您将在练习 16.1 中看到。

## Objective-C 中的语法特性

函数指针的“从内向外”声明风格与 Objective-C 方法参数的语法不兼容。请回顾，Objective-C 要求方法参数的类型必须在参数名称之前用括号括起来。这种冲突以方法参数的语法为准来解决。

当声明一个作为函数指针的方法参数时，名称放在外部。例如，指向没有参数或返回值的函数的指针通常声明如下：

```
void (*functionPtr)(void);
```

将前一种类型的函数指针作为参数的函数声明如下：

```
void functionWithFPArg(void (*fp)(void));
```

但具有相同参数类型的方法声明如下：

```
-(void) methodWithFPArg:(void (*)(float)) fp;
```

在函数指针声明中将函数指针名称放在最后，仅在声明方法参数类型时有效。在任何其他情况下，将名称放在最后都会导致编译器错误。

您也可以声明函数指针数组。以下行将 fpArray 声明为包含 10 个指向函数的指针的数组。每个函数接受一个参数（指向 float 的指针），并返回 void：

```
void (*fpArray[10])(float *);
```

函数指针可以指向一个函数，该函数将另一个函数指针作为参数或返回值：

```
void (*(*complicatedFunctionPointer)(void))(void);
```

complicatedFunctionPointer 是指向一个函数的指针，该函数不接受参数，并返回指向另一个不接受参数且返回 void 的函数的指针。

像前面这样的声明很丑陋，但您可以通过使用 typedef 隐藏丑陋之处来使代码更清晰：

```
typedef void (*(*complicatedFunctionPointer)(void))(void);
```

```
complicatedFunctionPointer fp;
```

## 使用函数指针调用函数

以下示例展示了如何将函数赋值给函数指针，以及如何使用函数指针调用函数：

```
void logInt( int n )
{
    NSLog(@"The integer is %d", n);
}
```

```
void (*myFunctionPtr)(int); // Declare a function pointer
```

```
myFunctionPtr = logInt; // Make it point to logInt
```

```
myFunctionPtr( 5 ); // Execute the function through the pointer
```

要使函数指针指向某个函数，只需将其赋值为该函数的名称。在赋值时，该函数必须已定义或通过前置声明可见。

要通过函数指针调用函数，只需将参数（用括号括起来）添加到函数指针后即可。通过函数指针的函数调用与普通函数调用类似，只是使用函数指针变量的名称而不是函数名称，如前面的代码片段所示。

使用函数指针时，无需使用取地址运算符 (&) 或解引用运算符 (*)。编译器知道哪些名称是函数或函数指针，哪些名称是普通变量。但是，如果您愿意，可以使用它们，如下所示：

```
myFunctionPtr = &logInt; // The same as myFunctionPtr = logInt;
```

```
(*myFunctionPtr)( 5 ) // The same as myFunctionPtr( 5 );
```

编译器不介意您使用哪种形式。

## 使用函数指针

函数指针的主要用途之一是回调。回调用于这样一种情况：您有一个将为您执行某些工作的函数或方法，但您希望在过程中某个位置插入自己的代码。为此，您将包含要执行代码的函数指针传递给工作函数或方法。在适当的时候，工作函数或方法会为您调用您的函数。

例如，NSMutableArray 提供以下方法用于自定义排序：

- - (void)sortUsingFunction:
  (NSInteger)(*)(id, id, void *)compare context:(void *)context

当您调用 sortUsingFunction:context: 时，该方法会对接收者的内容进行排序。为了执行排序，sortUsingFunction:context: 必须检查数组元素对并决定它们的排序方式。为了做出这些决定，sortUsingFunction:context: 会调用您在调用方法时通过指针传入的 compare 函数。


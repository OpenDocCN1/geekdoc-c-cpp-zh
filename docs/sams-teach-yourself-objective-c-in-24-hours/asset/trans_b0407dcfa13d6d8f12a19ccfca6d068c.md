

## 使用 NSEnumerator 进行快速枚举

NSEnumerator 可以让你正向或反向枚举 NSArray。对于 NSDictionary 集合，NSEnumerator 可以让你枚举值或对象。

NSEnumerator 实例由 NSDictionary 和 NSArray 按需创建。对于 NSArray，有两个方法返回 NSEnumerator 对象：

- - (NSEnumerator *)objectEnumerator
- - (NSEnumerator *)reverseObjectEnumerator

对于 NSDictionary，有两个方法返回 NSEnumerator 对象，分别用于枚举键和对象：

- - (NSEnumerator *)keyEnumerator
- - (NSEnumerator *)objectEnumerator

你可以像下面的代码中那样使用这些方法：

```
NSEnumerator *myEnumerator = [myArray reverseObjectEnumerator];
```

无论使用哪种类型的 NSEnumerator，基本过程都是相同的。在获得集合后，创建你想要使用的 NSEnumerator。步骤 3 和 5 中的语法会改为使用 NSEnumerator 而不是集合：

```
for (id myEnumerationObject in myEnumerator) {
}
```

## 总结

在这一小时中，你学习了如何使用关联引用来模拟向类添加实例变量，以及使用快速枚举来使集合循环更安全、更易读。这两个特性都添加到了 Objective-C 2.0 中。这意味着，如果你正在维护旧的 Objective-C 代码，可能可以通过使用这些特性来简化代码，有时还能提升运行速度。但是，因为这是在运行时发生的，请记住确保你的键是唯一的，以免对添加到类的内容产生混淆。

## 问答

- Q. 快速枚举循环中的变量用于什么？
- A. 它包含每个枚举对象。

- Q. 使用快速枚举的性能损耗是什么？
- A. 无。它比其他技术更快。

## 研讨会

## 测验

- 1. 如何像使用属性一样使用关联引用？
- 2. 快速枚举可以通过什么方式使你的代码运行得更安全？

## 测验答案

- 1. 在实现文件中声明一个属性并将其设为动态。构建自己的 getter 和 setter，在幕后使用关联引用函数。
- 2. 如果在枚举过程中底层集合发生变化，快速枚举可以抛出异常。

## 活动

拿一些使用传统循环的现有代码，将其转换为快速枚举。寻找最混乱、最糟糕的循环代码，以便你能看到转换为快速枚举能带来什么好处。如果你是新加入一个项目，请向在那上面工作过一段时间的人展示那些噩梦般的循环代码。他们可能知道该去哪里查找。

## 第 20 小时 使用块

## 本小时你将学到

- 将块与回调进行比较
- 使用 `typedef` 和函数指针
- 声明块
- 使用块

## 再谈块

块并非新事物；30 多年前它们就是 Smalltalk 和其他语言的一部分。（在某些情况下，出于你将在本节中看到的原因，它们被称为闭包。）它们也出现在 Ruby、Python 和 Lisp 中。出于各种原因，它们直到 Snow Leopard (10.6) 才在 OS X 上实现；自 iOS 4 起就已包含块。由于其悠久的历史，对于许多在 OS X 或 iOS 上使用块的人来说，这只是重新审视他们可能从其他语言甚至很久以前的基础编程课程中了解的概念。

块利用了二十世纪计算机最基本的原理之一：计算机存储和操作数字数据。这里的关键原则是：数字数据可以像表示计算机指令一样轻松地表示数字或文本意义上的数据。一切都是数字的，并且基本以相同的方式进行管理。

前往 > 第 22 小时，“使用队列和线程的 Grand Central Dispatch”，第 283 页，以获取有关块的更多信息。

块是一段代码，可以像将 `int`、`struct` 或对象分配给变量或属性一样，将其分配给变量或属性。你不必将这段代码分配给变量或属性；你也可以在表达式中引用它。

无论是分配给变量或属性，还是在表达式中使用，块都可以访问在分配或使用时定义的变量。闭包术语指的是块在定义时封闭了变量的值。以这种方式，这些变量与可以传递给函数的参数不同。

块经常用于循环中。它们也经常用于框架方法中，方式与 C 及其派生语言中回调函数的使用非常相似。NSArray 中的 enumerateObjectsUsingBlock: 等方法允许你传入一个块作为参数，用于枚举。NSSet 中的类似方法以相同方式使用，而在 NSDictionary 中，则可使用 enumerateKeysAndObjectsUsingBlock:。NSString 也不甘落后，拥有 enumerateLinesUsingBlock:。

### 注意

### 关于使用块的枚举方法的更多信息

这些类和方法将在本小时后面更详细地描述。

## 查看回调

块在某些方面与回调函数相似，回调函数长期以来一直在 C、Objective-C 以及其他编程语言中使用。回调常用于实时处理，因此你会在 Cocoa 的 Core Audio 及类似框架中找到它们。回调通常作为参数传入，用于管理可能随时间发生（并重复发生）的事件的某些代码中。

在某个时刻（例如电影片段结束时），进程结束，需要调用某些完成代码。这是回调的常见示例。你传入指向完成例程的指针，它会在适当的时刻被调用。以这种方式使用的回调通常比轮询正在进行的事件以查看其是否完成，然后执行完成例程，更加优雅且高效。

**前往 >** 第 17 小时，“使用协议和委托扩展类”，第 231 页，以获取有关委托的信息，在某些情况下，委托可以提供与块类似的功能。

看待回调函数的一种方式是，在某些方面它们就像增强版的函数。函数可以接受你在调用时传入的任意数量的参数（只要它们已定义）。这触及了函数的本质——可以在运行时对传入的数据进行操作的代码。

回调函数是可以在运行时传入的函数，就像数据一样（同样，只要定义允许）。能够不仅更改函数作用的数据，还能更改其在处理过程中可能调用的函数，这提供了很大的灵活性。

回调编程中唯一棘手的部分是，你需要以某种方式将 C 函数打包成可以作为参数传入将要调用它的函数或方法的格式。你通过将其作为函数指针传入来实现这一点。函数指针有两种版本：

- 使用 `typedef` 的函数指针
- 内联函数指针

以下部分展示了这两种风格。

## 亲自试一试

### 使用 `typedef` 函数指针

使用 `typedef` 函数指针可以使你的代码更易读（不过并非所有人都同意这一点），而以下步骤使过程相当明确。内联函数指针（在下一节中描述）可能更紧凑。

- 1. 创建一个新的测试项目，如图 20.1 所示。此处所示示例使用 iOS Single View Application 模板。

![](img/9da407f2ae297f36af759d609f6f9e9f_282_0.png)

### 图 20.1 创建新项目。

- 2. 在 AppDelegate.m 中，为将用作回调例程的函数指针创建一个 typedef。函数指针的名称用括号和星号括起来。如果将星号放在括号外，则表示函数返回指针。相反，你想要的是指向函数本身的指针。

   typedef float (*MyTypeDefFunction) (int myInt);

- 3. 声明一个将使用你在步骤 2 中声明的 typedef 的方法。在此示例中，该方法将传入如步骤 2 中定义的指针以及一个 float 值。出于演示目的，该 float 值将如步骤 5 所示传入函数指针。

   float useTypeDefFunctionPointer (TypeDefFunction myTypeDefFunction, int inputInt);

- 4. 声明一个将传入 useTypeDefFunctionPointer 的回调函数：

   float myCallBack (int anInt);

- 5. 定义将使用你在步骤 3 中创建的 typedef 的方法。关键行是注释后的第一行：在那里，传入的函数（myTypeDefFunction）被调用，传入的参数（inputFloat）被传入该函数：

   float useTypeDefFunctionPointer (TypeDefFunction myTypeDefFunction, int inputInt) {
       // do something with the function pointer and argument
       float myFloat = myTypeDefFunction (inputInt);
       return myFloat;
   }

- 6. 定义回调函数。如你所见，这是一个简单的函数，接受一个参数，将其除以 2 并返回。该函数和要传入的参数是步骤 2 中声明的两个参数：

   float myCallBack (int anInt) {
       // do something with the argument
       return anInt / 2.0;
   }

- 7. 调用在步骤 3 中声明并在步骤 6 中定义的函数。你可以将其放在 application:didFinishLaunchingWithOptions: 中，以确保它被调用：

   float myReturnedFloat = useTypeDefFunctionPointer (myCallBack, 17);

- 8. 在代码中设置断点，如图 20.2 所示。你可以跟踪执行顺序，因为 application:didFinishLaunchingWithOptions: 中的代码行在运行时动态调用回调函数，并传入一个同样在运行时设置为参数的值。


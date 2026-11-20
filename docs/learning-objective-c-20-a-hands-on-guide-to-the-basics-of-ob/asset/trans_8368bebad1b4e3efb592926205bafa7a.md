

例如，假设你有一个名为 ClassWithInt 的类，它声明了这个方法：

```
- (void) setValue:(int) newInt;
```

还有另一个名为 ClassWithFloat 的类，它声明了一个同名方法，但参数类型不同：

```
- (void) setValue:(float) newFloat;
```

然后，你通过编写以下代码来导入两个类的头文件：

```
1 // DON'T DO THIS
2 #import "ClassWithFloat.h"
3 #import "ClassWithInt.h"
4
5 id numberObj = [[ClassWithInt alloc] init];
6 [numberObj setValue: 21];
```

编译器会警告你：

```
warning: also found `-(void)setValue:(int)newInt'`
warning: using `-(void)setValue:(float)newFloat'`
warning: multiple methods named `-setValue:' found
```

如果你不加思考地继续运行程序，你就会遇到麻烦：当执行第 6 行时，numberObj 包含一个 ClassWithInt 的实例，并且（如预期）执行的是 ClassWithInt 对 setValue: 的实现。但是方法在 newInt 参数中接收到的值是 1101529088，而不是 21。

问题出在编译器现在为方法名 setValue: 拥有两组不同的类型信息。因为 numberObj 的类型是 id，所以没有什么能告诉编译器第 6 行中的参数应该是 int 还是 float。

编译器首先遇到了 ClassWithFloat，因此它选择了 float。当执行第 6 行时，参数 21（一个 int）被提升为 float。该 float 的位被传递给 ClassWithInt 对该方法的实现，然后将其解释为 int。这是一个比崩溃更隐蔽的 bug。你起初可能不会注意到损坏的值，而 bug 的发生受到一个本不应该重要的东西控制，即 import 语句的顺序。

> **注意**
> 
> 与 C++ 不同，Objective-C 没有方法重载。C++ 类可以有同名方法，并通过不同的参数类型或返回类型来区分。在 Objective-C 中这是不允许的。

## 动态与静态类型

声明为 id 类型的变量表示它持有对象的指针，但不说明该对象属于哪个类。将任何类的对象指针赋给 id 类型的变量是合法的。虽然这在你想利用多态性的情况下非常有用，但它的缺点是牺牲了编译器的类型检查。如果你不需要 `id` 的灵活性，可以使用静态类型，编译器会乐意对你的赋值进行类型检查：

```
Shape *aShape = [[Shape alloc] init];
```

声明为 `Shape*` 的变量可以持有指向 `Shape` 类或任何从 `Shape` 派生的子类对象的指针。

```
Shape *aShape = [[AnnotatedShape alloc] init]; // OK
```

反之亦然不成立——你不应该将超类的实例赋给声明为其子类指针的变量：

```
AnnotatedShape *aShape = [[Shape alloc] init]; // NOT OK!
```

前面一行代码会导致以下警告消息：

```
warning: incompatible Objective-C types assigning 'struct Shape *',
expected 'struct AnnotatedShape *'
```

忽略警告并向超类实例发送仅在子类中定义的消息会导致崩溃。

使用静态类型也在某种程度上放宽了“所有同名方法必须具有相同参数类型和返回值”的规则。如果你不打算将对象赋给类型为 `id` 的变量，那么规则变为：“由不同类定义的两个方法可以具有相同名称但不同的参数类型或返回类型，只要定义这些类的任何一个都不是另一个的子类。” 但是，这样做可能会令人困惑，最好避免。

如果你不需要 `id` 的灵活性，应该使用静态类型，并让编译器为你进行类型检查。

## 内部机制

当执行以下代码行时，对象 `anObject` 接收消息 `doSomething`，并通过执行名为 `doSomething` 的方法来响应。

```
id anObject;
[anObject doSomething];
```

它如何知道如何做到这一点？当 `anObject` 在不同时间点可能是不同类的实例，每个实例都有 `doSomething` 的不同实现时，它如何知道实际执行哪段代码？简短的回答是，“你不需要知道——它就能工作。” 但对于那些不满足于“魔法”的人，本节的其余部分解释了 Objective-C 消息传递系统的工作原理。

当求值消息表达式时，运行时会查看接收者并确定接收者的类。然后它查看该类的类信息，找到与消息中的方法名对应的方法。最后，它执行该方法。

以下是详细信息：

- 所有 Objective-C 对象都知道自己的类。为了实现这一点，编译器会向每个对象实例添加一个名为 `isa` 的实例变量。顾名思义，`isa` 告诉实例是什么类型的对象。在运行时，`isa` 指向类的类结构，这是一个不透明类型，包含关于类的信息，包括类定义的实例变量和方法，以及指向其超类类信息的指针。当你的应用程序启动时，运行时会填充这些信息。

- 编译器将方法转换为实际编译的 C 函数。在此过程中，它会在参数列表开头添加两个额外参数，`self` 和 `_cmd`。`self` 是发送消息时的接收者对象的指针，`_cmd` 是与消息的方法名对应的选择器。考虑以下 Objective-C 方法：

```
- (void) doSomethingWithArg:(int) anArg
{
// ...
}
```

在编译期间，编译器将 `doSomethingWithArg:` 转换为具有以下参数列表的 C 函数：

```
( id self, SEL _cmd, int anArg )
```

- 每个 Objective-C 类都有一个表，将方法的选择器与实现该方法的函数指针关联起来。给定一个选择器，运行时可以使用该表查找匹配函数的指针。每个类还有一个相关的缓存机制，用于加快对给定方法的后续查找。

现在你可以跟踪从消息表达式到实际函数的序列。

当编译器遇到如下消息表达式时：

```
Shape *aShape = ...
NSColor *newFillColor = ...
```

```
[aShape setFillColor: newFillColor];
```

它将消息表达式替换为对运行时函数 `objc_msgSend` 的调用：

```
objc_msgSend( aShape, @selector( setFillColor: ), newFillColor );
```

`objc_msgSend` 的第一个参数是接收者对象。第二个参数是方法名，转换为 SEL。其余参数是要传递给方法的参数（如果有）。

当 `objc_msgSend` 的调用在运行时执行时：

- 1. `objc_msgSend` 查看存储在 aShape 的 `isa` 变量中的指针，并跟随该指针到 `Shape` 类的类结构。
- 2. 然后它在 Shape 的方法缓存中查看，看是否能快速找到实现 setFillColor: 的函数指针。
- 3. 如果 setFillColor: 的函数指针不在缓存中，objc_msgSend 会在 Shape 类的方法表中查找函数指针。
- 4. 获得函数指针后，运行时会使用参数 ( aShape, @selector( setFillColor: ), newFillColor ) 调用该函数。

每个类结构还包含指向其超类类结构的指针。如果运行时在类结构的缓存或方法表中都找不到它要查找的选择器，它会跟随指向超类类结构的指针，并重复搜索。此过程将持续进行，直到运行时找到匹配的函数指针，或者到达对象层次结构的顶部且没有地方可查为止。后一种情况是下一节的主题。

## Objective-C 2.0 的运行时变更

Objective-C 2.0 的运行时实现有重大变更。主要变更之一是，早期版本 Objective-C 中定义的表示类和方法运行时信息的结构已被不透明类型和一组用于操作这些类型的函数所替换。这本质上是一个直接在 C 中实现的原始对象系统。从功能上讲，它与以前的工作方式相同，但你不再能窥探内部或直接操作这些结构。

## 消息转发

如果 objc_msgSend 到达对象层次结构的顶部而没有找到与消息中的选择器对应的方法实现，会发生什么？如果发生这种情况，objc_msgSend 会调用 NSObject 的 forwardInvocation: 方法，并带有一个由原始消息表达式形成的 NSInvocation 参数（参见侧边栏 NSInvocation）。NSObject 的 forwardInvocation: 实现会调用 NSObject 方法 doesNotRecognizeSelector:。

NSObject 的 doesNotRecognizeSelector: 实现会引发异常并记录错误消息，然后你的程序会崩溃。但情况不一定非得如此。你可以重写 forwardInvocation:，然后使用调用参数中包含的信息将消息发送到另一个对象，即一个能够正确处理该消息的对象。这称为转发。例如，转发可以用于从另一个对象借用行为。原始对象处理一些消息，但其他消息会被传递给助手对象。

## NSInvocation

NSInvocation 是封装为对象的 Objective-C 消息表达式。NSInvocation 对象的实例变量持有一个对象（原始消息的接收者）



在类结构的精确布局为私有的运行时中，你仍然会找到用于检查它的函数。这些函数可以告诉你实例变量的偏移量、方法和属性的名称及类型签名、超类等等。

你可以查看其他对象上的 `isa` 指针。`id` 类型被定义为一个 C 结构体（没有访问控制），仅包含指向类的指针，因此你可以像读取结构体中的任何其他字段一样读取它。强烈不建议这样做。

Objective-C 对象可能会转发消息，而你持有的对象指针可能是一个代理。如果你想获取另一个对象的类，应该向它发送 `-class` 消息。这较慢，但在存在代理时不会出错。

你可以通过向对象发送 `-isProxy` 消息来测试它是否是代理，但既然要发送一条消息，不如直接发送一条来获取类。

## 初始化类

```
@implementation Init
+(void)load
{
    NSLog(@"+load called");
}
+(void)initialize
{
    NSLog(@"+initialize called");
}
- (id)init
{
    NSLog(@"-init called");
    return self;
}
@end

int main(void)
{
    [NSAutoreleasePool new];
    NSLog(@"main() entered");
    id init = [[Init alloc] init];
    id init = [[Init alloc] init];
    return 0;
}
```

来自：classinit.m

在 C++ 中，你可以通过将函数的结果赋值给全局或静态变量来执行静态初始化。在 C 中，你可以使用诸如 GCC 的 **attribute((constructor))** 之类的扩展来达到相同的结果。这两者都会在 main() 函数之前调用特定的函数。正确使用这些方法比较困难。它们被调用的顺序是未定义的。Objective-C 有等价机制。类上的 +load 方法在类与运行时注册时被调用，在 `main()` 函数之前。

从这个方法中发送任意消息是不安全的。类本身、其所有超类以及常量字符串类都保证已经加载。其他类可能已经加载，但这不保证，即使对你有效，如果加载顺序略有变化，也可能无效。

更安全的替代方案是 `+initialize` 方法。当向类发送第一条消息时，运行时会自动调用它。通常，第一条消息会类似于 `+alloc`，用于创建类的实例，但也可能是请求类名或单例实例的消息。

`+initialize` 方法允许你对类所需的内容执行延迟初始化。它不会在 `main()` 函数之前被调用，因此一切都已经加载，进程处于明确定义的状态。

如果你同时实现这两个方法，可以看到执行顺序。首先，一旦类被加载，就会调用 `+load` 方法。当运行时加载器完成后，它会调用 `main()` 函数。当你向类发送消息时，会先调用 `+initialize` 方法，然后是你实际调用的方法，接着你可以向返回的实例发送 `-init` 消息。

```
a.out[2690:903] +load called
a.out[2690:903] main() entered
a.out[2690:903] +initialize called
a.out[2690:903] -init called
a.out[2690:903] -init called
```

## 来自：classInit.m 的输出

请注意，+initialize 方法只被调用一次。第二次向类发送消息时，消息会直接被传递。+initialize 方法的调用也是线程安全的。如果你从不同线程同时向同一个类发送两条消息，其中一条会阻塞，直到另一条完成 +initialize 方法的运行，然后两者都会继续。

## 读取类型编码

```
typedef struct _s
{
    int i;
    float f;
    NSArray *a;
    char *str;
    unsigned short shorts[5];
} s;
int main(void)
{
    const char *encoding = @encode(s);
    printf("Encoding: %s\n", encoding);
    return 0;
}
```

*来自：type.m*

Objective-C 在很大程度上依赖运行时内省。Objective-C 对象可以通过发送消息进行内省，但 C 类型不适用。为此，Objective-C 定义了一种将 C 类型编码为字符串的方式。每种原始类型都编码为单个字符。例如，**int** 编码为 "i"，而 **unsigned long long** 编码为 "Q"。大写字母表示无符号版本，小写字母表示有符号版本的约定适用于所有整数。

这些类型编码可以包含任意复杂的 C 类型，正如你从 type.m 示例的输出中所见的那样。

```
Encoding: {_self="@"[55]"}
```

*来自：type.m 的输出*

此示例给出了包含原始 C 类型、Objective-C 对象和 C 数组的结构体的类型编码。类型编码由编译器生成，作为对 @encode() 指令的响应，其用法类似于 sizeof()，接受一个类型作为参数并返回类型编码。

结构体本身由一对花括号表示。花括号内是结构体的名称，后跟等号，然后是每个元素的类型编码。

接下来的四个字符显示前四个字段的类型编码。这里有两点需要注意。首先，Objective-C 对象都编码为 "@"，与它们的静态类型信息无关。其次，char* 编码为 *。所有其他指针都编码为 ^ 后跟被指向类型，但 C 字符串受到特殊处理。

此编码的其余部分是数组。它在方括号中，元素数量后跟单个元素的类型。

Objective-C 类型编码出现在你对 C 类型级别进行任何类型内省的地方。如果你请求一个

注：Apple 和 GNU 实现 Objective-C 之间的一个主要区别是，GNU 实现使用带类型的选择器。选择器是用于在消息发送中查找方法的名称。在 GNU Objective-C 中，它们还包括消息参数类型的编码。这允许函数检查它们是否使用了正确的参数类型，这对于分布式对象和其他一些事情非常有用。

方法或实例变量，你将得到类型编码。这非常有用。在 EtoileSerialization 框架中，我使用这些信息来遍历实例变量的类型编码并自动序列化它们。

## 使用闭包

```
int __getCounter(void)(void)
{
    __block int counter;
    int(^block)(void) = ^{
        ^(void) { return counter++; };
        return _Block_copy(block);
    }
}

int main(void)
{
    int(^block)(void) = getCounter();
    block(); block();
    NSCAssert(block() == 2,
        @"Block counted correctly");
    int(^block2)(void) = getCounter();
    block2(); block2();
    NSCAssert(block2() == 2,
        @"Block didn't start from 0");
    return 0;
}
```

来自：block.m

在 10.6 中，Apple 将块引入了 C 语言。虽然这些是 C 语言扩展，但它们最常与 Objective-C 一起使用。

块是闭包。这个名称来自 Smalltalk，其中 BlockClosure 类封装了闭包。创建块的语法相当丑陋。它基于 C 语言函数指针的语法，但用插入符号替换了星号。

块几乎可以完全像函数指针一样使用。你可以像调用函数一样调用它们，但不能将它们强制转换为函数指针，因为它们具有不同的调用约定。就像方法一样，块有一个隐藏参数。

在示例中，getCounter() 函数返回一个实现计数器的新块。每次调用此块时，它都会返回比上次调用时大一的值。这之所以有效，是因为创建块的作用域中的 counter 变量使用 __block 说明符声明。

块引用的任何栈上的变量都会被复制到堆上并进行引用计数。当你调用 _Block_copy() 时，如果块在栈上，块本身会被复制到堆上；如果不在，则其引用计数会递增。

示例中 getCounter() 函数返回的每个块都有一个 counter 变量的副本，因为它是自动（栈）变量，因此对函数的后续调用会创建一个新版本。

在 Foundation 框架的最新版本中，你会发现许多将块作为参数的方法。例如，你可以使用块作为参数来遍历数组。

块并未为 C 语言增加任何表达能力。一个块只是一个函数指针和一个数据指针，隐藏在单个结构体内，编译器中有一些额外逻辑来插入

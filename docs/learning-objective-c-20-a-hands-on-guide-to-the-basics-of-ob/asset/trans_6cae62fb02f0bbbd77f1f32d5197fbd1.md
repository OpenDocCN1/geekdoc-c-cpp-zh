

拥有对更多寄存器的访问权限。它可以在函数调用期间使用这些寄存器而不是栈来传递参数，从而获得更好的性能。但是，从32位到64位可执行文件的迁移可能会导致程序的内存占用增加（因为许多4字节变量现在是8字节变量），有时会显著增加。较大的大小可能意味着更多的指令缓存未命中，从而导致性能更差。

## 为64位编译

要将程序编译为64位，必须告诉编译器你需要64位。如果你从命令行使用gcc进行编译，需要使用`-arch`标志。以下命令将`program.m`编译为64位可执行文件：

```
gcc -arch x86_64 program.m -framework Foundation
```

如果指定多个`-arch`标志，gcc将构建一个通用二进制文件，其中包含你指定的每种架构的可执行文件。例如，以下行将`program.m`编译为三向通用二进制文件（也称为胖二进制文件），包含32位PowerPC、32位Intel和64位Intel的可执行文件：

```
gcc -arch ppc -arch i386 -arch x86_64 -arch ppc program.m -framework Foundation
```

通用二进制文件允许你为拥有较新Intel机器的用户构建64位程序，同时保留对拥有旧Intel或PowerPC机器的用户的兼容性。通用二进制文件的缺点是编译时间更长（编译器需要多次构建程序），并且可执行文件的大小是原来的几倍（通用二进制文件由每种架构的二进制文件组成，粘合为一个文件）。但是，从通用二进制文件执行的程序的内存占用并不会更大：加载器只加载适合当前环境的可执行文件。

使用Xcode将项目编译为64位或通用二进制文件时，你在项目设置窗口的Build选项卡中设置架构，如下一页的图C.1所示。

## 更多信息

关于64位Mac OS X的Apple文档位于：http://developer.apple.com/mac/library/documentation/Darwin/Conceptual/64bitPorting/intro/intro.html

Cocoa特定的64位文档位于：http://developer.apple.com/mac/library/documentation/Cocoa/Conceptual/Cocoa64BitGuide/Introduction/Introduction.html

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_378_0.png)

图C.1 使用Xcode为64位编译

## 运行时，新旧两种

Apple提供两个不同版本的Objective-C运行时："legacy"和"modern"。legacy版本用于32位OS X程序，modern版本用于iPhone应用程序以及在OS X 10.5或更高版本上运行的64位应用程序。就撰写本文时（2010年1月），"legacy"这个名称稍显为时过早：大多数现有的桌面Mac应用程序都是32位程序。

从程序员的角度来看，两个运行时之间的主要区别在于它们如何存储对象的实例变量。legacy运行时将实例变量存储在本质上是一个C结构中，并通过结构中的偏移量引用实例变量。modern运行时使用不同的方案，并按名称定位实例变量。这有两个后果：它允许你为声明的属性合成实例变量，并且它解决了一个称为脆弱基类问题的问题。

### 合成的实例变量

在将使用legacy运行时的代码中，你像这样声明一个属性（参见第12章，“属性”）：

```
@interface Greeter : NSObject
{
    NSString *greetingText;
}
@property (nonatomic, retain) NSString *greetingText;
...
@end
```

如果在相应的实现部分放置以下行：

```
@synthesize greetingText;
```

编译器会为你创建访问器方法`greetingText`和`setGreetingText:`。这节省了一些输入。但是，如果你的手指真的很累，你可能会抱怨，似乎需要输入两次`NSString *greetingText`，一次在实例变量声明中，一次在属性语句中，这显得多余。

modern运行时消除了这种额外的输入。你可以省略花括号之间的实例变量声明，编译器将自动为你创建实例变量，使用属性语句中的规范：

```
@interface Greeter : NSObject
{
}
@property (nonatomic, retain) NSString *greetingText;

...
@end
```

当你对属性`greetingText`使用@synthesize时，编译器会同时创建访问器方法和实例变量。同样，这仅适用于modern运行时。如果你尝试为legacy运行时编译前面的代码，你会得到以下错误：

```
error: synthesized property 'greetingText' must either be named the same as a compatible instance variable or must explicitly name an instance variable
```

### 合成的实例变量与Mac OS X Leopard (v 10.5)

在Mac OS X Leopard (v 10.5)上使用合成的实例变量时有一个限制：你不能直接访问合成的实例变量。访问合成的实例变量的唯一方法是使用合成的访问器方法。这意味着即使在init和dealloc方法中，你也必须使用访问器：

```
(void) dealloc
{
    self.greetingText = nil;
    [super dealloc];
}
```

在前面的代码中，合成的setter向当前保存在`greetingText`中的对象发送release消息。它还向nil发送retain消息，但这无害。这个限制还意味着你不能为合成的实例变量提供自定义访问器。（你不能为无法访问的实例变量编写访问器。）

幸运的是，这个问题在Mac OS X Snow Leopard (v 10.6)中已被消除。在10.6上为modern运行时编译的代码可以直接访问合成的实例变量。这允许你为合成的实例变量创建自定义访问器，以替换编译器响应`@synthesize`指令创建的一个或两个访问器。你还可以在`init`和`dealloc`中直接设置合成的实例变量。

### 合成的实例变量与iPhone

iPhone使用modern运行时的32位版本，因此你可以在iPhone上使用合成的实例变量。但是，有一个奇怪的问题。你只能在为设备编译代码时才能这样做。iPhone模拟器运行在legacy 32位桌面运行时之上。合成的实例变量无法为模拟器编译。

### 脆弱基类问题——已解决

许多面向对象语言都遭受所谓的脆弱基类问题的困扰。如果你向类添加方法或实例变量，就必须重新编译任何从更改的类派生的类。这对于你在自己的应用程序代码中创建的类可能无关紧要。良好的做法要求你在发布程序之前进行干净编译。但这对框架提供商来说是一个问题。想象一下，如果每次Apple想要更改Cocoa框架类中的某些内容时，你都必须重新编译所有程序。你（以及其他所有人）还需要为你没有创建的任何程序获取新副本。人们会非常不高兴。脆弱基类问题的根源在于实例变量和方法的静态（在编译时确定）内存布局。由于Objective-C的动态方法分派，它从未遭受脆弱基类问题的方法部分的影响。你可以随时向类添加方法，而不需要从中派生的子类重新编译。你甚至可以在运行时向类添加方法（参见第11章，“类别、扩展和安全性”）。

在过去，Objective-C框架提供商使用了各种技巧来绕过问题的实例变量部分。这些策略包括在首次定义类时添加几个为“将来使用”保留的实例变量。这的缺点是你不知道将来可能需要哪些实例变量。它还会浪费内存，只要“将来使用”的实例变量未被使用。处理问题的另一种方法是提供一个额外的实例变量，它是指向NSMutableDictionary的指针。字典可以用于存储其他值，而无需更改类的内存布局。

modern运行时无需任何技巧就解决了问题的实例变量部分。由于modern运行时定位实例变量的方式，可以将合成的实例变量添加到类中，而无需重新编译从中派生的类。


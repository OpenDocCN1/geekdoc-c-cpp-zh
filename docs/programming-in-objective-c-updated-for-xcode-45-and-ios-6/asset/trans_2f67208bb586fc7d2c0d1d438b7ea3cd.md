

```
@synthesize operand1, operand2, accumulator;

-(id) init
{
    self = [super init];

    operand1 = [[Fraction alloc] init];
    operand2 = [[Fraction alloc] init];
    accumulator = [[Fraction alloc] init];

    return self;
}

-(void) clear
{
    if (accumulator) {
        accumulator.numerator = 0;
        accumulator.denominator = 0;
    }
}

-(Fraction *) performOperation: (char) op
{
    Fraction *result;

    switch (op) {
        case '+':
            result = [operand1 add: operand2];
            break;

        case '-':
            result = [operand1 subtract: operand2];
            break;

        case '*':
            result = [operand1 multiply: operand2];
            break;

        case '/':
            result = [operand1 divide: operand2];
            break;
    }

    accumulator.numerator = result.numerator;
    accumulator.denominator = result.denominator;

    return accumulator;
}

-(void) dealloc
{
    [operand1 release];
    [operand2 release];
    [accumulator release];
    [super dealloc];
}

@end
```

## 设计 UI

你可能已经注意到，在项目的 Resources 文件夹中有两个 xib 文件：一个是 MainWindow.xib，另一个是 Fraction_CalculatorViewController.xib。你根本不需要处理前一个文件，因此双击后一个文件的文件名将其打开。当 Interface Builder 启动时，你会看到在标记为 Fraction_CalculatorViewController.xib 的窗口中显示了一个标记为 View 的图标。如图 21.23 所示。如果 View 窗口尚未打开，双击该图标并打开它。在这个 View 窗口内，你将设计计算器的 UI。将每个数字按钮与 clickDigit: 方法建立连接。方法是依次 Control-单击-拖动每个按钮到 Fraction_CalculatorViewController.xib 窗口中的文件的所有者图标，并从 Events 下拉菜单中选择 clickDigit:。另外，对于每个数字按钮，在 Inspector 窗口中将 Tag 值设置为与按钮标题对应的数字。因此，对于标记为 0 的数字按钮，将 Tag 值设置为 0；对于标记为 1 的数字按钮，将 Tag 值设置为 1，以此类推。在 View 窗口中绘制其余按钮并建立相应的连接。不要忘记为计算器的显示屏插入一个标签，并从文件的所有者 Control-单击-拖动到该标签。从出现的 Outlets 下拉菜单中选择 display。就这样！你的界面设计已完成，分数计算器应用程序已准备好投入使用。

![](img/baa6a987bf81f56f303131b940ee64a8_500_0.png)

图 21.23 Fraction_CalculatorViewController.xib 窗口。

## 摘要

图 21.24 显示了 Xcode 项目窗口，以便你可以看到与分数计算器项目相关的所有文件。

![](img/baa6a987bf81f56f303131b940ee64a8_501_0.png)

图 21.24 分数计算器项目文件。

以下总结了你创建 iPhone 分数计算器应用程序所遵循的步骤：

- 1. 创建了一个新的基于 View 的应用程序。
- 2. 将 UI 代码输入到 `Fraction_CalculatorViewController.h` 和 `.m` 文件中。
- 3. 将 Fraction 和 Calculator 类添加到项目中。
- 4. 在 Interface Builder 中打开 `Fraction_CalculatorViewController.xib` 以创建 UI。
- 5. 将视图窗口的背景设置为黑色。
- 6. 创建了一个标签和按钮，并将它们定位在 View 窗口内。
- 7. 从文件的所有者 Control-单击-拖动到 View 窗口中创建的标签，并将其设置为 display。
- 8. 从 View 窗口中的每个按钮 Control-单击-拖动到文件的所有者，并建立到相应操作方法的连接。对于每个数字按钮，你将 tag 按钮属性设置为相应的数字 0–9，以便 clickDigit: 方法可以识别按下了哪个按钮。

学习如何使用视图控制器是一项值得的练习，尽管这比仅仅在应用控制器中完成所有工作要多一些。但是，如果你想在应用程序中做任何复杂的事情，例如动画、响应屏幕旋转、使用导航控制器或构建选项卡式界面，你需要使用视图控制器。

希望这份关于 iPhone 应用程序开发的简要介绍能为你编写自己的 iPhone 应用程序提供一个良好的开端。如前所述，UIKit 提供了许多功能，有很多内容等待你去探索！

我们的分数计算器应用程序存在一些局限性。其中许多局限性将在随后的练习中得到解决。

## 练习

- 1. 向分数计算器应用程序添加一个 Convert 按钮。按下按钮时，使用 Fraction 类的 convertToNum 方法生成分数结果的数字表示。将该结果转换为字符串，并在计算器的显示屏中显示。

- 2. 修改分数计算器应用程序，以便在输入分子之前按下 – 键时可以输入负分数。

- 3. 如果为第一个或第二个操作数的分母输入零值，则在分数计算器的显示屏中显示字符串 Error。

- 4. 修改分数计算器应用程序，以便可以链式计算。例如，允许输入以下操作：1/5 + 2/7 – 3/8 =

- 5. 你可以向应用程序添加一个图标，该图标将出现在 iPhone 的主屏幕上。可以通过将用作图标的图像（.png 文件）添加到应用程序的 Resources 文件夹，并将信息属性列表（Resources 文件夹中的 Info.plist 文件）中“Icon file”键的值设置为该图像文件来实现此操作，如图 21.25 所示。在互联网上找到一个合适的计算器图像供你使用，并设置分数计算器以使用此图像作为其应用程序图标。

![](img/baa6a987bf81f56f303131b940ee64a8_503_0.png)

图 21.25 添加应用程序图标。

## 第四部分

## 附录

- A 术语表
- B Objective-C 语言摘要
- C 通讯录源代码
- D 资源

![](img/baa6a987bf81f56f303131b940ee64a8_505_0.png)

## 术语表

本附录包含你将遇到的许多术语的非正式定义。其中一些术语直接与 Objective-C 语言本身相关，而另一些术语的词源则来自面向对象编程学科。在后一种情况下，我提供了该术语专门适用于 Objective-C 语言的含义。

- **abstract class** 定义用于简化创建子类的类。实例是从子类创建的，而不是从抽象类创建的。另请参阅具体子类。
- **accessor method** 获取或设置实例变量值的方法。使用访问器方法来设置和检索实例变量的值与数据封装的方法论一致。
- **Application Kit** 用于开发应用程序用户界面的框架，其中包括菜单、工具栏和窗口等对象。它是 Cocoa 的一部分，通常称为 AppKit。
- **archiving** 将对象数据的表示转换为以后可以恢复（归档）的格式。
- **array** 有序的值集合。数组可以定义为基本 Objective-C 类型，并通过 NSArray 和 NSMutableArray 类实现为对象。
- **automatic variable** 在进入和退出语句块时自动分配和释放的变量。自动变量的作用域限于定义它们的块，且没有默认初始值。它们可选地由关键字 auto 修饰。
- **autorelease pool** Foundation 框架中定义的一个对象，用于跟踪在池本身释放时要释放的对象。通过向对象发送 autorelease 消息将其添加到池中。
- **bitfield** 包含一个或多个指定位宽度的整数字段的结构。位字段的访问和操作方式与其他结构成员相同。
- **category** 在指定名称下分组在一起的一组方法。类别可以模块化类的方法定义，并可用于向现有类添加新方法。
- **character string** 以空字符结尾的字符序列。
- **class** 一组实例变量和可以访问这些变量的方法。定义类后，可以创建该类的实例（即对象）。
- **class method** 在类对象上调用的方法（以 + 号开头定义）。另请参阅实例方法。
- **class object** 标识特定类的对象。类名可以用作消息的接收者以调用类方法。在其他位置，可以在类上调用类方法以创建类对象。
- **cluster** 将一组私有具体子类分组在一起的抽象类，通过抽象类为用户提供简化的接口。
- **Cocoa** 由 Foundation 和 Application Kit 框架组成的开发环境。
- **Cocoa Touch** 由 Foundation 和 UIKit 框架组成的开发环境。
- **collection** Foundation 框架对象，可以是数组、字典或集合，用于分组和操作相关对象。
- **compile time** 分析源代码并将其转换为称为目标代码的较低级别格式的时间。
- **composite class** 由其他类的对象组成的类；通常用作子类化的替代方案。
- **concrete subclass** 抽象类的子类。可以从具体子类创建实例。
- **conform** 如果类采用协议中的所有必需方法（无论是直接通过实现还是间接通过继承），则该类符合协议。
- **constant character string** 用一对双引号括起来的字符序列。如果以 @ 字符开头，则它标识类型为 NSString 的常量字符串对象。
- **data encapsulation** 这样一种概念：对象的数据存储在其实例变量中，并且仅由对象的方法访问。这维护了数据的完整性。


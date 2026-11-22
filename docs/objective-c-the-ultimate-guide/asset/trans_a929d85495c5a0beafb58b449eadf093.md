

```
[playerView.bottomAnchor constraintEqualToAnchor:_videoContainer.bottomAnchor],
];
_playerView = playerView;
// Associate playerView with playback controller.
_playerView.playbackController = _playbackController;
[self requestContentFromPlaybackService];
}
- (void)requestContentFromPlaybackService
{
[self.playbackService findVideoWithVideoID:kViewControllerVideoID
parameters:nil completion:^(BOVVideo *video, NSDictionary *jsonResponse, NSError *error) {
if (video)
{
[self.playbackController setVideos:@[ video]
]];
}
else
{
NSLog(@"ViewController Debug - The Error retrieving video: '%@'", error);
}
}];
}
@end
```

在本章中，我们介绍了使用 Objective-C 编写方法的函数式编程以及项目示例。

## 注意

- 1. Objective-C 中的函数式编程

## 参考文献

- 1. Objective-C 中的函数式编程 - https://bou.io/FunctionalProgrammingInObjectiveC.html，于 2022 年 5 月 11 日访问。
- 2. Objective-C 函数 – https://www.tutorialspoint.com/objective_c/objective_c_functions.htm，于 2022 年 5 月 11 日访问。
- 3. Objective-C 中的高阶函数 – https://betterprogramming.pub/higher-order-functions-in-objective-c-850f6c9-0de30，于 2022 年 5 月 11 日访问。
- 4. Objective-C 中的函数 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi-tauc2Pt6AhUCrmWGHVNQDuUQFnoECAoQAQ&url=https%3A%2F%2Fblog.genius.com%2F2Functions-in-objective-c-128214552318&usg=AOvVaw3v5peIGVc4xkYk3WfGAs，于 2022 年 5 月 11 日访问。
- 5. Scala 中对象函数式编程的精髓与实际潜力 – https://blog.codecentric.de/en/essence-of-object-functional-programming-practical-potential-of-scala-...-text=Objective%2DFunctional%20programming%20is%20a%20programming%20paradigm%20that%20treats%20computation%20as%20the%20evaluation%20of%20mathematical%20functions%20and%20avoids%20changing-state%20and%20mutable%20data.，于 2022 年 5 月 12 日访问。
- 6. 面向对象函数式编程 – https://academy.realm.io/posts/altconf-saul-mora-object-oriented-functional-programming/，于 2022 年 5 月 12 日访问。
- 7. 函数式编程与面向对象编程的区别 – https://www.geeksforgeeks.org/difference-between-functional-programming-and-object-oriented-programming/，于 2022 年 5 月 12 日访问。
- 8. Objective-C 中的函数式编程 – https://bou.io/Functional-ProgrammingInObjective-C.html，于 2022 年 5 月 12 日访问。
- 9. 编写 Objective-C 代码 – https://developer.apple.com/library/archive/referenceLibrary/GettingStarted/RoadMapiOS-Legacy/chapters/WriteObjective-CCode/WriteObjective-CCode/WriteObjective-CCode.html#:~:text=Objective%2DC%20is%20a%20superset%20of%20the%20C%20language,text=As%20a%20superset%20of%20the...else%20and%20for%20statements，于 2022 年 5 月 12 日访问。
- 10. Objective-C 基本语法 – https://www.tutorialspoint.com/objective_c/objective_c-basic_syntax.htm，于 2022 年 5 月 12 日访问。
- 11. Objective-C Hello World 教程 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjwteIzf76AhWBXmwGHHTfsAgEQFnoECA8QAQ&url=https%3A%2F%2Fwww.digitalocean.com%2Fcommunity%2Ftutorials%2Fobjective-c-hello-world-tutorial&usg=AOvVaw37baZCTgzhSGFmBvI7pZ_t，于 2022 年 5 月 12 日访问。
- 12. Objective-C 编程：创建你的第一个程序 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjuteIzf76AhWBXmwGHHTfsAgEQFnoECBIQAQ&url=https%3A%2F%2Fwww.informit.com%2Farticles%2Farticle.aspx%3Fp%3D32159356&usg=AOvVaw1aEkGSXL0UdgeIHHQ3IZ，于 2022 年 5 月 12 日访问。
- 13. 编写 Objective-C 代码 – https://developer.apple.com/library/archive/reference/GettingStarted/RoadMapiOS-Legacy/chapters/WriteObjective-CCode/WriteObjective-CCode/WriteObjective-CCode.html，于 2022 年 5 月 12 日访问。

## 代码管理

### 本章内容

- 框架
- 内存管理
- 系统设计

在上一章中，我们介绍了函数式编程，在本章中，我们将讨论代码管理及其相关示例。

为程序使用的每个对象分配内存。当对象不再需要时，必须释放它，以便我们的应用程序尽可能有效地利用内存。为了防止内存泄漏和对不存在对象的引用，理解 Objective-C 的内存管理环境至关重要。

与 C# 不同，Objective-C 不采用垃圾回收。相反，它采用引用计数环境来监控对象实例的数量。只要对象存在至少一个引用，Objective-C 运行时就保证该对象位于内存中。尽管如此，如果不再有对该对象的引用，运行时被允许释放它并将内存用于其他用途。如果我们尝试在对象释放后访问它，您的应用程序可能会崩溃。

在 Objective-C 中，有两种互不兼容的管理对象引用的方法：

- 发送消息以手动增加或减少对象的引用数量。
- 允许 Xcode 4.2（及更高版本）中的新自动引用计数（ARC）机制为您完成这项工作。

尽管 ARC 是新程序中管理内存的推荐方法，但了解底层发生的情况仍然至关重要。本章的第一部分演示了如何手动跟踪对象引用，随后讨论了 ARC 的实际影响。

从概念上讲，框架只是模块化编译代码的一种机制。框架是在公司内外共享可重用代码的最佳方法。它们使维护库依赖项比管理二进制包和全局头文件更简单。

框架是一种特定的 macOS 包（macOS 包本质上只是文件），供开发者使用。通常，框架包包括开发资源（通常是静态构建的库和接口头文件），但也可能包括图形、故事板、xib 和属性列表文件。

编译器可以从框架中提取已构建的二进制文件，并在构建或运行时将其链接。Finder 将带有 .framework 扩展名的包显示为普通文件夹，以便开发者轻松查看。

由于这些独特特性，框架包需要精确的目录布局和文件放置才能成功运行，尤其是对于其最常见的用途——二进制代码分发。

### 为什么必须执行此操作？

我们希望设计框架有几个原因，而必须这样做也有几个原因。框架是我们和开发者向业务外提供已构建库的理想方法。它们还可以使大型应用程序的结构更易于维护，因为我们可以将应用程序分为多个目标并单独管理每个项目。从根本上说，框架存在的原因有三个基本原因：

- 模块化：移除和替换源代码的独立部分，而无需担心奇怪的编译器错误或链接器问题。处理代码库的离散部分。
- 重用：将相关进程分组，以便在我们的应用程序或应用程序之间重用。
- 封装：开发代码库的部分，使其完全独立且无干扰。

我们可能已经熟悉这些概念。然而，由于建立框架的复杂性，许多人避免这样做。但是，如果我们设计的 iOS 应用程序比最基本的应用程序更复杂，应该考虑使用框架。

### 框架的结构

构建和打包框架包有多种方法，我们的决定应基于如何看待框架在生产中的使用。如果我们以前从未做过类似的事情，在继续之前最好先熟悉 Apple 关于框架包的说明。通常，结构包括以下内容：

- 二进制代码编译：构建良好的框架应针对各种处理器架构拥有众多二进制文件。
- 接口头文件：由于这是 Objective-C，我们需要为框架中的每个类提供头文件。
- 不同资源：有时，框架用于分发其他资源。总有更好的方法来共享属于我们代码的资源，例如专用资源包。因此，我们不建议这样做。

### 静态和动态框架

框架分为两种类型：静态和动态。两者的区别正如其名：静态框架在构建阶段连接，而动态框架在编译阶段链接。


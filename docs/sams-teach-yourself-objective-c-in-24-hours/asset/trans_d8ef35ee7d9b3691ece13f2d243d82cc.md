
使您能够编写诸如下面的代码

```
x = pi * 2;
```

在开始编译之前，该行代码会被转换为

```
x = 3.14159265 * 2;
```

另一种宏定义形式使您能够定义类函数宏，其中一个或多个值包含在宏中。您可以在调用宏时在代码中提供这些值。

### 提示

> 尽管宏定义是对诸如 pi 等不变值进行硬编码的便捷方式，但它们也用作标志，以指示某些功能的存在或不存在。

以这种方式使用时，您关心的只是某个标识符是否已被定义为宏。因此，下面这一行

```
#ifdef pi
```

它仅告诉您 pi 是否已被定义为宏，而不会告诉您其值。以这种方式用作标志时，代码段通常会根据某个标识符是否被定义而被处理或不被处理。您可以使用 #ifdef 或 #ifndef，具体取决于您想要测试的是正面结果还是负面结果。

您使用前面所示的测试来引入条件。然后，您在其后跟上代码行（控制文本）和 #endif 语句，如下所示：

```
#ifdef pi
//do something with pi
#endif
```

所有这些都是标准的 C 语言做法，事实上，在当今几乎每种编程语言中，都以一种或另一种形式普遍存在。

## 查看前缀头文件

您现在已经了解了足够的内容来查看前缀头文件。它们会自动添加到所有源文件中。它们是插入您可能创建的自定义日志宏以及全局版本控制的好位置。它们通常会检查某个内容是否已定义；如果已定义，则会导入某些文件。前缀头文件是模板的一部分，其中的版本控制和导入在大多数情况下可以无需修改即可使用。

在标识符的开头和结尾使用双下划线的惯例，用于指示这是一个内部值。

常见的 C 指令是 #include。它用于在编译中包含外部文件，就像该文件是正在处理的文件的一部分一样。#include 的一个问题是，它很容易导致循环引用，从而导致代码（特别是声明）被包含多次，进而产生编译器错误。

**提示**
使用 Xcode 时，您可以使用 #import 而不是 #include 来避免这些问题。如果文件已被导入，则第二个 #import 指令无效。

清单 5.1 显示了 iOS 应用的 .pch 文件。

### 清单 5.1 简单 iOS 应用的前缀头文件

```
//
// Prefix header for all source files of the 'Simple iOS App'
// target in the 'Simple iOS App' project
//

#import <Availability.h>

#ifndef __IPHONE_5_0
#warning "This project uses features only available in iOS SDK
5.0 and later."
#endif

#ifdef __OBJC__
#import <UIKit/UIKit.h>
#import <Foundation/Foundation.h>
#endif
```

此前缀头文件首先无条件导入一个碰巧在其中定义了版本的文件。请注意，测试的是 __IPHONE_5_0 的定义，它是 iOS SDK 5.0 及更高版本的定义。这实际上是内部术语（__IPHONE_5_0）与营销术语（iOS 5.0）之间相当常见的一种冲突类型。

如果未定义 __IPHONE_5_0，则会显示缺少某些内容的警告。

然后，要查看是否可用 Objective-C，测试是否定义了 __OBJC__。如果已定义，则会导入 Cocoa Touch 文件。

清单 5.2 显示了第 4 小时中使用的简单 Mac 应用的自动生成的 .pch 文件。

### 清单 5.2 简单 Mac 应用的前缀头文件

```
//
// Prefix header for all source files of the 'Simple Mac App'
// target in the 'Simple Mac App' project
//

#ifdef __OBJC__
#import <Cocoa/Cocoa.h>
#endif
```

此代码检查是否定义了 __OBJC__。在这种情况下，当您在 Objective-C 环境中工作时，会定义 __OBJC__。如果已定义，则会导入 Cocoa 框架，这引出了下一个指令：#import。

因此，在清单 5.2 中，如果您有 Objective-C 编译器，则会从 Cocoa 框架导入 Cocoa.h 文件。< 和 > 表示文件是从框架中获取的——在此例中，是 Cocoa。

## 查看 main.m 中的普通 C 代码

如前所述，您可以通过 Objective-C 编译器编译普通 C 代码。这在模板的 OS X 和 iOS 版本中都会发生。在两种情况下，名为 main.m 的文件中的名为 main 的函数启动应用程序。

清单 5.3 显示了 iOS 的代码。iOS 和 OS X 的函数名称不同，但功能基本相同。

### 清单 5.3 main.m (iOS)

```
//
// main.m
// Simple iOS App
//
// Created by Jesse Feiler on 11/10/13.
// Copyright (c) 2013 Champlain Arts Corp. All rights reserved.
//

#import <UIKit/UIKit.h>

#import "AppDelegate.h"

int main(int argc, char *argv[])
{
    @autoreleasepool {
        return UIApplicationMain(argc, argv, nil,
        NSStringFromClass([AppDelegate class]));
    }
}
```

清单 5.4 显示了 OS X 中的此引导代码。

### 清单 5.4 main.m (OS X)

```
//
// main.m
// Simple Mac App
//
// Created by Jesse Feiler on 11/10/13.
// Copyright (c) 2013 Champlain Arts Corp. All rights reserved.
//
#import <Cocoa/Cocoa.h>
int main(int argc, const char *argv[])
{
    return NSApplicationMain(argc, (const char **)argv);
}
```

### 注意

### 文件头信息

清单 5.3 和 5.4 中文件顶部的信息在本书的其他清单中被省略，但它始终会在文件本身中生成。它是从文件名、项目名称、时钟和其他用户信息中提取的文本。因为它全是注释，所以如果您愿意，可以修改它。

## 调查头文件 (.h)

您已经了解了项目中文件的基础知识。在本节中，您将查看头文件 (.h) 并发现一种新的编译器指令语法。

iOS 和 OS X 项目中的第一个 Objective-C 类是 AppDelegate。遵循惯例，该类有两个文件——AppDelegate.h 和 AppDelegate.m。

清单 5.5 显示了 iOS 的 AppDelegate 头文件。

模板导入 UIKit 框架，这是 Cocoa Touch 的基本框架。之后，您有三个 Objective-C 编译器指令。Objective-C 编译器指令以 @ 开头，而不是 C 编译器指令的 #。（尽管 #import 是 Xcode 实现的 C 编译器指令的扩展，但它被视为其他 C 编译器扩展，因此也以 # 开头。）

有关 @interface 和 @end 将在本小时稍后的“使用 Objective-C 编译器指令”中介绍。@property 将在第 9 小时“在接口文件中声明属性”，第 127 页中介绍。

### 清单 5.5 AppDelegate.h (iOS)

```
#import <UIKit/UIKit.h>

@interface AppDelegate : UIResponder <UIApplicationDelegate>

@property (strong, nonatomic) UIWindow *window;

@end
```

清单 5.6 显示了 OS X 的 AppDelegate 头文件。它首先从 Cocoa 框架导入 Cocoa.h。您不必担心重复声明，因为 #import 会为您处理这一点。

### 清单 5.6 AppDelegate.h (OS X)

```
#import <Cocoa/Cocoa.h>

@interface AppDelegate : NSObject <NSApplicationDelegate>

@property (assign) IBOutlet NSWindow *window;

@end
```

## 查看消息文件 (.m) 内部

本节将介绍与 .h 文件配套的 .m 文件。除了 @implementation 将在本小时稍后的“使用 Objective-C 编译器指令”部分讨论之外，没有太多新内容需要注意。

在清单 5.7 中，您将看到 iOS 的 AppDelegate.m 文件。这是一个冗长的清单，但请注意，其中大部分由您通常实现的方法的注释掉的代码组成。除了 application:didFinishLaunchingWithOptions: 之外，所有这些方法除了注释外什么都不包含。如果您将该行代码与清单 5.8 中的可比较代码进行比较，您会发现它的结构不同。

第 17 小时“使用协议和委托扩展类”探讨了该差异的原因。

清单 5.7 中该方法内部的代码实现了 iOS 上的一些窗口处理，而在 OS X 上则以不同的方式管理。

### 清单 5.7 AppDelegate.m (iOS)

```
#import "AppDelegate.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:
        [[UIScreen mainScreen] bounds]];
    // Override point for customization after application launch.
    self.window.backgroundColor = [UIColor whiteColor];
    [self.window makeKeyAndVisible];
    return YES;
}

- (void)applicationWillResignActive:(UIApplication *)application
{
    /*
     Sent when the application is about to move from active to inactive state. This
     can occur for certain types of temporary interruptions (such as an incoming
     phone call or SMS message) or when the user quits the application and it begins
     the transition to the background state.
     Use this method to pause ongoing tasks, disable timers, and throttle down OpenGL
     ES frame rates. Games should use this method to pause the game.
     */
}

- (void)applicationDidEnterBackground:(UIApplication *)application
{
    /*
     Use this method to release shared resources, save user data, invalidate timers,
     and store enough application state information to restore your application to
     its current state in case it is terminated later.
     If your application supports background execution, this method is called instead
     of applicationWillTerminate: when the user quits.
     */
}
```

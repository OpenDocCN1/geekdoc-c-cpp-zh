

用以明确表示你支持该协议，且协议可能包含必需和可选两种方式。

当我们开始浏览 Objective-C 框架的头文件时，会遇到类似这样的内容：

```
@interface NSDate (NSDateCreation)
```

这一行通过在括号中包围类别名称来定义一个类别，符合语法标准。类别是 Objective-C 语言特性，允许我们在不创建子类的情况下扩展类的接口。类别的方法成为类类型的一部分（在程序作用域内），并被该类的所有子类继承。我们可以向任何类实例（或其子类）发送消息以激活类别定义的方法。

类别用于在头文件中组织相似的方法声明。即使是不同的类别定义也被包含在单独的头文件中。这些策略贯穿于框架的头文件中，以保持清晰。

我们也可以使用类扩展（即匿名类别）来在实现（.m）文件中指定私有属性和方法。类扩展与类别之间唯一的区别是括号之间没有文本。以下是典型类扩展的示例：

```
@interface MyAppDelegate ()
@property (strong) MyDataObject *data;
@end
```

## 定义的类型和编码策略

Objective-C 中有几个单词不能用作变量名，因为它们被保留用于特定用途。这些词是带有 at 符号（@）前缀的编译器指令，例如 @interface 和 @end。其他受限短语包括指定类型及其关联的字面量。Objective-C 采用多种 ANSI C 中未包含的类型和字面量。在某些情况下，这些类型和字面量替代了它们的 ANSI C 等价物。下表列出了一些基本字面量类型及其各自允许的字面量。

| 类型 | 描述和字面量 |
| :--- | :--- |
| id | 动态对象的类型。对于动态类型和静态类型的对象，负字面量是 nil。 |
| Class | 动态类的类型。其负字面量是 Nil。 |
| SEL | 选择器的数据类型（typedef）；此数据类型在运行时反映方法签名。它的逆字面量是 NULL。 |
| BOOL | 布尔表达式。YES 和 NO 是字面量值。 |

这些指定的类型和字面量经常用于错误检查和控制流程序中。我们可以在程序的控制流语句中测试适当的字面量，以确定如何继续。例如：

```
NSDate *dateOfHire = [employee dateOfHire];
if (dateOfHire != nil) {
    // handle this
}
```

总而言之，如果表示雇佣日期的对象不是 nil；如果它是一个真实对象，那么推理将沿某条路径进行。以下是执行相同分支的快速技巧：

```
NSDate *dateOfHire = [employee dateOfHire];
if (dateOfHire) {
    // handle this
}
```

我们可以进一步精简这些代码行（假设我们不需要 dateOfHire 对象的引用）：

```
if ([employee dateOfHire]) {
    // handle this
}
```

我们以类似的方式处理布尔值。本示例中的 isEqual: 方法返回一个布尔值。

```
BOOL equal = [objectA isEqual:objectB];
if (equal == YES) {
    // handle this
}
```

同样地，缩短这段代码，就像检查 nil 是否存在或不存在的代码一样。

在 Objective-C 中，向 nil 发送消息没有负面后果。除了运行时返回 null（如果方法应返回对象）之外，没有其他后果。只要返回值是对象类型，发送给 nil 的消息的返回值就保证能正常工作。

self 和 super 也是 Objective-C 中的关键保留概念。第一个词 self 是一个局部变量，可以在消息实现中引用当前对象；它类似于 C++ 中的 this。保留术语 super 可以替代 self，但仅作为消息表达式的接收者。如果我们向 self 发送消息，运行时首先在当前对象的类中查找方法实现；如果找不到，则在其超类中查找。当向 super 发送消息时，运行时首先在超类中查找方法实现。self 和 super 大多用于传输消息。当 self 类实现要调用的方法时，我们向 self 发送消息。例如：

```
[self doSomeWork];
```

在点语法中，self 也称为由定义属性创建的访问器方法。例如：

```
NSString *theName = self.name;
```

向 super 发送的消息经常出现在从超类继承的方法的重写（重新实现）中。在这种情况下调用的方法与被重写的方法具有相同的签名。

## 创建 VIDEO App

创建介绍性视频播放器 App 的代码。

### 设置 App 的音频行为

在应用级别，音频会话管理音频行为。进一步探索 AVAudioSession 类。

本示例将使用 AVAudioSessionCategoryPlayback。即使铃声/静音开关处于静音状态且屏幕已锁定，这也会播放音频。为保持简单，我们将此代码放在 App Delegate 中。

打开项目中的 App Delegate 实现文件（AppDelegate.m）。

向 didFinishLaunchingWithOptions 函数添加代码以设置音频会话类型。确保已导入 AVFoundation 框架。

需要以下代码来确保音频在预期时播放。如果不设置此代码，在使用静音按钮时将无法听到视频声音。

为简化示例，我们已将此代码放在 App delegate 中。

```
// AppDelegate.m
// Simple VideoPlayback

#import "AppDelegate.h"
#import <AVFoundation/AVFoundation.h>

@interface AppDelegate ()

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for the customization after
    // application run

    NSError *categoryError = nil;
    BOOL success = [[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback
                                                         error:&categoryError];

    if (!success)
    {
        NSLog(@"AppDelegate Debug - Error setting AVAudioSession category. Because of this in Objective-C, there may be no sound. '%@'", categoryError);
    }

    return YES;
}
```

```
- (void)applicationWillResignActive:(UIApplication *)application {
// Sent when the application is about to move in
// Objective-C from the active to an inactive state.
// This can occur for certain temporary interruptions
// (such as an incoming phone call or SMS message) or
// when the user quits the application and begins the
// transition to the background state.
// Use this method in Objective-C to pause ongoing
// tasks, disable timers, and throttle down OpenGL ES
// frame rates. Games should use this method in
// Objective-C to pause the game.
}
```

```
- (void)applicationDidEnterBackground:(UIApplication *)application {
// Use this method to release the shared resources,
// save user data, invalidate timers, and store enough
// application state information to restore your
// application to its current state in case it is
// terminated later.
// If our application supports background execution,
// this method is called instead of
// applicationWillTerminate: when a user quits.
}
```

```
- (void)applicationWillEnterForeground:(UIApplication *)application {
// Called as part of the transition from the
// background in Objective-C to the inactive state. We
// can undo many of the changes made on entering the
// background.
}
```

```
- (void)applicationDidBecomeActive:(UIApplication *)application {
// Restart any paused (or not yet started) tasks while
// the application was inactive. If the application in
// Objective-C was previously in the background, refresh
// the user interface optionally.
}
```


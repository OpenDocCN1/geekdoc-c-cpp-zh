
是 NSUrl 类。这些类和类型通过使用 MonoTouch.ObjCRuntime 命名空间中找到的类来工作，而这正是实际与 Objective-C 运行时通信的内容。

## MonoTouch.ObjCRuntime

当您想要与任何 Objective-C 代码通信时，MonoTouch.ObjCRuntime 命名空间及其中的类是起点。您最可能使用的关键类是 Runtime、Selector 和 Messaging。

- Runtime 类允许您从 Objective-C 世界收集信息，例如 NSObjects。
- Selector 类允许您从 C# 使用选择器（请记住，选择器本质上是 Objective-C 中的方法）。
- Messaging 是这两个类之间的粘合剂，使它们能够通信并协同工作。

在下一节中，您可以看到使用名为 btouch 的工具对 Flurry 分析进行非常简单的绑定，该工具由 MonoTouch 团队创建，用于实现创建 Objective-C 绑定的简单自动化方式。这样可以省去手动创建绑定的麻烦。

## 使用 btouch 自动绑定到 Objective-C

使用 btouch 是在 MonoTouch 应用程序中使用第三方 Objective-C 库的绝佳方式。要实现这一点，首先必须下载要绑定的第三方库。示例使用名为“Flurry”的分析库。本示例使用 Flurry 的 1.4 版本，因此使用不同版本可能会有所差异。使用此库时，下载的文件包含几个不同的文件。

- FlurryLib：不包含位置功能的 Flurry 库文件夹。
  - FlurryLib.h：Flurry 库的头文件。
  - libFlurry.a：静态编译的库文件。
- FlurryLibWithLocation：
  - FlurryLib.h：添加了特定位置方法的 Flurry 库头文件。
  - libFlurryWithLocation.a：包含位置功能的静态编译库文件。
- ProjectApiKey.txt：此文本文件包含使用该库所需的 API 密钥。
- README.md：关于如何使用该库的 ReadMe 文件；由于它专注于 Objective-C 代码，因此不需要。
- RELEASE_NOTES.txt：说明自以前版本以来有哪些更改的发行说明。

由于本示例相当简单，因此它使用第一个“FlurryLib”文件夹，该文件夹不包含位置功能。

接下来，您需要创建一个 C# 接口，btouch 使用该接口自动生成 Objective-C 绑定。为了让 btouch 知道绑定什么，您需要使用定义绑定的不同特性来装饰接口。您需要查看随静态编译库附带的头文件，以了解如何将其翻译为 C#。Objective-C 中的头文件本质上是一种允许您针对静态库进行编码的方式，因此在尝试对其进行绑定时也很有用。清单 11-16 显示了 Flurry 1.4 SDK 中的 Flurry 头文件。

## 清单 11-16：Flurry Objective-C 头文件

```
// FlurryAPI.h
//
// Flurry iPhone Analytics Agent
//
// Copyright 2009 Flurry, Inc. All rights reserved.
//
#import <UIKit/UIKit.h>

@class CLLocationManager;
@class CLLocation;

@interface FlurryAPI : NSObject {
}

+ (void)startSession: (NSString *)apiKey;
+ (void)logEvent: (NSString *)eventName;
+ (void)logEvent: (NSString *)eventName
    parameters: (NSDictionary *)parameters;
+ (void)logError: (NSString *)errorID
    messageException: (NSException *)exception;
+ (void)setUserID: (NSString *)userID;
+ (void)setEventLoggingEnabled: (BOOL)value;
+ (void)setServerURL: (NSString *)url;
+ (void)setSessionReportsOnCloseEnabled: (BOOL)sendSessionReportsOnClose;
@end
```

关于此头文件有几点需要注意，在为其创建 C# 接口文件时还需要考虑一些事项。这些事项如下：

- 使用了 UIKit 命名空间。
- @class CLLocationManager 和 CLLocation 实际上不会被使用，因此不需要它们。
- FlurryAPI 的基类是 NSObject。
- 所有方法都是静态的。

> 还需要注意的一点是方法名称；如果方法没有参数，则方法名称将如“methodName”所示。如果方法有一个参数，则只需在末尾添加一个分号，方法名称为“methodName:”。最后，如果方法有多个参数，则方法名称将为“methodName:secondParameter:”。您需要将导出的 Objective-C 方法名称更正为 C# 方法，因此最好记住这一点。

现在您已经浏览完头文件，可以去创建 C# 接口了。清单 11-17 显示了我们将与 btouch 一起使用的完成的接口文件。

## 清单 11-17：Flurry C# 接口

```
//
// Binding to the FlurryAPI Analytics SDK from Flurry
//
// MIT X11 licensed
//
// Copyright 2009 ChrisNTR
//
using System;
using MonoTouch.Foundation;
using MonoTouch.UIKit;

namespace MonoTouch.Binding
{
	[Static] [BaseType (typeof (NSObject))]
	interface FlurryAPI
	{
		[Static][Export ("startSession:")]
		void StartSession(string apiKey);

		[Static] [Export ("logEvent:")]
		void LogEvent(string eventName);

		[Static] [Export ("logEvent:withParameters:")]
		void LogEvent(string eventName, NSDictionary parameters);

		[Static] [Export ("logEvent:message:")]
		void LogEvent(string errorId, string message);

		[Static] [Export ("setUserID:")]
		void SetUserId(string userId);

		[Static] [Export ("setEventLoggingEnabled:")]
		void SetEventLoggingEnabled(bool enabled);

		[Static] [Export ("setServerURL:")]
		void SetServerUrl(string url);

		[Static][Export ("setSessionReportsOnCloseEnabled:")]
		void SetSessionReportsOnCloseEnabled(bool enabled);

	}
}
```

从接口文件中有几点需要注意。您看到的大部分内容在参考 Objective-C 头文件后应该都能理解。由于 Objective-C 没有命名空间，您可以看到已添加了一个命名空间。由于 Flurry API 是一个完全静态的类，因此所有方法都已装饰了 [Static] 特性，这样当 btouch 遍历接口创建绑定时，它会将此类和相应方法创建为静态。由于 API 的基类型也是 NSObject，您只需添加 [BaseType()] 特性并传入 NSObject 类型。唯一需要添加的其他特性是 [Export ()] 特性。根据本节前面提到的方法名称说明，您可以在清单 11-17 中看到这些方法是如何翻译的。

现在 C# 接口文件已创建，您需要针对它运行 btouch 工具。为此，您需要使用终端，它类似于 Windows 上的命令行窗口。导航到保存接口文件的位置；在本示例中，接口文件名为 Flurry.cs。您需要运行的行如下所示

```
/Developer/MonoTouch/usr/bin/btouch Flurry.cs
```

其中 Flurry.cs 是 C# 接口文件，/Developer/MonoTouch/usr/bin/btouch 是要运行的 btouch 应用程序的位置。您不会看到确认消息，但如果查看目录，应该会看到名为 Flurry.dll 的 dll。这将是 API 的 Objective-C 绑定程序集。

现在您可以在项目中引用新的 dll 以便在 C# 中针对该库进行编码。除了添加引用外，您还需要将 Flurry 1.4 SDK 中的静态库 libFlurry.a 添加到与项目相同的文件夹中，但无需将其包含到项目中。当向项目添加额外参数时，将使用它。您需要向项目添加的额外参数使 MonoTouch 能够生成项目以允许绑定到第三方库。这些额外参数如下所示：

```
-gcc_flags "-L$(ProjectDir) -lFlurry -ObjC"
```

并且需要将其添加到项目设置的 iPhone 生成部分中。您应该注意，不需要包含库 libFlurry.a 的完整名称。您只需添加一个连字符和小写字母 l，然后直接跟上去掉扩展名并预置 "lib" 的库名。

要针对新的 Objective-C 绑定进行编码，由于命名空间是 MonoTouch.Binding，您可以键入 MonoTouch.Binding.FlurryAPI.StartSession ("YourAPIKey") 以开始在 iPhone 上使用分析。消化所有这些内容的最佳方法是将 API 与真实的 iPhone 项目一起使用。清单 11-18

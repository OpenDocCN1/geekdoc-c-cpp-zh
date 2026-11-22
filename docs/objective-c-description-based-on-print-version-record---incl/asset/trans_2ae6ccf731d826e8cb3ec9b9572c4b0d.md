

```objc
-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}

-(void) setLast: (NSString*) last
{
    [last retain];
    [lastName release];
    lastName = last;
}

-(void) print
{
    printf("Your friend's name is %s %s",
           [firstName cString], [lastName
           cString]);
}
@end
```

清单 10.16 续

- 2. 将代码添加到 Friend 对象中，以将朋友的名和姓存储为 NSString 对象（清单 10.16）。
- 3. 保存 friends.m。

## 手动释放内存：创建 main 方法

在此任务中，你将为释放示例创建 main 方法，以便在包含对象被释放时释放任何内部对象。

### 创建 main 方法：

- 1. 打开 friends.m。
- 2. 添加代码以创建名为 dan 的 Friend 类对象（清单 10.17）。
- 3. 添加代码以打印朋友的姓名并释放 Friend 对象（清单 10.18）。
- 4. 保存 friends.m。

```objc
int main(void)
{
    NSString *first = [[NSString alloc]
        initWithString: @"Dan"];
    NSString *last = [[NSString alloc]
        initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
        initWithName: first lastName: last];

    [first release];
    [last release];

    .
    .
    .
}
```

清单 10.17 编辑 friends.m。

```objc
int main(void)
{
    NSString *first = [[NSString alloc]
        initWithString: @"Dan"];
    NSString *last = [[NSString alloc]
        initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
        initWithName: first lastName: last];

    [first release];
    [last release];

    [dan print];

    [dan release];

    return 0;
}
```

清单 10.18 编辑 friends.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Friend: NSObject
{
    NSString *firstName;
    NSString *lastName;
}

-(id) initWithName: (NSString*)
    first lastName: (NSString*) last;
-(void) setName: (NSString*) first
    lastName: (NSString*) last;
-(void) setFirst: (NSString*) first;
-(void) setLast: (NSString*) last;
-(void) print;
@end

@implementation Friend
-(id) initWithName: (NSString*)
    first lastName: (NSString*) last
{
    self = [super init];

    if (self) {
        [self setName: first lastName: last];
    }

    return self;
}

-(void) setName: (NSString*) first
    lastName: (NSString*) last
{
    [self setFirst: first];
    [self setLast: last];
}

-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}
```

## 手动释放内存：执行释放

此任务完成了说明如何为自定义对象释放内部内存的示例。在此，当整个对象被释放时，你实际会释放内部存储的对象。

### 释放内部内存：

- 1. 打开 friends.m。
- 2. 添加代码，以便在完整的 Friend 对象被释放时释放内部字符串（清单 10.19）。

清单 10.19 编辑 friends.m。

- 3. 保存 friends.m。
- 4. 运行 friends.m 程序。

你应该会看到以下内容：
Your friend's name is Don Green
The Friends object is deallocated, and its internally stored objects, first and last, are released.

```objc
-(void) setLast: (NSString*) last
{
    [last retain];
    [lastName release];
    lastName = last;
}

-(void) print
{
    printf("Your friend's name is %s %s",
    [firstName cString], [lastName cString]);
}

-(void) dealloc
{
    [firstName release];
    [lastName release];
    [super dealloc];
}
@end

int main(void)
{
    NSString *first = [[NSString alloc]
    initWithString: @"Don"];
    NSString *last = [[NSString alloc]
    initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
    initWithName: first lastName: last];

    [first release];
    [last release];

    [dan print];

    [dan release];

    return 0;
}
```

## 异常处理

错误是生活中的常态。即使是最完美的程序员，有时也会写出产生运行时错误的代码。本章介绍如何处理此类情况。

你通常会遇到两种错误：编译时错误和运行时错误。编译时错误是编译器报告的错误；在继续程序之前，你必须先修复这些错误。运行时错误发生在运行时，即使你的代码编译正常。运行时错误通常称为异常。

Objective-C 可以处理异常，但其处理方式因平台而异。在本章中，我们将使用 GNUstep 的异常处理方式，这是最常见的方法。

在此，你可以使用 NS_DURING 和 NS_HANDLER 等宏来处理发生的异常。例如，此代码创建一个自定义异常，然后报告它：

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
```

```objc
NS_DURING
{
    NSException *myException =
    [[NSException
    alloc] initWithName: @"MyException"
    reason: @"Meltdown!" userInfo:
    nil];

    [myException raise];

    [pool release];
}
```

```objc
NS_HANDLER
{
    fprintf("In error handler.\n");

    if ([[LocalException name]
    isEqualToString: @"MyException"])
    {
    fprintf("Meltdown error.\n");
    }
}
```

```objc
NS_ENDHANDLER
{
    fprintf("In end handler.");
}
return 0;
}
```

我们将在本章中详细介绍这些内容。

### 捕获异常

每当你的代码可能导致异常时（例如，除以零），你可以将其包装在 NS_DURING 宏中，如下所示：

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }
}

return 0;
}
```

清单 11.1 启动 main.m。

这是 GNUstep 异常处理的第一步：在 NS_DURING 宏内发生的任何异常都可以在 NS_HANDLER 宏中处理，这将在下一个任务中介绍。

要捕获异常：

- 1. 创建一个名为 main.m 的程序。
- 2. 在 main.m 中，输入清单 11.1 所示的代码。
- 3. 将容易出错的代码添加到 NS_DURING 块中（清单 11.2）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        [Sensitive code]
    }
}

return 0;
}
```

清单 11.2 main.m 程序。

### 处理异常

当异常发生时，你可以在 NS_HANDLER 宏中处理该异常——这就是你放置异常处理代码的地方，如本任务所示。

要处理异常：

- 1. 创建一个名为 main.m 的程序。
- 2. 在 main.m 中，输入清单 11.3 所示的代码。此代码创建 NS_DURING 宏。
- 3. 输入代码以添加 NS_HANDLER 宏，该宏在发生异常时运行（清单 11.4）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.3 启动 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    NS_HANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.4 main.m 程序。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }
    NS_HANDLER
    {
        .
        .
        .
    }
    return 0;
}
```

清单 11.5 启动 main.m。

### 使用结束处理程序

你可以在 NS_HANDLER 块中处理异常。在 NS_HANDLER 块中的代码运行后，你可以让另一个块（即 NS_ENDHANDLER 块）中的代码运行，从而有机会添加清理代码。

要使用结束处理程序：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.5 所示的代码。

此代码创建 NS_DURING 和 NS_HANDLER 块。

- 3. 输入代码以添加 NS_ENDHANDLER 块，用于在 NS_HANDLER 块之后执行的代码（清单 11.6）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    NS_HANDLER
    {
        .
        .
        .
    }

    NS_ENDHANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.6 main.m 程序。


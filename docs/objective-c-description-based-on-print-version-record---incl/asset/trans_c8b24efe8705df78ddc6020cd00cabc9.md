

## 创建异常

现在你将导致发生一个异常，以便你可以处理它并确认你的代码按预期工作。

在此任务中，你将创建一个异常对象；然后你将引发该异常，这会导致异常实际发生。之后，你可以捕获并处理异常。

### 创建异常：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.7 所示的代码。

此代码创建一个异常对象并引发异常。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

NS_DURING
{
    NSException *myException = [[NSException alloc] initWithName: @"MyException"
        reason: @"Meltdown" userInfo: nil];

    [myException raise];
}
[pool release];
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

清单 11.7 main.m 起始代码。

- 3. 添加代码以从异常处理程序和异常结束处理程序显示消息。（清单 11.8）。
- 4. 保存 main.m。
- 5. 运行 main.m 程序。你应该看到以下内容：In error handler. In end handler.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = 
        [[NSAutoreleasePool alloc] init];

    NS_DURING
    {
        NSException *myException = 
            [[NSException alloc] initWithName: @"MyException" 
            reason: @"MeltDown!" userInfo: nil];

        [myException raise];

        [pool release];
    }
    NS_HANDLER
    {
        printf("In error handler.\n");
    }
    NS_ENDHANDLER
    {
        printf("In end handler.");
    }
    return 0;
}
```

清单 11.8 main.m 程序。

## 检查发生了什么异常

在异常处理块中，你可以将发生的异常称为 LocalException，这是 Objective-C 中内置的对象。然后你可以通过向它发送 name 消息来查找其名称——从而确定发生了什么异常。

在此任务中，你将确定发生了什么异常并显示匹配的消息。

### 确定发生了什么异常：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.9 所示的代码。此代码创建异常和异常处理代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NS_DURING
    {
        NSException *myException =
        [[NSException alloc] initWithName: @"MyException"
        reason: @"Meltdown" userInfo: nil];

        [myException raise];
    }
    [pool release];
}
NS_HANDLER
{
    printf("In error handler.\n");
}

NS_ENDHANDLER
{
    printf("In end handler.\n");
}

return 0;
}
```

清单 11.9 main.m 起始代码。

- 3. 输入代码以检查异常的名称并显示它（清单 11.10）。
- 4. 保存 main.m。
- 5. 运行 main.m 程序。
  - 你应该看到以下内容：
  - In error handler.
  - Meltdown error.
  - In end handler.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];

NS_DURING
{
    NSException *myException =
        [[NSException alloc] initWithName: @"MyException"
                                     reason: @"Meltdown!" userInfo: nil];

    [myException raise];

    [pool release];
}
NS_HANDLER
{
    printf("In error handler.\n");

    if ([[LocalException name]
           isEqualToString: @"MyException"])
    {
        printf("Meltdown error.\n");
    }
}
NS_ENDHANDLER
{
    printf("In end handler.\n");

    return 0;
}

```

清单 11.10 main.m 程序。

## 处理多个异常

你也可以检查多个异常。要检查多个异常，你在 NS_HANDLER 块中使用 if/else if/else。

### 处理多个异常：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.11 所示的代码。

此代码检查多个异常。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.11 main.m 起始代码。

- 3. 输入代码以添加 else 块（清单 11.12）。

你将在以后的任务中使用此块，将任何未捕获的异常传回调用堆栈。

- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        .
        .
        .
    }
}
NS_ENDHANDLER
.
.
}
```

清单 11.12 main.m 程序。

```
NS_DURING
{
.
.
.
}
NS_HANDLER
{
if ([[LocalException name]
    isEqualToString: @"Exception1"])
{
.
.
.
}
else if ([[LocalException name]
    isEqualToString: @"Exception2"])
{
.
.
.
}
else
{
.
.
.
}
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.13 main.m 起始代码。

## 将异常传回调用堆栈

有时在处理异常时，你会想要将异常传回调用堆栈，到调用函数中的异常处理代码。你可以通过在 NS_HANDLER 块中再次引发异常来简单地做到这一点，如本任务所示。

### 将异常传回调用堆栈：

- 1. 创建一个名为 main.m 的新文件。
- 2. 在 main.m 中，输入清单 11.13 所示的代码。

此代码设置处理多个异常的框架。

- 3. 添加代码，通过再次引发异常将未捕获的异常传回调用堆栈（清单 11.14）。
- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ( [[LocalException name]
        isEqualToString: @"Exception1"] )
    {
        .
        .
        .
    }
    else if ( [[LocalException name]
        isEqualToString: @"Exception2"] )
    {
        .
        .
        .
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
    .
    .
    .
}
```

清单 11.14 main.m 程序。

## 从异常处理程序返回值

如果你的异常处理程序在一个函数中，你可能希望从该函数返回一个值——也就是说，即使函数中发生异常，你可能仍希望从该函数向调用代码返回一个值。但是，你不能仅在异常处理程序中使用 return 语句——你必须使用 NS_RETURNVALUE，如本任务所示。

### 从异常处理程序返回值：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.15 所示的代码。

此代码设置多个异常的异常处理代码。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
    isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
    isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.15 main.m 起始代码。

- 3. 添加代码以从异常处理代码返回值（清单 11.16）。
- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        NS_VALUERETURN(0);
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        NS_VALUERETURN(1);
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
.
.
}
```

清单 11.16 main.m 程序。

## 从异常处理程序返回 void

函数中的异常处理代码也可以从函数返回 void 值（如果你希望函数返回 void 值，但你需要一个特殊宏 NS_VALUERETURNOID 来实现这一点。

### 从异常处理程序返回 void 值：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.17 所示的代码。

此代码设置多个异常的异常处理代码。

```
NS_DURING
{
.
.
.
}
NS_HANDLER
{
if ([[LocalException name]
isEqualToString: @"Exception1"])
{
.
.
}
else if ([[LocalException name]
isEqualToString: @"Exception2"])
{
.
.
}
else
{
[LocalException raise];
}
}
NS_ENDHANDLER
.
.
}
```

清单 11.17 main.m 起始代码。


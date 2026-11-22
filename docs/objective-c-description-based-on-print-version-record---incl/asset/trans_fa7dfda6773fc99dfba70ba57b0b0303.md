

## 管理 Objective-C 中的内存

在本章中，你将学习 Objective-C 中的内存管理。Objective-C 使用保留计数来跟踪你创建的所有对象，当该计数降为零时，Objective-C 会自动释放分配给对象的内存。

例如，假设你创建了两个对象：

```
Class *object1 = [[Class alloc]
                      init];
Class *object2 = [[Class alloc]
                      init];
```

现在每个对象的保留计数都是 1，你可以通过询问每个对象其保留计数并打印结果来验证：

```
printf("object1 retain count: %i\n",
       [object1 retainCount]);
printf("object2 retain count: %i\n",
       [object2 retainCount]);
```

你也可以显式地自行递增保留计数，如下所示。

```
[object1 retain];
[object2 retain];
```

当你向对象发送 retain 消息时，它会递增其自身的保留计数。因此，在这种情况下，object1 的保留计数会从 1 增加到 2 再到 3，而 object2 的保留计数会从 1 增加到 2。

要递减保留计数，你需要向对象发送 release 消息：

```
[object1 release];
[object2 release];
```

这两行代码将 object1 的保留计数降至 2，将 object2 的保留计数降至 1。

当你发送一条将对象的保留计数降至 0 的 release 消息时，Objective-C 会自动释放该对象。在本章中，你将亲自为对象实现 dealloc 方法，以了解 Objective-C 如何释放你的对象。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    .
    .
    .
}
```
清单 10.1 createobject.m 的起始代码。

## 创建测试对象

在本任务中，你将创建两个测试对象，并在后续任务中通过递增和递减保留计数来跟踪它们的保留计数。

这两个对象将是 Class1 的对象，该类目前如下所示（你将在后续任务中为该类添加方法）：

```
@interface Class1: NSObject
@end
```

```
@implementation Class1
@end
```

好了，现在让我们创建测试对象。

### 创建测试对象：

- 1. 创建名为 createobject.m 的程序。
- 2. 在 createobject.m 中，输入清单 10.1 所示的代码。此代码创建两个测试对象。
- 3. 添加显示成功消息的代码（清单 10.2）。
- 4. 保存 createobject.m。
- 5. 运行 createobject.m 程序（忽略关于未使用对象的警告）。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    printf("Created object1\n");
    printf("Created object2\n");

    return 0;
}
```
清单 10.2 createobject.m 程序。

你应该看到以下内容：Created object1 Created object2

## 显示保留计数

创建对象时，Objective-C 使用保留计数来跟踪它们。要了解该保留计数是多少，你需要向对象发送 retainCount 消息。

例如，在上一个任务中，你创建了两个新对象。

```
Class1 *object1 = [[Class1 alloc]
init];
Class1 *object2 = [[Class1 alloc]
init];
```

你可以这样显示它们的保留计数（将为 1）：

```
printf("object1 retain count: %i\n",
[object1 retainCount]);
printf("object2 retain count: %i\n",
[object2 retainCount]);
```

### 显示保留计数：

- 1. 创建名为 retaincount.m 的程序。
- 2. 在 retaincount.m 中，输入清单 10.3 所示的代码。此代码创建两个测试对象。

```
#import <Foundation/Foundation.h>
#import <stdio.h>
@interface Class1: NSObject
@end
@implementation Class1
@end
int main(void)
{
Class1 *object1 = [[Class1 alloc]
init];
Class1 *object2 = [[Class1 alloc]
init].
.
.
.
```
清单 10.3 retaincount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
    init];
    Class1 *object2 = [[Class1 alloc]
    init];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    return 0;
}
```
清单 10.4 retaincount.m 程序。

- 3. 添加显示每个新对象保留计数的代码（清单 10.4）。
- 4. 保存 retaincount.m。
- 5. 运行 retaincount.m 程序。
- 你应该看到以下内容：
- object1 retain count: 1
- object2 retain count: 1

## 递增对象的保留计数

你可以通过向对象发送 retain 消息来自行递增其保留计数。在本任务中，你将递增两个对象的保留计数，然后验证保留计数是否确实已递增。

### 递增保留计数：

- 1. 创建名为 incrementcount.m 的新程序。
- 2. 在 incrementcount.m 中，输入清单 10.5 所示的代码。此代码创建两个测试对象并显示它们的保留计数。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                       init];
    Class1 *object2 = [[Class1 alloc]
                       init];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    .
    .
    .
}
```
清单 10.5 Incrementcount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
    init];
    Class1 *object2 = [[Class1 alloc]
    init];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    return 0;
}
```
清单 10.6 incrementcount.m 程序。

- 3. 添加递增保留计数并显示结果的代码（清单 10.6）。
- 4. 保存 incrementcount.m。
- 5. 运行 incrementcount.m 程序。
- 你应该看到以下内容：
- object1 retain count: 1
- object2 retain count: 1
- object1 retain count: 3
- object2 retain count: 2

## 递减对象的保留计数

你可以通过向对象发送 release 消息来递减其保留计数。在此处执行此操作，并确认保留计数已递减。

### 递减保留计数：

- 1. 创建名为 `decrementcount.m` 的新程序
- 2. 在 `decrementcount.m` 中，输入清单 10.7 所示的代码。此代码创建两个测试对象并递增它们的保留计数。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                       init];
    Class1 *object2 = [[Class1 alloc]
                       init];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    .
    .
    .
}
```
清单 10.7 decrementcount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    [object1 release];
    [object2 release];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    return 0;
}
```
清单 10.8 编辑 decrementcount.m。

- 3. 添加代码，将每个对象的保留计数递减 1 并显示每个对象的结果保留计数（清单 10.8）
- 4. 保存 decrementcount.m。
- 5. 运行 decrementcount.m 程序。你应该看到以下内容：

```
object1 retain count: 1
object2 retain count: 1
object1 retain count: 3
object2 retain count: 2
object1 retain count: 2
object2 retain count: 1
```


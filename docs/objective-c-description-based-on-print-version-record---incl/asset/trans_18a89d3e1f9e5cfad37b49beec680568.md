

## 释放数组内存

大型数组占用的内存可能非常可观。你可以通过向数组发送释放消息来释放数组所用的内存。

### 释放数组内存：

- 1. 将 sortarray 程序复制到名为 releasememory.m 的程序中。
- 2. 在 releasememory.m 中，添加清单 9.13 中高亮显示的代码。
- 3. 保存 releasememory.m。
- 4. 运行 releasememory 程序。你应该看到以下内容：

```
red
white
blue
orange
green
azure
Sorting the array.
azure
blue
green
orange
red
white
Freeing memory.
```

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NSMutableArray *array =
    [[NSMutableArray alloc]
    initWithObjects:
    @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while ((obj = [enumerator nextObject])) {
    printf("%s\n", [[obj description] cString]);
    }

    printf("Sorting the array.\n");
    [array sortUsingSelector: @selector(caseInsensitiveCompare: )];

    NSEnumerator *enumerator2 = [array objectEnumerator];

    while ((obj = [enumerator2 nextObject])) {
    printf("%s\n", [[obj description] cString]);
    }

    printf("Freeing memory.\n");
    [array release];
    [pool release];

    return 0;
}
```

清单 9.13 releasememory.m 程序。

## 创建字典

字典允许你使用单词或其他对象作为键，并检索或存储通过该键访问的对象。在此任务中，你将创建一个字典以了解其工作原理。

### 创建字典：

- 1. 创建名为 createdictionary.m 的文件。
- 2. 在 createdictionary.m 中，输入清单 9.14 所示的代码。此代码创建字典并向其中添加键和值。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
        [[NSMutableDictionary alloc]
        initWithObjectsAndKeys:
        @"banana", @"fruit",
        @"orange", @"vegetable",
        @"turkey", @"meat",
        nil];
}
```

清单 9.14 启动 createdictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSDictionary *dictionary =
    [[NSDictionary alloc]
    initWithObjectsAndKeys:
    @"banana", @"fruit",
    @"onion", @"vegetable",
    @"turkey", @"meat",
    nil];

    printf("Entry for fruit: %s\n",
    [[dictionary objectForKey:@"fruit"] cString]);

    [dictionary release];
    [pool release];

    return 0;
}
```

- 3. 添加代码以显示特定键的值（清单 9.15）。
- 4. 保存 createdictionary.m。
- 5. 运行 createdictionary.m 程序。
- 你应该看到未排序的数组，后跟以下内容：
- 水果条目：banana

清单 9.15 createdictionary.m 程序。

## 枚举字典

你可以使用枚举器对象遍历字典，就像使用枚举器遍历数组一样。在此任务中，你将使用枚举器打印字典的键和值。

### 枚举字典：

- 1. 创建名为 enumeratordictionary.m 的新程序
- 2. 在 Enumeratordictionary.m 中，输入清单 9.16 所示的代码。此代码创建你将使用的字典。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc]
    initWithObjectsAndKeys:
    @"banana", @"fruit",
    @"onion", @"vegetable",
    @"turkey", @"meat",
    nil];
}
```

清单 9.16 启动 enumeratordictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSDictionary *dictionary =
        [[NSDictionary alloc] initWithObjectsAndKeys:
         @"banana", @"fruit",
         @"onion", @"vegetable",
         @"turkey", @"meat",
         nil];
    NSEnumerator *enumerator = [dictionary keyEnumerator];
    id key;
    while ((key = [enumerator nextObject]))
    {
        printf("%s => %s\n",
               [[key description] cString],
               [[dictionary objectForKey: key] description] cString]);
    }
    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.17 enumeratordictionary.m 程序。

- 3. 添加代码以创建枚举器并遍历字典（清单 9.17）。
- 4. 保存 enumeratordictionary.m。
- 5. 运行 enumeratordictionary.m 程序。
- 你应该看到以下内容：
- 蔬菜 => onion
- 肉类 => turkey
- 水果 => banana

## 创建可变字典

你可以通过添加新项来扩展可变字典，或通过移除项来缩减它。在此任务中，你将了解如何创建可变字典，并在下一个任务中了解如何在代码中扩展它。

### 创建可变字典：

- 1. 创建名为 createmutabledictionary.m 的新程序。
- 2. 在 createmutabledictionary.m 中，输入清单 9.18 所示的代码。此代码创建 NSMutableDictionary 类的对象。
- 3. 添加代码以显示一条消息，指示创建过程顺利完成，并在结束程序前释放可变字典所用的内存（清单 9.19）。
- 4. 保存 createmutabledictionary.m。
- 5. 运行 createmutabledictionary.m 程序。你应该看到以下内容：已创建可变字典。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];
}
```

清单 9.18 启动 createmutabledictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];

    printf(
    "Created mutable dictionary.\n");

    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.19 createmutabledictionary.m 程序。

## 向可变字典添加对象

在上一个任务中，你创建了一个可变字典，但未向其中添加任何数据。在此任务中，你将向可变字典添加键和值。

### 向可变字典添加对象：

- 1. 创建名为 addkeys.m 的新程序。
- 2. 在 addkeys.m 中，输入清单 9.20 所示的代码。

此代码创建可变字典，并使用 addObject 消息向字典中添加键值对。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];

    [dictionary setObject:@"banana" forKey: @"fruit"];
    [dictionary setObject:@"onion" forKey: @"vegetable"];
    [dictionary setObject:@"turkey" forKey: @"meat"];
}
```

清单 9.20 启动 addKeys.m。

- 3. 添加代码以打印可变字典的内容（清单 9.21）。
- 4. 保存 addkeys.m。
- 5. 运行 addkeys.m 程序。你应该看到以下内容：
- 蔬菜 => onion
- 肉类 => turkey
- 水果 => banana

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary = [[NSMutableDictionary alloc] init];

    [dictionary setObject: @"banana" forKey: @"fruit"];
    [dictionary setObject: @"onion" forKey: @"vegetable"];
    [dictionary setObject: @"turkey" forKey: @"meat"];

    NSEnumerator *enumerator = [dictionary keyEnumerator];
    id key;

    while ((key = [enumerator nextObject]))
    {
        printf("%s => %s\n",
               [[key description] cString],
               [[dictionary objectForKey: key] description] cString]);
    }

    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.21 addkeys.m 程序。


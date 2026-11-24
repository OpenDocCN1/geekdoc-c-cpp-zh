

## 第 17 章 内存管理

```
[myArr addObject: myStr2];
[myArr addObject: myStr3];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

[myArr addObject: myStr1];
[myArr addObject: myStr2];
[myArr addObject: myStr3];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

[myStr1 retain];
[myStr2 retain];
[myStr3 retain];

NSLog (@"Retain count: myStr1 %lx, myStr2: %lx, myStr3: %lx",
(unsigned long) [myStr1 retainCount],
(unsigned long) [myStr2 retainCount],
(unsigned long) [myStr3 retainCount]);

// Bring the reference count of myStr3 back down to 2

[pool drain];
return 0;
}
```

### 程序 17.2 输出

```
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 1
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 2
Retain count: myStr1: ffffffff, myStr2: ffffffff, myStr3: 3
```

NSString 对象 myStr1 被赋值为 NSString * @"Constant string"。常量字符串在内存中的分配方式与其他对象不同。常量字符串没有引用计数机制，因为它们永远不会被释放。这就是为什么当向 myStr1 发送 retainCount 消息时，它返回的值为 0xfffffffe。（该值实际上在标准头文件 <limits.h> 中定义为最大可能的无符号整数值，即 UINT_MAX。）

> **注意**
> 显然，在某些系统上，Program 17.2 中常量字符串返回的保留计数为 0x7fffffff（而不是 0xffffffff），这是最大可能的有符号整数值，即 INT_MAX。

请注意，同样适用于用常量字符串初始化的不可变字符串对象。它也没有保留计数，这一点由显示的 myStr2 保留计数所验证。

> **注意**
> 这里系统很聪明，能够确定不可变字符串对象是由常量字符串对象初始化的。在 Leopard 发布之前，并未进行此优化，myStr2 会有一个保留计数。

在语句

```
NSMutableString *myStr3 = [NSMutableString stringWithString: @"string 3"];
```

中，变量 myStr3 被设置为由常量字符串 @"string 3" 的副本构成的字符串。必须制作字符串的副本，因为向 NSMutableString 类发送了 stringWithString: 消息，表明字符串内容在程序执行过程中可能会更改。由于常量字符串的内容不能更改，系统不能仅将 myStr3 变量设置为指向常量字符串 @"string 3"，就像对 myStr2 所做的那样。

因此，字符串对象 myStr3 确实有一个引用计数，这一点由输出所验证。引用计数可以通过将字符串添加到数组或向其发送 retain 消息来更改，这一点由最后两个 NSLog 调用的输出所验证。Foundation 的 stringWithString: 方法在创建此对象时将其添加到自动释放池中。Foundation 的数组方法也将数组 myArr 添加到池中。

在自动释放池本身被释放之前，myStr3 被释放。这使其引用计数降至 2。然后，自动释放池的释放将此对象的引用计数递减至 0，导致其被释放。这是如何发生的？当自动释放池被释放时，池中的每个对象会为每次收到 autorelease 消息而收到一条 release 消息。因为字符串对象 myStr3 在 stringWithString: 方法创建它时被添加到自动释放池中，所以它会收到一条 release 消息。这使其引用计数降至 1。当自动释放池中的数组被释放时，其每个元素也会被释放。因此，当 myArr 从池中被释放时，其每个元素（包括 myStr3）都会收到 release 消息。这使其引用计数降至 0，从而导致其被释放。

必须小心不要过度释放对象。在 Program 17.2 中，如果在池被释放之前将 myStr3 的引用计数降至 2 以下，池中将包含对无效对象的引用。然后，当池被释放时，对无效对象的引用很可能会导致程序以段错误异常终止。

### 引用计数与实例变量

在处理实例变量时，您也必须注意引用计数。
例如，回顾 AddressCard 类中的 setName: 方法：

```
-(void) setName: (NSString *) theName
{
    [name release];
    name = [[NSString alloc] initWithString: theName];
}
```

412 第 17 章 内存管理

假设我们改为这样定义 `setName:`，并且不让它持有其名称对象的所有权：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

此版本的方法获取表示人名的字符串，并将其存储在 name 实例变量中。这看似简单直接，但请考虑以下方法调用：

```
NSString *newName;
...
[myCard setName: newName];
```

假设 `newName` 是您想添加到地址卡的人名的临时存储空间，并且稍后您想释放它。您认为 `myCard` 中的 name 实例变量会发生什么？其 name 字段将不再有效，因为它将引用一个已被销毁的对象。这就是为什么您的类需要拥有其自身成员对象的原因。您不必担心这些对象会被意外释放或修改。

接下来的几个示例将更详细地说明这一点。让我们先定义一个名为 `ClassA` 的新类，它具有一个实例变量：一个名为 `str` 的字符串对象。您只需为该变量编写 setter 和 getter 方法。我们这里不合成这些方法，而是亲自编写它们，以便清楚地了解正在发生的事情。

### Program 17.3

```
// Introduction to reference counting

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
@end

@implementation ClassA
-(void) setStr: (NSString *) s
{
    str = s;
}
-(NSString *) str
{
    return str;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [[NSMutableString stringWithString: @"A string"]];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %x", [myStr retainCount]);

    [myA release];
    [pool drain];

    return 0;
}
```

### 程序 17.3 输出

myStr retain count: 1
myStr retain count: 1

该程序只是分配一个名为 myA 的 ClassA 对象，然后调用 setter 方法将其设置为由 myStr 指定的 NSString 对象。myStr 的引用计数在调用 setStr 方法之前和之后都是 1，正如您所期望的那样，因为该方法只是将其参数的值存储在其实例变量 str 中。然而，再次强调，如果程序在调用 setStr 方法后释放了 myStr，则存储在 str 实例变量中的值将变得无效，因为其引用计数将递减到 0，并且其引用对象所占用的内存空间将被释放。

在 Program 17.3 中，当自动释放池被释放时就会发生这种情况。尽管我们没有显式地将其添加到该池中，但当我们使用 stringWithString: 方法创建字符串对象 myStr 时，该方法将其添加到了自动释放池中。当池被释放时，myStr 也被释放。因此，在池释放后尝试访问它将是无效的。

程序 17.4 对 setStr: 方法进行了修改，以保留 str 的值。这可以防止其他人稍后释放 str 引用的对象。




## 430 第18章 对象复制

在实现文件 Fraction.m 中，为你的新方法添加以下定义：

```
-(id) copyWithZone: (NSZone *) zone
{
    Fraction *newFract = [[Fraction allocWithZone: zone] init];
    [newFract setTo: numerator over: denominator];
    return newFract;
}
```

zone 参数与你在程序中可以分配和使用的不同内存区域有关。只有在编写分配大量内存的应用程序，并希望通过将内存分组到这些区域来优化分配时，才需要处理这些区域。你可以将传递给 copyWithZone: 的值交给名为 allocWithZone: 的内存分配方法。该方法在指定区域中分配内存。

分配新的 Fraction 对象后，将接收者的 numerator 和 denominator 变量复制到其中。copyWithZone: 方法应该返回对象的新副本，你就在你的方法中这样做。

### 程序 18.3

// 复制分数

```
#import "Fraction.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *f1 = [[Fraction alloc] init];
    Fraction *f2;

    [f1 setTo: 2 over: 5];
    f2 = [f1 copy];

    [f2 setTo: 1 over: 3];

    [f1 print];
    [f2 print];

    [f1 release];
    [f2 release];
    [pool drain];

    return 0;
}
```

### 程序 18.3 输出

2/5
1/3

该程序创建一个名为 f1 的 Fraction 对象并将其设置为 2/5。然后它调用 copy 方法来创建副本，这会向你的对象发送 copyWithZone: 消息。该方法创建一个新的 Fraction，将 f1 的值复制到其中，并返回结果。回到 main 中，你将该结果赋给 f2。随后将 f2 中的值设置为分数 1/3，验证这对原始分数 f1 没有影响。将程序中读取为

```
f2 = [f1 copy];
```

的行更改为：

```
f2 = f1;
```

并删除程序末尾对 f2 的 release，以查看你将获得的不同结果。

如果你的类可能被子类化，你的 copyWithZone: 方法将被继承。在这种情况下，你应该更改方法中读取为

```
Fraction *newFract = [[Fraction allocWithZone: zone] init];
```

的行，改为读取

```
Fraction *newFract = [[self class] allocWithZone: zone] init];
```

这样，你就从接收副本的类分配一个新对象。（例如，如果它已被子类化为名为 NewFraction 的类，请确保在继承的方法中分配一个新的 NewFraction 对象，而不是 Fraction 对象。）

如果你为一个超类也实现了 <NSCopying> 协议的类编写 copyWithZone: 方法，你应该首先在超类上调用 copy 方法来复制继承的实例变量，然后添加你自己的代码来复制你可能添加到类中的任何其他实例变量（如果有）。

你必须决定是要在类中实现浅拷贝还是深拷贝。只需为你的类的其他用户记录它，让他们知道。

## 432 第18章 对象复制

### 在设置器和获取器方法中复制对象

每当你实现设置器或获取器方法时，都应该考虑你在实例变量中存储什么，你在检索什么，以及是否需要保护这些值。例如，当你使用 setName: 方法为 AddressCard 对象设置名称时，请考虑这一点：

```
[newCard setName: newName];
```

假设 newName 是一个包含新卡片名称的字符串对象。假设在设置器例程中，你只是将参数赋给相应的实例变量：

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```

那么，如果程序后来更改了 newName 中包含的一些字符，你认为会发生什么？它也会无意中更改地址卡中相应的字段，因为两者都引用同一个字符串对象。

如你已经看到，更安全的方法是在设置器例程中复制对象，以防止这种无意的影响。我们通过使用 alloc 方法创建一个新字符串对象，然后使用 initWithString: 将其设置为方法提供的参数值来实现这一点。

你也可以编写一个使用 copy 的 setName: 方法版本，如下所示：

```
-(void) setName: (NSString *) theName
{
    name = [theName copy];
}
```

当然，为了使这个设置器例程对内存管理友好，你应该首先 autorelease 旧值，如下所示：

```
-(void) setName: (NSString *) theName
{
    [name autorelease];
    name = [theName copy];
}
```

如果你在实例变量的属性声明中指定 copy 属性，合成的方法将使用类的 copy 方法（你编写的或继承的）。因此，以下属性声明

```
@property (nonatomic, copy) NSString *name;
```

### 在设置器和获取器方法中复制对象 433

将生成一个表现如下的合成方法：

```
-(void) setName: (NSString *) theName
{
    if (theName == name) {
        [name release];
        name = [theName copy];
    }
}
```

这里使用 nonatomic 告诉系统不要用互斥锁（mutex，互斥）保护属性访问器。编写线程安全代码的人使用互斥锁来防止两个线程同时执行相同的代码，这种情况通常会导致严重问题。但这些锁会减慢程序速度，如果你知道这段代码只会在单线程中运行，可以避免使用它们。

如果未指定 nonatomic 或改为指定 atomic（这是默认值），则你的实例变量将受到互斥锁保护。此外，合成的获取器方法在返回值之前会对实例变量进行 retain 和 autorelease。在非垃圾回收环境中，这可以保护实例变量免遭被设置器方法调用覆盖，该调用在设置新值之前释放实例变量的旧值。获取器方法中的 retain 确保旧值不会被释放。

> > **注意**
> > 尽管在垃圾回收环境中 retain/autorelease 问题无关紧要（回忆那些方法调用被忽略），但互斥锁问题不是。因此，如果你的代码将在多线程环境中运行，请考虑使用 atomic 访问器方法。

关于保护实例变量值的相同讨论也适用于获取器例程。如果你返回一个对象，必须确保对返回值的更改不会影响实例变量的值。在这种情况下，你可以复制实例变量并返回该副本。

回到 copy 方法的实现，如果你正在复制包含不可变对象（例如不可变字符串对象）的实例变量，你可能不需要复制对象的内容。仅通过 retain 对象来创建对该对象的新引用可能就足够了。例如，如果你正在为 AddressCard 类实现 copy 方法，该类包含 name 和 email 成员，那么以下 copyWithZone: 实现就足够了：

```
-(AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard retainName: name andEmail: email];
    return newCard;
}
```

## 434 第18章 对象复制

```
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

这里没有使用 setNameAndEmail: 方法来复制实例变量，因为该方法会对其参数创建新副本，这将违背本练习的整个目的。相反，你只是使用一个名为 retainName:andEmail: 的新方法保留了两个变量。你本可以直接在 copyWithZone: 方法中设置 newCard 中的两个实例变量，但这涉及指针操作，到目前为止我们一直能够避免。当然，指针操作会更高效，并且不会让该类的用户接触到一个非公开使用的方法 [retainName:andEmail:] ，因此你可能需要在某个时候学习如何做到这一点——只是现在还不需要！

意识到你在这里可以通过保留实例变量（而不是对它们进行完整副本）来应付，因为复制卡片的所有者无法影响原始卡片的 name 和 email 成员。你可能需要花一点时间来验证这是否属实（提示：这与设置器方法有关）。

### 练习

- 1. 根据 NSCopying 协议为 AddressBook 类实现一个 copy 方法。同时实现 mutableCopy 方法是否有意义？为什么或为什么不？

- 2. 修改第8章中定义的 Rectangle 和 XYPoint 类，使其符合 <NSCopying> 协议。为两个类都添加 copyWithZone: 方法。确保 Rectangle 使用 XYPoint 的 copy 方法复制其 XYPoint 成员 origin。为这些类实现可变和不可变副本是否有意义？请解释。

- 3. 创建一个 NSMutableDictionary 字典对象并用一些键/值对填充它。然后创建可变和不可变副本。制作的是深拷贝还是浅拷贝？验证你的答案。

- 4. 在本章实现的 copyWithZone: 方法中，谁负责释放为新 AddressCard 分配的内存？为什么？


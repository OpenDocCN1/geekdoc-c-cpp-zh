

回到程序 15.8，print 方法试图以类似索引卡（Rolodex 卡，有人还记得那些吗？）的格式，为用户呈现一个地址卡的精美显示。传递给 `NSLog` 的 `->` 运算符表示在 31 个字符的字段宽度内左对齐显示 UTF8 C 字符串。这确保了地址卡的右边缘在输出中对齐。在本示例中，它仅出于美观原因使用。

有了 AddressCard 类后，你可以编写一个测试程序来创建地址卡、设置其值并显示它（参见程序 15.8）。

## Program 15.8 测试程序

```
#import "AddressCard.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewla337@axlc.com";
    AddressCard *card1 = [[AddressCard alloc] init];

    [card1 setName: aName];
    [card1 setEmail: aEmail];

    [card1 print];

    [card1 release];
    [pool drain];

    return 0;
}
```

## Program 15.8 输出

![](img/5fde706c2403471710635b881cbb8ab4_353_0.png)

在这个程序中，这一行

```
[card1 release];
```

用于释放地址卡所使用的内存。你应该从之前的讨论中意识到，以这种方式释放 AddressCard 对象并不会同时释放你为其名称和电子邮件成员分配的内存。为了使 AddressCard 没有内存泄漏，你需要重写 dealloc 方法，以便在释放 AddressCard 对象的内存时释放这些成员。

这是 AddressCard 类的 dealloc 方法：

```
- (void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
```

dealloc 方法必须在使用 super 销毁对象本身之前释放其自身的实例变量。这是因为对象在被释放后就不再有效。

为了使 AddressCard 没有内存泄漏，你还必须修改 setName: 和 setEmail: 方法，以释放存储在各自实例变量中的对象所使用的内存。如果有人更改卡片上的名称，你需要在用新名称替换旧名称之前，先释放旧名称所占用的相应内存。同样，对于电子邮件地址，你必须在用新地址替换之前先释放其使用的内存。

这些是新的 setName: 和 setEmail: 方法，它们确保我们有一个正确处理内存管理的类：

```
- (void) setName: (NSString *) theName
{
    if (name != theName) {
        [name release];
        name = [[NSString alloc] initWithString: theName];
    }
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    if (email != theEmail) {
        [email release];
        email = [[NSString alloc] initWithString: theEmail];
    }
}
```

你可以向 nil 对象发送消息；因此，消息表达式

```
[name release];
```

和

```
[email release];
```

即使 name 或 email 之前未被设置也是可以的。if 测试的存在是为了防止有人将设置器中已经存储在实例变量中的同一个对象发送进去。该测试防止对象在 initWithString: 方法有机会使用它之前，可能被 release 方法销毁。如果传入的对象与存储的对象相同，我们根本不需要做任何工作。

## 合成的 AddressCard 方法

现在我们已经讨论了编写访问器方法 setName: 和 setEmail: 的正确方法，并且你理解了重要原则，我们可以回过头来让系统为你生成访问器方法。请考虑 AddressCard 接口文件的第二个版本：

```
#import <Foundation/Foundation.h>
@interface AddressCard: NSObject
{
    NSString *name;
    NSString *email;
}
@property (copy, nonatomic) NSString *name, *email;
-(void) print;
@end
```

这一行

```
@property (copy, nonatomic) NSString *name, *email;
```

列出了属性的 copy 和 nonatomic 特性。copy 特性表示在其设置器方法中制作实例变量的副本，就像你在编写的版本中所做的那样。默认操作是不制作副本，而是执行简单的赋值（即默认属性 assign），正如我们最近讨论的，这是一种不正确的方法。

nonatomic 特性指定 getter 方法在返回其实例变量的值之前不应保留或自动释放该实例变量。第 18 章将更详细地讨论这个主题。

程序 15.9 是新的 AddressCard 实现文件，指定访问器方法应被合成。

## Program 15.9 带有合成方法的 AddressCard.m 实现文件

```
#import "AddressCard.h"
@implementation AddressCard
@synthesize name, email;
-(void) print
{
    NSLog (@"------------------");
    NSLog (@"*");
    NSLog (@" %-31s ", [name UTF8String]);
    NSLog (@" %-31s ", [email UTF8String]);
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@"*");
    NSLog (@" 0 0");
    NSLog (@"------------------");
}
```

现在让我们向 AddressCard 类添加另一个方法。你可能希望用一次调用同时设置卡片的名称和电子邮件字段。为此，添加一个新方法 setName:andEmail:。新方法如下所示：

```
- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

回顾一下，编写
self.name = theName;
与编写
[self setName: theName];
相同，因此使用实例变量的设置器方法。与之形成对比的是编写
name = theName;
它绕过设置器，直接将参数的值赋给实例变量。

通过依赖合成的设置器方法来设置适当的实例变量（而不是在方法内部直接设置它们），你增加了一层抽象，因此使程序对其内部数据结构稍微更独立一些。你还利用了合成属性的特性，在这种情况下，它是复制而不是赋值给实例变量。
程序 15.9 测试你的新方法。

## Program 15.9 测试程序

```
#import "AddressCard.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewla337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];

    [card1 print];
    [card2 print];
    [card1 release];
    [card2 release];

    [pool drain];

    return 0;
}
```

## Program 15.9 输出

```
Julia Kochan
jewla337@axlc.com

0   0
```

```
Tony Iannino
tony.iannino@techfitness.com

0   0
```

## AddressBook 类

你的 AddressCard 类似乎工作正常。如果你想处理大量的 AddressCard 呢？将它们收集在一起是有意义的，这正是你将通过定义一个名为 AddressBook 的新类来做的事情。AddressBook 类将存储地址簿的名称和一组 AddressCard，你将把它们存储在一个数组对象中。首先，你将希望能够创建一个新地址簿、向其中添加新地址卡、查找其中有多少个条目以及列出其内容。稍后，你将希望能够搜索地址簿、删除条目、可能编辑现有条目、对其进行排序，甚至复制其内容。

让我们从一个简单的接口文件开始（参见程序 15.10）。

## Program 15.10 AddressBook.h 接口文件

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(id)   initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(int)  entries;
-(void) list;
-(void) dealloc;
@end
```

initWithName: 方法设置用于保存地址卡的初始数组并存储簿的名称，而 addCard: 方法将 AddressCard 添加到簿中。entries 方法报告簿中地址卡的数量，list 方法提供其全部内容的简洁列表。程序 15.10 显示了 AddressBook 类的实现文件。

## Program 15.10 AddressBook.m 实现文件

```
#import "AddressBook.h"

implementation AddressBook;

// set up the AddressBook's name and an empty book
- (id) initWithName: (NSString *) name
{
    self = [super init];
```


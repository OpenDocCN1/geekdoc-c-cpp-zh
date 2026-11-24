

for ( AddressCard *nextCard in book )
    if ( [[nextCard name] caseInsensitiveCompare: theName] == NSOrderedSame )
        return nextCard;
return nil;
}

如果将此方法的声明放在接口文件中，定义放在实现文件中，则可以编写测试程序来试用新方法。程序 15.11 展示了这样的程序，其输出紧随其后。

## 程序 15.11 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwolfe3173@aol.com";
    NSString *bName = @"Tony Ianno";
    NSString *bEmail = @"tony.lamiano@techfitness.com";
    NSString *cName = @"Steve Kochan";
    NSString *cEmail = @"stevekocham@wood.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [AddressBook alloc];
    AddressCard *myCard;

    // First set up our four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // Look up a person by name
    NSLog (@"Stephen Kochan");
    myCard = [myBook lookup: @"stephen kochan"];

    if (myCard == nil)
        [myCard print];
    else
        NSLog (@"not found");

    // Try another lookup
    NSLog (@"Lookup: Haibo Zhang");
    myCard = [myBook lookup: @"Haibo Zhang"];

    if (myCard == nil)
        [myCard print];
    else
        NSLog (@"not found");

    [card1 release];
    [card2 release];
    [card3 release];
    [card4 release];
    [myBook release];

    [pool drain];

    return 0;
}
```

## 程序 15.11 输出

查找: Stephen Kochan

![](img/baa6a987bf81f56f303131b940ee64a8_368_0.png)

查找: Haibo Zhang
未找到！

当查找方法在地址簿中找到 Stephen Kochan 时（利用了不区分大小写的匹配这一事实），该方法将生成的地址卡交给 addressCard 的 print 方法进行显示。在第二次查找的情况下，名字 Haibo Zhang 未被找到。

此查找消息非常原始，因为它需要找到整个名字的精确匹配。更好的方法应能执行部分匹配并处理多个匹配项。例如，消息表达式

```
[myBook lookup: @"steve"]
```

可以匹配 "Steve Kochan"、"Fred Stevens" 和 "steve levy" 的条目。由于会存在多个匹配项，一个好的方法可能是创建一个包含所有匹配项的数组，并将该数组返回给方法调用者（参见本章末尾的练习 2），如下所示：

```
matches = [myBook lookup: @"steve"];
```

## 从地址簿中删除某人

没有删除条目功能的地址簿管理器是不完整的，即使它允许添加条目。你可以创建一个 removeCard: 方法来从地址簿中删除特定的 AddressCard。另一种可能性是创建一个 remove: 方法，根据姓名删除某人（参见本章末尾的练习 6）。

由于你对接口文件做了一些更改，程序 15.12 再次展示了它，其中包含新的 removeCard: 方法。其后是新的 removeCard: 方法。

## 程序 15.12 AddressBook.h 接口文件

```
#import "Foundation/NSArray.h"
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(AddressBook *) initWithName: (NSString *) name;

-(void) addCard: (AddressCard *) theCard;
-(void) removeCard: (AddressCard *) theCard;

-(AddressCard *) lookup: (NSString *) theName;
-(int) entries;
-(void) list;

@end
```

360 第 15 章 数字、字符串和集合

下面是新的 removeCard 方法：

```
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

就被视为相同对象的目的而言，我们使用的是内存中相同位置的概念。因此，removeObjectIdenticalTo: 方法不认为两个包含相同信息但位于内存不同位置的地址卡是相同的（例如，如果你复制了一个 AddressCard，就可能发生这种情况）。

顺便说一句，removeObjectIdenticalTo: 方法会删除所有与其参数相同的对象。然而，只有当你的数组中存在同一对象的多个实例时，这才是个问题。

你可以采用更复杂的方法来处理相等对象：使用 removeObject: 方法，然后为自己的类编写 isEqual: 方法来测试两个对象是否相等。如果使用 removeObject:，系统会自动为数组中的每个元素调用 isEqual: 方法，并传入两个元素进行比较。在此例中，由于你的地址簿包含 AddressCard 对象作为其元素，你需要向该类添加一个 isEqual: 方法（你将覆盖该类从 NSObject 继承的方法）。然后该方法可以自行决定如何判断相等性。比较两个对应的姓名和电子邮件是合理的。如果两者都相等，则可以从方法中返回 YES；否则，返回 NO。你的方法可能如下所示：

```
-(BOOL) isEqual: (AddressCard *) theCard
{
    if ([name isEqualToString: theCard.name] == YES &&
        [email isEqualToString: theCard.email] == YES)
        return YES;
    else
        return NO;
}
```

请注意，其他 NSArray 方法（如 containsObject: 和 indexOfObject:）也依赖这种 isEqual: 策略来判断两个对象是否被视为相等。

程序 15.12 测试新的 removeCard: 方法。

## 程序 15.12 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwolfe1373@aol.com";
    NSString *aInternet = @"www.jewelsofthesea.com";
    NSString *aHome = @"tony_ianninos@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"stevekocham@wood.com";
    NSString *cInternet = @"www.classroomM.com";
    NSString *cHome = @"baker";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc] init];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];

    // Look up a person by name
    NSLog (@"Stephen Kochan");
    myCard = [myBook lookup: @"Stephen Kochan"];

    if (myCard != nil)
        [myCard print];
    else
        NSLog (@"not found");
}
```

第 15 章 数字、字符串和集合

```
// Now remove the entry from the phone book

[myBook removeCard: myCard];
[myBook list]; // verify it's gone

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];
[pool drain];

return 0;
}
```

## 程序 15.12 输出

查找: Stephen Kochan

```
Stephen Kochan
steve@kochan-wood.com

0   0
```

```
====== Contents of: Linda's Address Book ======
Julia Kochan jewels337@aol.com
Tony Iammino tony.iammino@techfitness.com
Jamie Baker jbaker@kochan-wood.com
================================================
```

在查找地址簿中的 Stephen Kochan 并确认他存在后，你将生成的 AddressCard 传递给新的 removeCard: 方法将其删除。地址簿的最终列表验证了删除操作。

## 对数组进行排序

如果你的地址簿包含大量条目，按字母顺序排列可能很方便。你可以通过向 AddressBook 类添加排序方法，并利用名为 sortUsingSelector: 的 NSMutableArray 方法来轻松实现。该方法将一个选择器作为其参数，sortUsingSelector: 方法使用该选择器来比较两个元素。数组可以包含任何类型的对象，因此实现排序的唯一方法是


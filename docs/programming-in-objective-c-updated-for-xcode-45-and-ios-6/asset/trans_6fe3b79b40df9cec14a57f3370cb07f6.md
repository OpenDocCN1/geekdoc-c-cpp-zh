

## 编写编码和解码方法

基本的 Objective-C 类对象，如 NSString、NSArray、NSDictionary、NSSet、NSDate、NSNumber 和 NSData，可以按照刚才描述的方式进行归档和恢复。这也包括嵌套对象，例如包含字符串甚至其他数组对象的数组。

这意味着你不能直接使用这种技术归档你的 AddressBook，因为 Objective-C 系统不知道如何归档 AddressBook 对象。如果你尝试通过插入如下代码行来归档它：

```
[NSKeyedArchiver archiveRootObject: myAddressBook toFile: @"addressbook.archive"];
```

并在程序中运行，你会看到以下消息：

```
*** -[AddressBook encodeWithCoder:]: selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -[AddressBook encodeWithCoder:]: selector not recognized
archiveTest: received signal: Trace/BPT trap
```

从错误消息中可以看出，系统正在 AddressBook 类中查找名为 encodeWithCoder: 的方法，但你从未定义过这样的方法。

要归档列表中未包含的对象，你必须告诉系统如何归档（或编码）你的对象，以及如何解档（或解码）它们。这是通过在类定义中添加 encodeWithCoder: 和 initWithCoder: 方法来完成的，依据是 <NSCoding> 协议。对于我们的地址簿示例，你需要将这些方法添加到 AddressBook 和 AddressCard 类中。

每次归档器想要编码指定类中的对象时，都会调用 encodeWithCoder: 方法，该方法告诉它如何执行此操作。类似地，每次要解码指定类中的对象时，都会调用 initWithCoder: 方法。

通常，编码器方法应指定如何归档要保存的对象中的每个实例变量。幸运的是，你在做这件事时有帮助。对于前面描述的基本 Objective-C 类，你可以使用 encodeObject:forKey: 方法。对于基本的底层 C 数据类型（如整数和浮点数），你使用表 19.1 中列出的方法之一。解码器方法 initWithCoder: 的工作方式相反。你使用 decodeObjectForKey: 来解码基本 Objective-C 类，并为基本数据类型使用表 19.1 中显示的相应解码器方法。

## 表 19.1 键归档中基本数据类型的编码和解码

| 编码器 | 解码器 |
|---|---|
| encodeBool:forKey: | decodeBool:forKey: |
| encodeInt:forKey: | decodeInt:forKey: |
| encodeInt32:forKey: | decodeInt32:forKey: |
| encodeInt64:forKey: | decodeInt64:forKey: |
| encodeFloat:forKey: | decodeFloat:forKey: |
| encodeDouble:forKey: | decodeDouble:forKey: |

程序 19.5 将两个编码和解码方法添加到 AddressCard 和 AddressBook 类中。

## 程序 19.5 AddressCard.h 接口文件

```
#import <Foundation/NSObjCRuntime.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSKeyedArchiver.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>
{
    NSString *name;
    NSString *email;
}

@property (copy, nonatomic) NSString *name, *email;

-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;
-(void) print;

// Additional methods for NSCopying protocol
-(AddressCard *) copyWithZone: (NSZone *) zone;
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail;

@end
```

这些是用于 AddressCard 类的两个新方法，需要添加到实现文件中：

```
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];

    return self;
}
```

## 第 19 章 归档

编码方法 `encodeWithCoder:` 将 `NSCoder` 对象作为其参数传递。由于你的 `AddressCard` 类直接继承自 `NSObject`，你不需要担心编码继承的实例变量。如果你需要，并且知道你的类的超类符合 `NSCoding` 协议，你应该用类似下面的语句开头你的编码方法，以确保继承的实例变量被编码：

```
[super encodeWithCoder: encoder];
```

你的地址簿有两个名为 `name` 和 `email` 的实例变量。因为它们都是 `NSString` 对象，你可以使用 `encodeObject:forKey:` 方法依次对它们进行编码。这两个实例变量随后被添加到归档中。

`encodeObject:forKey:` 方法对对象进行编码，并将其存储在指定的键下，以便稍后使用该键进行检索。键名是任意的，只要你在检索（解码）数据时使用的名称与归档（编码）时使用的名称相同，你就可以指定任何喜欢的键。唯一可能出现冲突的情况是，如果同一个键用于正在编码的对象的子类。为了防止这种情况发生，你可以在构建归档的键时将类名放在实例变量名称前面，就像在程序 19.5 中所做的那样。

请注意，`encodeObject:forKey:` 可以用于任何在其类中实现了相应 `encodeWithCoder:` 方法的对象。

解码过程是相反的。传递给 `initWithCoder:` 的参数同样是一个 `NSCoder` 对象。你不需要担心这个参数；只需记住它是接收你想要从归档中提取的每个对象的消息的对象。

同样，由于我们的 `AddressCard` 类直接继承自 `NSObject`，你不需要担心编码继承的实例变量。如果你需要，你会在解码方法的开头插入类似下面的行（假设你的类的超类符合 `NSCoding` 协议）：

```
self = [super initWithCoder: decoder];
```

然后通过调用 `decodeObjectForKey:` 方法并传递用于编码该变量的相同键来解码每个实例变量。

类似于你的 `AddressCard` 类，你将编码和解码方法添加到 `AddressBook` 类中。你在接口文件中需要更改的唯一行是 `@interface` 指令，以声明 `AddressBook` 类现在符合 `NSCoding` 协议。更改如下：

```
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

以下是要包含在实现文件中的方法定义：

```
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject: book forKey: @"AddressBook"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
    book = [[decoder decodeObjectForKey: @"AddressBook"] retain];
    return self;
}
```

接下来显示的测试程序是程序 19.6。

## 程序 19.6 测试程序

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSString *aName = @"Julia Kochan";
    NSString *bName = @"Joe Smith";
    NSString *cName = @"Tony Iannino";
    NSString *dName = @"tony_iannino@techfitness.com";
    NSString *eName = @"Stephen Kochan";
    NSString *fName = @"steve@classroomM.com";
    NSString *gName = @"Jane Baker";
    NSString *hName = @"jane baker@hotmail.com";
    NSString *iName = @"j baker@hitM.com";

    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc]];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    myBook = [myBook initWithName: @"Steve's Address Book"];
```


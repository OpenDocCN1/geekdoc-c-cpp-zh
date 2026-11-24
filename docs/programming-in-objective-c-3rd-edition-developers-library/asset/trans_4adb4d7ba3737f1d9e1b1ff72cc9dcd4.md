

[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
 strVal = [[decoder decodeObjectForKey: @"FoostrVal"] retain];
 intVal = [decoder decodeIntForKey: @"FooIntVal"];
 floatVal = [decoder decodeFloatForKey: @"FooFloatVal"];
 return self;
}
@end

编码例程首先使用 encodeObject:forKey: 方法对字符串值 strVal 进行编码，如前所示。

在程序 19.8 中，创建了一个 Foo 对象，将其归档到文件，然后解档并显示。

## 程序 19.8 测试程序

```
#import <Foundation/Foundation.h>
#import "Foo.h" // Definition for our Foo class
int main (int argc, char *argv[]) {
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
 Foo *myFoo;
 Foo *myFoo2;
 [myFoo setStrVal: @"This is the string"];
 [myFoo setIntVal: 12345];
 [myFoo setFloatVal: 98.6];
 [NSKeyedArchiver archiveRootObject: myFoo toFile: @"foo.arch"];
 myFoo2 = [[NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"]
 NSLog (@"%@\n%@\n%@", [myFoo2 strVal], [myFoo2 intVal],
 [myFoo2 floatVal]);
 [pool drain];
 return 0;
}
```

## 程序 19.8 输出

```
This is the string
12345
98.6
```

以下消息将对象中的三个实例变量进行归档：

```
[encoder encodeObject: strVal forKey: @"FoostrVal"];
[encoder encodeInt: intVal forKey: @"FooIntVal"];
[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
```

表 19.1 中未列出某些基本数据类型，例如 `char`、`short`、`long` 和 `long long`；你必须确定数据对象的大小并使用相应的例程。例如，`short int` 通常为 16 位，`int` 和 `long` 可以是 32 位或 64 位，而 `long long` 为 64 位。（你可以使用第 13 章“理解 C 语言特性”中描述的 `sizeof` 运算符来确定任何数据类型的大小。）因此，要归档 `short int`，请先将其存储在 `int` 中，然后使用 `encodeIntForKey:` 进行归档。要取回它，请反转过程：使用 `decodeIntForKey:`，然后将其赋值给你的 `short int` 变量。

## 使用 NSData 创建自定义归档

你可能不希望像之前的程序示例中那样，直接使用 `archiveRootObject:toFile:` 方法将对象写入文件。例如，你可能希望收集一些或所有对象，并将它们存储在单个归档文件中。你可以在 Objective-C 中使用名为 `NSData` 的数据对象类来实现这一点，我们在第 16 章“使用文件”中简要介绍过它。

如前所述，第 16 章中提到，`NSData` 对象可用于预留一块内存区域，用于存储数据。此数据区域的典型用途可能是为随后将写入文件的数据提供临时存储，或者用于保存从磁盘读取的文件内容。创建可变数据区域的最简单方法是使用 `data` 方法：

```
dataArea = [NSMutableData data];
```

这将创建一个空缓冲区，其大小会在程序执行过程中根据需要动态扩展。

举个简单的例子，假设你想将通讯录和一个 `Foo` 对象归档到同一个文件中。为此示例，假设你已为 `AddressBook` 和 `AddressCard` 类添加了键控归档方法（参见程序 19.9）。

## 程序 19.9

```
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo
    *myPool = [[Foo alloc] init];
    NSMutableData
    *dataArea;
    NSKeyedArchiver
    *archiver;
    AddressBook
    *myBook;

    // Insert code from Program 19.7 to create an Address Book
    // in myBook containing four address cards

    [myPool setStrVal: @"This is the string"];
    [myPool setIntVal: 12345];
    [myPool setFloatVal: 98.6];

    // Set up a data area and connect it to an NSKeyedArchiver object
    dataArea = [NSMutableData data];

    archiver = [[NSKeyedArchiver alloc]
        initForWritingWithMutableData: dataArea];
    // Now we can begin to archive objects
    [archiver encodeObject: myBook forKey: @"myAddressBook"];
    [archiver encodeObject: myPool forKey: @"myPool"];
    [archiver finishEncoding];

    // Write the data area to a file
    if ([dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");

    [archiver release];

    [myPool release];
    [pool drain];

    return 0;
}
```

分配 NSKeyedArchiver 对象后，会向其发送 initForWritingWithMutableData: 消息以指定写入归档数据的区域；这就是你之前创建的 NSMutableData 区域 dataArea。存储在 archiver 中的 NSKeyedArchiver 对象现在可以接收编码消息，以归档程序中的对象。事实上，在接收到 finishEncoding 消息之前，它会将所有编码消息归档并存储在指定的数据区域中。

这里有两个对象需要编码——第一个是你的通讯录，第二是你的 Foo 对象。你可以对这些对象使用 encodeObject:forKey:，因为你之前已为 AddressBook、AddressCard 和 Foo 类实现了编码器和解码器方法。（理解这一概念很重要。）

归档完两个对象后，向归档器对象发送 finishEncoding 消息。此后无法再编码任何对象，你需要发送此消息以完成归档过程。

你预留并命名为 dataArea 的区域现在包含了你的归档对象，其形式可用于写入文件。消息表达式

```
[dataArea writeToFile: @"myArchive" atomically: YES]
```

向数据流发送 writeToFile:atomically: 消息，要求其将数据写入你命名为 myArchive 的指定文件。

如 if 语句所示，writeToFile:atomically: 方法返回一个 BOOL 值：如果写入操作成功则为 YES，如果失败则为 NO（可能是指定了无效的文件路径名，或者文件系统已满）。

从归档文件恢复数据很简单：只需逆向操作即可。首先，你需要像之前一样分配一个数据区域。接下来，将归档文件读入数据区域；然后创建一个 NSKeyedUnarchiver 对象，并指示其从指定区域解码数据。你必须调用解码方法来提取和解码归档的对象。完成后，向 NSKeyedUnarchiver 对象发送 finishDecoding 消息。

程序 19.10 演示了所有这些操作。

## 程序 19.10

```
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSData *data;
    NSKeyedUnarchiver *unarchiver;
    Foo
    *myFoo;
    AddressBook
    *myBook;
    // Read in the archive and connect an
    // NSKeyedUnarchiver object to it
    data = [NSData dataWithContentsOfFile: @"myArchive"];
    if (! data) {
    NSLog ("Can't read back archive file!");
    return 1;
    }
    unarchiver = [[NSKeyedUnarchiver alloc]
    initForReadingWithData: data];
    // Decode the objects we previously stored in the archive
    myBook = [unarchiver decodeObjectForKey: @"myAddressBook"];
    myFoo = [unarchiver decodeObjectForKey: @"myFoo"];
    [unarchiver finishDecoding];
    [unarchiver release];
    // Verify that the restore was successful
    [myBook list];
    NSLog (@"%@\n%@\n%g", [myFoo strVal],
    [myFoo intVal], [myFoo floatVal]);
    [pool release];
    return 0;
}
```

## 程序 19.10 输出

```
======= Contents of: Steve's Address Book =======
Jamie Baker jbaker@hitmail.com
Julia Kochan jewls337@axlc.com
Stephen Kochan steve@steve_kochon.com
Tony Iannino tony.iannino@techfitness.com
======= Contents of: Steve's Address Book =======
This is the string
12345
98.6
```

输出验证了通讯录和你的 Foo 对象已成功从归档文件中恢复。

## 使用归档器复制对象

在程序 18.2 中，你尝试复制一个包含可变字符串元素的数组，并了解了如何对数组进行浅拷贝。也就是说，实际的字符串本身并未被复制——只复制了对它们的引用。

你可以使用 Foundation 的归档功能来创建对象的深拷贝。例如，程序 19.11 通过将 dataArray 归档到缓冲区，然后解档并将结果赋值给 dataArray2，从而将 dataArray 复制到 dataArray2。此过程不需要使用文件；归档和解档过程都可以在内存中完成。

## 程序 19.11

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray;

    dataArray = [NSMutableArray arrayWithObjects:
                 [NSMutableString stringWithString: @"one"],
                 [NSMutableString stringWithString: @"two"],
                 [NSMutableString stringWithString: @"three"],
                 nil];

    NSMutableArray *dataArray2;
    NSMutableString *mstr;

    // Make a deep copy using the archiver
    NSData *data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
    dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

    mstr = [dataArray2 objectAtIndex: 0];
    [mstr appendString: @"ONE!"];

    NSLog (@"dataArray: ");
    for ( NSString *elem in dataArray )
        NSLog (@"%@", elem);

    NSLog (@"dataArray2: ");
    for ( NSString *elem in dataArray2 )
        NSLog (@"%@", elem);

    [pool drain];
    return 0;
}
```





```
return 0;
}
```

## 程序 19.2 输出

点击此处查看代码图片

> 归档：为以后使用而存储对象。
> 抽象类：定义供其他类继承的类。
> 采用：实现协议中定义的所有方法。

你的属性列表不需要由 Objective-C 程序创建；属性列表可以来自任何来源。你可以使用简单的文本编辑器创建自己的属性列表，也可以使用 OS X 系统中 /Developer/Applications/Utilities 目录下的 Property List Editor 程序。如果你打算在应用程序中使用属性列表，可能需要查看 NSPropertyListSerialization 类，它允许以机器可移植的方式将属性列表写入文件和从文件读取。

## 使用 NSKeyedArchiver 进行归档

一种更灵活的方法使你能够将任何类型的对象保存到文件中，而不仅仅是字符串、数组和字典。这是通过使用 NSKeyedArchiver 类创建键归档来完成的。

Mac OS X 自 10.2 版本起就支持键归档。在此之前，顺序归档是使用 NSArchiver 类创建的。顺序归档要求归档中的数据必须以写入时完全相同的顺序读回。

键归档是指归档中的每个字段都有一个名称。当你归档一个对象时，你为它指定一个名称，即键。当你从归档中检索它时，你使用相同的键进行检索。这样一来，对象可以以任意顺序写入归档并从中检索。此外，如果向类添加或移除了新的实例变量，你的程序可以对此进行处理。

程序 19.3 显示，可以使用 NSKeyedArchiver 类的 archiveRootObject:toFile: 方法将词汇表保存到磁盘上的文件中。

## 程序 19.3

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary = @{
            @"abstract class":
            @"A class defined so other classes can inherit from it.",
            @"adopt":
            @"To implement all the methods defined in a protocol",
            @"archiving":
            @"Storing an object for later use. "
        };
    }
    [NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
    return 0;
}
```

程序 19.3 在终端中不会产生任何输出。但是，语句

点击此处查看代码图片

```
[NSKeyedArchiver archiveRootObject: glossary toFile: @"glossary.archive"];
```

将字典 glossary 写入文件 glossary.archive。可以为文件指定任何路径名。在此示例中，文件被写入当前目录。

创建的归档文件稍后可以通过使用 NSKeyedUnarchiver 的 unarchiveObjectWithFile: 方法读入你的程序，如程序 19.4 所示。

## 程序 19.4

点击此处查看代码图片

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSDictionary *glossary;
        glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
            @"glossary.archive"];
        for ( NSString *key in glossary )
            NSLog (@"%@: %@", key, [glossary key]);
    }
    return 0;
}
```

## 程序 19.4 输出

点击此处查看代码图片

抽象类：可供其他类继承的类。
采用：实现协议中定义的所有方法。
归档：为以后使用而存储对象。

## 该语句

点击此处查看代码图片

```
glossary = [NSKeyedUnarchiver unarchiveObjectWithFile:
    @"glossary.archive"];
```

会打开指定的文件并读取其内容。该文件必须是先前归档操作的结果。你可以为文件指定完整路径名或相对路径名，如示例所示。

词汇表恢复后，程序只需枚举其内容以验证恢复是否成功。

## 编写编码和解码方法

正如刚才所述，NSString、NSArray、NSDictionary、NSSet、NSDate、NSNumber 和 NSData 等基本 Objective-C 类对象可以以这种方式进行归档和恢复。这还包括嵌套对象，例如包含字符串甚至其他数组对象的数组。

这意味着你不能直接使用这种技术归档在第 15 章中开发的 AddressBook，因为 Objective-C 系统不知道如何归档 AddressBook 对象。如果你尝试通过插入类似下面这样的行来归档它：

点击此处查看代码图片

```
[NSKeyedArchiver archiveRootObject: myAddressBook toFile: @"addrbook.arch"];
```

到你的程序中，运行程序时会得到以下消息：

点击此处查看代码图片

```
*** -[AddressBook encodeWithCoder:]: selector not recognized
*** Uncaught exception: <NSInvalidArgumentException>
*** -[AddressBook encodeWithCoder:]: selector not recognized
archiveTest: received signal: Trace/BPT trap
```

从错误消息中可以看出，系统正在 AddressBook 类中查找名为 encodeWithCoder: 的方法，但你从未定义过这样的方法。

要归档列表中未提及的对象，你必须告诉系统如何归档（或编码）你的对象，以及如何解档（或解码）它们。这是通过根据 <NSCoding> 协议向类定义中添加 encodeWithCoder: 和 initWithCoder: 方法来完成的。对于我们的地址簿示例，你需要将这些方法添加到 AddressBook 和 AddressCard 类中。

每次归档器想要编码指定类的对象时，都会调用 encodeWithCoder: 方法，该方法告诉它如何执行编码。类似地，每次要解码指定类的对象时，都会调用 initWithCoder: 方法。

通常，编码方法应指定如何归档要保存的对象中的每个实例变量。幸运的是，你在做这件事时有帮助。对于前面描述的基本 Objective-C 类，你可以使用 encodeObject:forKey: 方法。对于基本的底层 C 数据类型（例如整数和浮点数），你使用表 19.1 中列出的方法之一。解码方法 initWithCoder: 的工作方式相反：你使用 decodeObject:forKey: 来解码基本 Objective-C 类，并使用表 19.1 中显示的相应解码方法来处理基本数据类型。

| 编码器 | 解码器 |
|---|---|
| encodeBool:forKey: | decodeBool:forKey: |
| encodeInt:forKey: | decodeInt:forKey: |
| encodeInt32:forKey: | decodeInt32:forKey: |
| encodeInt64:forKey: | decodeInt64:forKey: |
| encodeFloat:forKey: | decodeFloat:forKey: |
| encodeDouble:forKey: | decodeDouble:forKey: |

## 表 19.1 键归档中基本数据类型的编码和解码

程序 19.5 将两个编码和解码方法添加到 AddressCard 和 AddressBook 类中。

## 程序 19.5 AddressCard.h 接口文件

![](img/5c938370611bc26a999128688b854a97_417_0.png)

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject <NSCoding, NSCopying>

@property (copy, nonatomic) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (NSCComparisonResult) compareNames: (id) element;
- (void) print;

// Additional method for NSCopying protocol
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;

@end
```

以下是要添加到实现文件中用于 AddressCard 类的两个新方法：

![](img/5c938370611bc26a999128688b854a97_417_1.png)

```
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObject:forKey: @"AddressCardName"];
    email = [decoder decodeObject:forKey: @"AddressCardEmail"];

    return self;
}
```

编码方法 `encodeWithCoder:` 将 `NSCoder` 对象作为其参数传递。因为你的 `AddressCard` 类直接继承自 `NSObject`，所以你不需要担心编码继承的实例变量。如果你需要，并且知道你的类的超类符合 `NSCoding` 协议，则应该用类似下面的语句开头你的编码方法，以确保继承的实例变量被编码：

点击此处查看代码图片

```
[super encodeWithCoder: encoder];
```

你的地址簿有两个名为 `name` 和 `email` 的实例变量。因为它们都是 `NSString` 对象，所以你可以使用 `encodeObject:forKey:` 方法依次对它们进行编码。然后将这两个实例变量添加到归档中。

`encodeObject:forKey:` 方法对对象进行编码，并在指定的键下存储它，以便以后使用该键进行检索。键名是任意的，只要你在检索（解码）数据时使用的名称与归档（编码）时使用的名称相同，就可以指定任何喜欢的键。唯一可能出现冲突的情况是，如果同一个键用于正在编码的对象的子类。为防止这种情况发生，你可以在构建归档的键时将类名放在实例变量名称前面，如程序 19.5 所示。

请注意，`encodeObject:forKey:` 可用于任何在其类中实现了相应 `encodeWithCoder:` 方法的对象。

解码过程正好相反。传递给 `initWithCoder:` 的参数同样是一个 `NSCoder` 对象。你不需要担心这个参数；只需记住，它是用于向你想要从归档中提取的每个对象发送消息的对象。

同样，因为 `AddressCard` 类直接继承自 `NSObject`，你不需要担心解码继承的实例变量。如果你需要，则会在解码方法开头插入类似下面的行（假设你的类的超类符合 `NSCoding` 协议）：

点击此处查看代码图片

```
self = [super initWithCoder: decoder];
```

然后通过调用 `decodeObject:forKey:` 方法并传递用于编码该变量的相同键来解码每个实例变量。

与你的 `AddressCard` 类类似，你将编码和解码方法添加到 `AddressBook` 类中。你在接口文件中需要更改的唯一一行是 `@interface` 指令，用于声明 `AddressBook` 类现在符合 `NSCoding` 协议。更改如下：

点击此处查看代码图片

```
@interface AddressBook: NSObject <NSCoding, NSCopying>
```

以下是要包含在实现文件中的方法定义：

点击此处查看代码图片

```
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject: book forKey: @"AddressBookBook"];
}
```

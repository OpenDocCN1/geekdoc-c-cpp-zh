

（互斥）锁。编写线程安全代码的人使用互斥锁来防止两个线程同时执行相同的代码，这种情况往往会导致严重问题。但是，这些锁会减慢程序运行速度，如果你知道这段代码只会在单线程中运行，就可以避免使用它们。

如果未指定 nonatomic 或改为指定 atomic（这是默认值），则你的实例变量将受到互斥锁保护。这确保了对实例变量的独占访问，并防止了在多线程应用程序中多个线程同时尝试访问同一实例变量时可能出现的潜在竞态条件。

### 注意

属性没有 mutableCopy 特性。因此，使用 copy 特性，即使是针对可变实例变量，也会导致执行 copyWithZone: 方法，按惯例，该方法会生成对象的不可变副本。

关于保护实例变量值的相同讨论也适用于 getter 方法。如果你返回一个可变对象，请确保对返回值的更改不会影响实例变量的值。在这种情况下，你可以复制实例变量并返回该副本，而不是原始值。

回到 copy 方法的实现，如果你要复制包含不可变对象（例如不可变字符串对象）的实例变量，可能不需要重新复制对象的内容。仅通过赋值创建对象的新引用可能就足够了。例如，如果你正在为 AddressCard 类实现 copy 方法，该类包含 name 和 email 成员，那么 copyWithZone: 的以下实现就足够了：

单击此处查看代码图像

```
- (AddressCard *) copyWithZone: (NSZone *) zone
{
    AddressCard *newCard = [[AddressCard allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}
```

```
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
```

此处未使用 setName:andEmail: 方法来设置实例变量，因为该方法会对其参数创建新副本，这将违背本练习的整个目的。相反，你只是使用名为 assignName:andEmail: 的新方法为这两个变量赋值。

请注意，在此处直接为实例变量赋值（而非创建其完整副本）是可行的，因为复制卡片的所有者无法影响原始卡片的 name 和 email 成员。（它们包含不可变字符串对象。）由于我们的两个实例变量默认都是“强”变量，对它们进行简单赋值会创建对象的另一个引用，如第 17 章“内存管理和自动引用计数”中详细说明。

## 练习

- 1. 根据 NSCopying 协议为 AddressBook 类实现 copy 方法。同时实现 mutableCopy 方法是否有意义？为什么或为什么不？另外，考虑一下如果有人使用 AddressBook 类中 book 属性的 setter 方法会发生什么。作为 setter 方法参数传递的地址簿应该由谁拥有？如何修复这个问题。

- 2. 修改第 8 章中定义的 Rectangle 和 XYPoint 类，使其符合 <NSCopying> 协议。为这两个类都添加 copyWithZone: 方法。确保 Rectangle 使用 XYPoint 的 copy 方法复制其 XYPoint 成员 origin。为这些类同时实现可变和不可变副本是否有意义？请解释。

- 3. 创建一个 NSDictionary 对象并用一些键/对象对填充它。然后创建可变和不可变副本。创建的是深拷贝还是浅拷贝？验证你的答案。

## 19. 归档

在 Objective-C 术语中，归档是将一个或多个对象以某种格式保存，以便日后恢复的过程。这通常涉及将对象写入文件，以便随后读取。本章讨论了两种归档数据的方法：属性列表和键值编程。

### 使用 XML 属性列表进行归档

Mac OS X 应用程序使用 XML 属性列表（或 plists）来存储默认偏好设置、应用程序设置和配置信息等内容，因此了解如何创建它们并读取它们很有用。但是，它们用于归档目的的使用是有限的，因为在为数据结构创建属性列表时，不会保留特定的对象类，不会存储对同一对象的多个引用，并且不会保留对象的可变性。

> **注意**
> 
> 所谓的“旧式”属性列表存储数据的格式与 XML 属性列表不同。如果可能，请在程序中坚持使用 XML 属性列表。

如果你的对象是 NSString、NSDictionary、NSArray、NSDate、NSData 或 NSNumber 类型，可以使用这些类中实现的 writeToFile:atomically: 方法将数据写入文件。在写出字典或数组的情况下，该方法会将数据以 XML 属性列表的格式写入文件。程序 19.1 展示了如何将你在第 15 章“数字、字符串和集合”中创建的简单术语表作为属性列表写入文件。

### 程序 19.1

单击此处查看代码图像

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

        if ([glossary writeToFile: @"glossary" atomically: YES] == NO)
            NSLog (@"Save to file failed!");
    }
    return 0;
}
```

将 writeToFile:atomically: 消息发送到你的字典对象 glossary，导致字典以属性列表的形式写入名为 glossary 的文件。atomically 参数设置为 YES，意味着你希望写入操作先在临时备份文件上执行；成功后，最终数据将移动到指定的名为 glossary 的文件。这是一种保护措施，可防止文件损坏，例如，如果系统在写入操作过程中崩溃。在这种情况下，原始 glossary 文件（如果之前存在）不会受到损害。

如果你检查程序 19.1 创建的 glossary 文件的内容，它看起来如下：

单击此处查看代码图像

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>abstract class</key>
	<string>A class defined so other classes can inherit from it.</string>
	<key>adopt</key>
	<string>To implement all the methods defined in a protocol</string>
	<key>archiving</key>
	<string>Storing an object for later use. </string>
</dict>
</plist>
```

从创建的 XML 文件可以看出，字典是作为一组键（<key>...</key>）值（<string>...</string>）对写入文件的。

从字典创建属性列表时，字典中的键必须全部是 NSString 对象。数组的元素或字典中的值可以是 NSString、NSArray、NSDictionary、NSData、NSDate 或 NSNumber 对象。

要将 XML 属性列表从文件读入程序，请使用 dictionaryWithContentsOfFile: 或 arrayWithContentsOfFile: 方法。要读取数据，请使用 dataWithContentsOfFile: 方法；要读取字符串对象，请使用 stringWithContentsOfFile: 方法。程序 19.2 读取程序 19.1 中写入的 glossary，然后显示其内容。

### 程序 19.2

单击此处查看代码图像

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[]) {
	@autoreleasepool {
		NSDictionary *glossary;
		glossary = [NSDictionary dictionaryWithContentsOfFile: @"glossary"];
		for ( NSString *key in glossary )
			NSLog (@"%@: %@", key, glossary[key]);
	}
}
```


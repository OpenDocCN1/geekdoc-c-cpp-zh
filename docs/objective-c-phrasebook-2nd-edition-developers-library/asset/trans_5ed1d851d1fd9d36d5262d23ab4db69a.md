

你可以使用默认的属性列表格式，轻松地将集合的内容转储到文件中。

这些方法并非魔法。只有当集合中不包含任何无法存储在属性列表中的类型时，它们才会起作用。

如果将第二个参数传递为 **YES**，该方法将确保磁盘上的表示始终保持一致。它会将属性列表写入临时文件，并在写入完成后重命名该文件。

运行本节开头的代码将生成一个 **example.plist** 文件，该文件包含一个作为根元素的数组和其中的四个字符串。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<array>
    <string>containing</string>
    <string>string</string>
    <string>objects</string>
</array>
</plist>
```

来源：example.plist

在当前版本的 OS X 中，此方法将使用 XML 属性列表格式。如你所见，这相当冗长。较旧的 OpenStep 属性列表格式对数组使用括号，对字符串使用双引号，因此其大小会小一半多一点。将其转换为二进制格式可将文件大小从 294 字节减少到 82 字节。

对于这么小的属性列表，空间减少无关紧要。两种格式都可能适合磁盘上的单个分配单元，因此它们将占用相同的磁盘空间。两者的解析时间都可以忽略不计。

然而，对于较大的属性列表，情况并非如此。例如，Safari 将你的历史记录存储在二进制属性列表中。目前，我的文件大小为 15MB。如果将其转换为 XML 格式，则会变成 34MB。解析开销也会增加，无论是 CPU 时间还是内存使用量。

不幸的是，集合类除了默认（XML）格式外，不会以任何其他格式写出自身的属性列表版本。相反，你必须使用 `NSPropertyListSerialization` 类，我们将在接下来的几个部分中介绍它。

属性列表格式都是层次结构。它们不支持写入循环数据结构。本示例中的第二个数组包含一个指向自身的指针。将其写入属性列表时的行为是未定义的。在 OS X 中，只有递归指针之前的元素会存储在文件中。出现在它之后的任何对象都会被忽略。

## 从属性列表读取数据

```objc
NSArray *array =
[NSArray arrayWithContentsOfFile:
@"Example.plist"];
NSData *data = [NSData dataWithContentsOfFile:
@"Example.plist"];
NSMutableArray *mutable =
[NSPropertyListSerialization
propertyListFromData:data
mutabilityOption:
NSPropertyListMutableContainersAndLeaves
format:NULL
errorDescription:NULL];
NSCAssert([mutable isKindOfClass:
[NSArray class],
@"Should have read an array"]);
[mutable appendObject: @"suffix"];
```

来源：readlist.m

读取属性列表有两种方法。第一种是使用我们刚刚查看过的写入方法的逆操作。支持属性列表序列化的两个集合类都有一个 -initWithContentsOfFile: 初始化器，以及相应的构造函数。

这听起来很简单，但有一些复杂之处。最重要的是，属性列表不存储任何关于可变性的信息。例如，NSString 和 NSMutableString 的存储方式完全相同。

当你读回属性列表时，应该得到什么？如果通过向 NSArray 类发送 +arrayWithContentsOfFile: 消息来读回数组，你将得到一个不可变数组。如果向 NSMutableArray 发送相同的消息，你将得到一个可变数组。

这对于属性列表中的外部元素没问题，但数组内部的对象呢？在这两种情况下，你都会得到装满不可变对象的数组。这可能不是你想要的。

如果要读回可变对象，你需要使用 NSPropertyListSerialization。这个类处理属性列表的读取和写入，并比各种集合类提供更精细的控制。

> 注意：如果你阅读 Apple 文档的最新版本，你会发现我们在 NSPropertyListSerialization 上使用的方法被标记为未来弃用。这是因为它是在 Apple 开始使用 error: 参数但尚未引入 NSError 类的时期引入的。不幸的是，推荐用来替代它的方法尚未提供等效功能。

使用此类读取属性列表时，可以将可变性选项作为参数传递。这里有三种可能的选项。默认情况下，所有对象都是不可变的。本章开头示例中使用的选项走向另一个极端，使所有内容都可变。向数组中的一个字符串追加后缀演示了这一点。

第三种选项介于两者之间。它使容器对象可变，但其他对象（字符串、数字、日期等）不可变。当你想要修改属性列表的结构但不修改任何叶子元素时，这很有用。

以这种方式读取属性列表时，属性列表序列化类会告诉你属性列表的格式是什么。

## 转换属性列表格式

```objc
NSString *file =
    [NSString stringWithUTF8String: argv[1]];
NSData *data = [NSData dataWithContentsOfFile:
                    file];

id plist = [NSPropertyListSerialization
            propertyListWithData: data
            options: 0
            format: &fmt
            error: NULL];

if (fmt == NSPropertyListBinaryFormat_v1_0)
{
    return 0;
}
else {
    data = [NSPropertyListSerialization
            dataWithPropertyList: plist
            format: NSPropertyListBinaryFormat_v1_0
            options: 0
            error: NULL];
    [data writeToFile: file atomically: NO];
}
```

来源：makebinaryplist.m

在 OS X 中，你无法以 OpenStep 格式写入属性列表，但仍可以使用另外两种形式。通常，你应该使用二进制格式存储私有数据，使用 XML 格式存储用户可能希望使用其他工具编辑的任何内容。

这些不是铁律。属性列表格式的要点是你可以在表示之间无损转换，因此你可能到处都使用二进制格式——因为它更紧凑且解析更快——并期望用户在想要修改属性列表时将其转换。

使用 NSPropertyListSerialization 写入文件时，你可以选择使用的格式。这个类在读取属性列表时也会有帮助地告诉你当前的格式是什么。

注意：本节开头示例中使用的方法是在 OS X 10.6 中引入的。如果你使用的是较旧版本的 OS X，可以替换上一节中查看的读取方法和相应的写入方法。

出于效率考虑，想要以二进制格式存储属性列表是很常见的。你的用户随后会决定想要在文本编辑器中修改这些文件，因此他们会使用 plutil 工具将其转换为 XML 格式。然后，他们当然会忘记将其转换回来，所以你的程序下次读取时会变慢。

如果你的程序每次运行时都不会修改属性列表，那么在加载时检查其格式是否仍为二进制，如果不是，则以此格式重写它是值得的。

## 存储用户默认值

```objc
NSUserDefaults *def =
    [NSUserDefaults standardUserDefaults];
id persistentString =
    [def stringForKey: @"example"];
NSLog(@"Old value: %@", persistentString);
if (argc > 1) {
    id new = [NSString stringWithUTF8String: argv[1]];
    [def setObject: new
        forKey: @"example"];
    [def synchronize];
}
```

来源：defaults.m

用户默认系统是属性列表的最大用户之一。如果你查看 ~/Library/Preferences 目录，你会看到许多属性列表文件。这些文件存储当前用户的偏好设置。/Library/Preferences 中有一个相应的全局目录。

每个应用程序都有自己的默认域，通常是反向 DNS 表示法字符串（例如 com.apple.TextEdit）。NSUserDefaults 类可以访问此域中的数据。

用户默认系统将从各种来源读取数据。最有用的来源之一是命令行。你可以将键值对作为命令行参数指定给任何 OS X 应用程序，这在


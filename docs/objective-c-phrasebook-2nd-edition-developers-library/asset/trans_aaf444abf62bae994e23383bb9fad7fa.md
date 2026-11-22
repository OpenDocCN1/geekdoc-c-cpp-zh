
int semicolons = 0;

NSUInteger length = [str length];
NSRange range = { 0, 10 };

while (range.location < length)
{
    unichar buffer[10];
    if (range.location + range.length > length)
        range.length = length - range.location;

    [str getCharacters: buffer range: range];
    range.location += range.length;
    for (unsigned i = 0; i < range.length; i++)
    {
        unichar c = buffer[i];
        if (c == ';')
            semicolons++;

    }
}

printf("Source file contained %d semicolons\n",
       semicolons);

来自 StringTokenizer.m

小心确保正确设置范围。否则，您可能会向应用程序中引入一些安全漏洞。

请记住，字符串对象会隐藏其编码。无论字符串在内部如何存储，这段代码都能正常工作。如果是 7 位 ASCII 或 UTF-8，将大多数字符转换为 UTF-16 非常快。如果是类似 Mac Roman 的编码，可能会稍慢一点，但仍然很快。

## 转换字符串编码

```
NSString *str =
[NSString stringWithUTF8String:
"some text in a C string"];
const char *utf8 =
[str cStringUsingEncoding:
NSUTF8StringEncoding];
const char *utf32 =
[str cStringUsingEncoding:
NSUTF32StringEncoding];
const char *macRoman =
[str cStringUsingEncoding:
NSMacOSRomanStringEncoding];
```

来自：encodings.m

在 OpenStep 中，NSString 上最常用的两个方法是 `-string` 和 `+stringWithCString:`。这些方法用于在 C 字符串和 Objective-C 字符串之间进行转换。这些方法的问题在于 C 字符串不具备编码感知能力。

C 字符串是一个字节数组。你可以在其中存储任何喜欢的字符数据。对它们的所有操作都在外部定义，因此字符编码的知识是字符串之外的。这与 Objective-C 字符串的工作方式相反。

当在 C 字符串和 Objective-C 字符串之间转换时，必须知道 C 字符串的编码是什么。C 标准库函数会检查环境变量来确定这一点。不幸的是，这会引发各种问题。如果你从套接字或文件读取一些数据，然后使用这些函数从中构建 Objective-C 字符串，你得到的将是用户选择的文本编码，而不是创建文件的人所选择的编码。

这些方法现已全部弃用，取而代之的是接受显式编码参数的方法。需要记住的一件事是，任何多字节编码的默认值都是大端序，这在 Motorola 68000 系列和 Objective-C 流行的 RISC 工作站上是合理的，但在小端序 x86 处理器上则不太合理。

在使用拉丁字母变体的国家/地区中，最常见的文本编码是 UTF-8。它可以让你用一个字节表示任何 ASCII 字符，并用两个字节表示大多数其他常见字符。¹ NSString 提供了获取和设置 UTF-8 编码数据的便捷方法：`-UTF8String` 和 `+stringWithUTF8String:`。在大多数代码中，在与 C 字符串进行转换时，你都可以使用这些方法。

要从其他编码的 C 字符串创建字符串对象，请使用 `+stringWithCString:encoding:` 方法。

¹ 如果你使用表意字符，UTF-8 相当低效。

该方法的第一个参数是 C 字符串，第二个参数是表示编码的枚举类型成员。如果数据来自较旧的 Mac，你可能需要使用 `NSMacOSRomanStringEncoding`，这是 Mac OS 获得 Unicode 支持之前的默认编码。如果需要与其他 Windows 系统互操作，`NSWindowsCP1252StringEncoding` 是世界大部分地区所需的编码。较新的 Windows 系统将使用 UTF-16，但它们更偏好小端序版本，即 `NSUTF16LittleEndianStringEncoding`。

如果你在特定编码中存储字符串数据，通常会使用 `NSData` 实例，而不是指针。这是一个非常简单的类，它封装了一块内存区域：一个指针和一个大小。由于它是一个对象，你可以对其进行内省，使用引用计数来处理销毁，并将其存储在集合中。在许多情况下，这比直接使用指针更方便。

## 修剪字符串

```
6    NSString *str =
7        @"   a String with leading spaces   ";
8    str = [str stringByTrimmingCharactersInSet:
9        [NSCharacterSet whitespaceCharacterSet]];
10   str = [str substringFromIndex:2];
11   NSLog(@"%@", str);
12   NSLog(@"String with leading spaces");
13   NSLog(@"Trimming failed");
14   }
```

来自：trim.m

通常，当你拥有一个字符串时，你会想要修剪两端，要么删除固定数量的字符，要么删除特定字符集中的字符。第二种情况的常见示例是从字符串中删除前导和尾随空格。

Objective-C 字符串对象支持多种方法来执行此操作。如果你只想从字符串中删除尾部或前导字符，NSString 上的 `-substringWithRange:` 方法是最有用的。这将创建一个新字符串对象，包含另一个字符串中的一系列字符。在不可变字符串上，这是一个非常廉价的操作；它只是返回一个引用原始字符串中数据的字符串对象，而不会复制字符串。但是，在可变字符串上调用它时，必须复制字符。

要从特定字符集中删除字符，你需要了解 NSStringCharacterSet 对象。正如其名称所暗示的那样，这个类封装了一组字符。你可以从字符串创建这些对象，但也有许多预定义的对象，表示一组特定的、定义明确的字符。

这个类的使用方式与 C 中的 ctype.h 函数类似。你可以向它发送 `-characterIsMember:` 消息来测试单个字符是否是集合的成员。例如，调用 ispunct() C 库函数，相当于向 NSCharacterSet 发送 `+punctuationCharacterSet` 消息所得到的对象发送 `-characterIsMember:` 消息。

Objective-C 版本更冗长，但更通用。字符集对象可以在代码中轻松传递。NSString 类在多个地方使用它们。例如，你可以查询字符串中给定字符集的字符范围，或使用字符集定义分隔符来拆分字符串。

## 分割字符串

```
6  NSString *str =
7      @"A String with/words and spaces";
8  NSArray *wordsWithTab = [str
9      componentsSeparatedByString: @" "];
10 NSArray *words = [str
11     componentsSeparatedByCharactersInSet:
12     [NSCharacterSet whitespaceCharacterSet]];
```

来自：split.m

在 Objective-C 中，有三种拆分字符串的方法。第一种显而易见：只需遍历字符，直到找到一个方便的拆分位置，然后使用 `-substringWithRange:` 来创建新标记。这在一般情况下可行，但对于本应是简单的事情来说，需要付出相当大的努力。

在 C 中，你可以使用 strsep() 函数，或已弃用的 strtok() 函数，在找到特定字符集中的字符的任何位置拆分字符串。NSString 上的 `-componentsSeparatedByCharactersInSet:` 方法的工作方式几乎完全相同，尽管它接受 NSString 作为参数，而不是字符串。

你可以通过使用 `+characterSetWithCharactersInString:` 构建字符集，使此方法的行为类似于 strtok_r()。NSString 方法返回一个包含子字符串的 NSArray。这与 C 函数的工作方式完全相同；每当有两个相邻的分隔符字符时，你就会得到空字符串。

或者，你可以根据特定子字符串的出现来拆分字符串。当分隔符由多个字符组成时，这非常有用。

## 复制字符串

```
5   NSString *staticString = @"a string";
6   NSString *constString =
7       [staticString copy];
8
9   NSString *stringAlias =
10      [constantString retain];
11
12  NSMutableString *mutableString =
13      [NSMutableString stringWithString:
14      [mutableString retain]];
15  [mutableString release];
```

来自：stringcopy.m

C++ 倾向于比应有速度慢得多的地方之一是字符串处理。在任何采用纯手动内存管理的环境中，都有防御性地复制对象以维护清晰所有权规则的倾向。

在 Objective-C 中，这种情况较少见，更多代码遭受的则是相反的问题：在应该创建副本时，却保留了对可变对象的引用。当你向 NSString 发送 `-copy` 消息时，其效果与发送 `-retain` 消息相同。

你可能会问，为什么会有两个功能相同的方法？答案很简单：NSMutableString 是 NSString 的子类。如果你向 NSMutableString 发送 `-retain` 消息，则会增加引用计数。如果你发送 `-copy` 消息，则会得到一个新对象。情况可能比这更复杂，因为某些 NSMutableString 具体

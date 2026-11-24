

```
subRange = [str1 rangeOfString: @"string A"];
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);

subRange = [str1 rangeOfString: @"string B"];
if (subRange.location == NSNotFound)
NSLog (@"String not found");
else
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);
[pool drain];
return 0;
}
```

## 程序 15.4 输出

```
First 3 chars of str1: Thi
Chars from index 5 of str1: is string A
Char from index 8 through 13: string
String is at index 8, length is 8
String not found
```

`substringToIndex:` 方法从字符串的开头字符创建一个子字符串，直到但不包括指定的索引号。因为索引从 0 开始，参数 3 从字符串中提取字符 0、1 和 2，并返回生成的字符串对象。对于任何将索引号作为参数之一的字符串方法，如果在字符串中提供无效的索引号，您会收到“范围或索引超出边界”错误消息。

`substringFromIndex:` 方法返回一个子字符串，从接收者中指定索引处的字符开始，一直到字符串末尾。

下面的表达式

```
res = [[str1 substringFromIndex: 8] substringToIndex: 6];
```

展示了如何将这两个方法组合起来，从字符串内部提取子字符串。首先使用 `substringFromIndex:` 方法从索引号 8 提取字符到字符串末尾；然后将 `substringToIndex:` 应用于结果以获取前六个字符。最终结果是一个表示原始字符串中字符范围 (8, 6) 的子字符串。

`substringWithRange:` 方法用一步完成了我们刚才用两步做的事：它接受一个范围，并返回指定范围内的字符。特殊函数

```
NSMakeRange (8, 6)
```

从其参数创建一个范围并返回结果。这作为参数传递给 `substringWithRange:` 方法。

要在一个字符串中定位另一个字符串，可以使用 `rangeOfString:` 方法。如果在接收者中找到指定字符串，返回的范围将精确指定它在字符串中的位置。但是，如果未找到字符串，返回的范围的 location 成员将被设置为 NSNotFound。

```
subRange = [str1 rangeOfString: @"string A"];
```

将方法返回的 NSRange 结构体赋值给 NSRange 变量 subRange。请务必记住，subRange 不是对象变量，而是结构体变量（程序中 subRange 的声明也不包含星号——这通常是一个很好的线索，表明你正在处理的不是对象——一个显著的例外是 id 类型）。可以使用结构体成员运算符点号 (.) 来检索其成员。因此，表达式 subRange.location 给出结构体 location 成员的值，subRange.length 给出 length 成员的值。这些值被传递给 NSLog 函数以显示。

## 可变字符串

NSMutableString 类可用于创建其字符可以更改的字符串对象。由于该类是 NSString 的子类，所有 NSString 的方法也可以使用。

当我们谈论可变与不可变字符串对象时，指的是更改字符串中实际的字符。无论是可变还是不可变字符串对象，在程序执行期间始终可以设置为完全不同的字符串对象。这一点在程序 15.3 的讨论中已强调。例如，请考虑以下情况：

```
str1 = @"This is a string";
...
str1 = [str1 substringFromIndex: 5];
```

在这种情况下，str1 首先被设置为常量字符串对象。稍后在程序中，它被设置为一个子字符串。在这种情况下，str1 可以声明为可变或不可变字符串对象。请务必理解这一点。

程序 15.5 展示了在程序中使用可变字符串的一些方法。

## 程序 15.5

```
// Basic String Operations - Mutable Strings
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *str1 = @"This is string A";
    NSMutableString *str2, *replace;
    NSMutableString *mstr;
    NSRange subrange;
    // Create mutable string from nonmutable
```

```
mstr = [NSMutableString stringWithString: str1];
NSLog (@"%@", mstr);
```

// Insert characters
[mstr insertString: @" mutable" atIndex: 7];
NSLog (@"%@", mstr);

// Effective concatenation if insert at end
[mstr insertString: @" and string B" atIndex: [mstr length]];
NSLog (@"%@", mstr);

// Or can use appendString directly
[mstr appendString: @" and string C"];
NSLog (@"%@", mstr);

// Delete substring based on range
[mstr deleteCharactersInRange: NSMakeRange (16, 13)];
NSLog (@"%@", mstr);

// Find range first and then use it for deletion
substr = [mstr rangeOfString: @"string B and "];
if (substr.location != NSNotFound) {
    [mstr deleteCharactersInRange: substr];
    NSLog (@"%@", mstr);
}

// Set the mutable string directly
[mstr setString: @"This is string A"];
NSLog (@"%@", mstr);

// Now let's replace a range of chars with another
[mstr replaceCharactersInRange: NSMakeRange(8, 8)
withString: @"a mutable string"];
NSLog (@"%@", mstr);

// Search and replace
search = @"This is";
replace = @"An example of";
substr = [mstr rangeOfString: search];
if (substr.location != NSNotFound) {
    [mstr replaceCharactersInRange: substr
    withString: replace];
    NSLog (@"%@", mstr);
}

// Search and replace all occurrences

search = @"a";
replace = @"X";

substr = [mstr rangeOfString: search];

while (substr.location != NSNotFound) {
    [mstr replaceCharactersInRange: substr
        withString: replace];
    substr = [mstr rangeOfString: search];
}

NSLog (@"%@", mstr);

[pool drain];
return 0;
}
```

## 程序 15.5 输出

这是字符串 A
这是可变字符串 A
这是可变字符串 A 和字符串 B
这是可变字符串 A 和字符串 B 和字符串 C
这是可变字符串 B 和字符串 C
这是可变字符串 C
这是字符串 A
这是一个可变字符串
可变字符串的一个示例
X 可变字符串的一个示例

### 声明

```
NSMutableString *mstr;
```

声明 mstr 为程序中的一个变量。下面的行

```
mstr = [NSMutableString stringWithString: str1];
```

将 mstr 设置为字符串对象，其内容是 str1 中字符的副本，即 "This is string A"。当将 stringWithString: 方法发送到 NSMutableString 类时，会返回一个可变字符串对象。当将其发送到 NSString 类时，如在程序 15.5 中，您会得到一个不可变字符串对象。
insertString:atIndex: 方法将指定的字符串插入到接收者中，从指定的索引号开始。在此示例中，您将字符串 " mutable" 插入到字符串中，从索引号 7 开始，即在第八个字符之前。与不可变字符串对象的方法不同，这里不返回任何值，因为接收者被修改了——您可以这样做，因为它是一个可变字符串对象。

第二次 insertString:atIndex: 调用使用 length 方法将一个字符串插入到另一个字符串的末尾。appendString: 方法使这项任务稍微简单一些。

通过使用 deleteCharactersInRange: 方法，您可以从字符串中删除指定数量的字符。范围 (16, 13) 应用于字符串

```
This is mutable string A and string B and string C
```

时，将从索引号 16（即字符串中的第 17 个字符）开始删除 13 个字符 "string A and"。这在图 15.4 中有所描绘。

![](img/5fde706c2403471710635b881cbb8ab4_343_0.png)

图 15.4 索引字符串

```
This is mutable string A and string B and string C
```

在程序 15.5 的后续行中，使用了 rangeOfString: 方法来演示如何先定位字符串然后再删除它。在首先验证字符串 @"string B and " 确实存在于 mstr 中之后，使用 deleteCharactersInRange: 方法删除字符，使用 rangeOfString: 方法返回的范围作为其参数。

您可以使用 setString: 方法直接设置可变字符串对象的内容。使用此方法将 mstr 设置为字符串 @"This is string A." 后，replaceCharactersInRange:withString: 方法将字符串中的一些字符替换为另一个字符串。字符串的大小不必相同；您可以用大小相等或不相等的另一个字符串替换一个字符串。因此，在语句

```
[mstr replaceCharactersInRange: NSMakeRange(8, 8) withString: @"a mutable string"];
```

中，8 个字符 "string A" 被 16 个字符 "a mutable string" 替换。

程序示例中的其余行展示了如何执行查找和替换操作。在第一种情况下，您在字符串 mstr 中定位字符串 @"This is"，该字符串已被设置为 @"This is a mutable string."。这个字符串在搜索字符串中被找到，并被字符串 @"An example of" 替换。最终结果是 mstr 被更改为字符串 @"An example of a mutable string"。

接下来，程序设置一个循环来说明如何实现查找并替换所有操作。搜索字符串设置为 @"a"，替换字符串设置为 @"x"。

请注意，如果替换字符串也包含搜索字符串（例如，考虑将字符串 @"a" 替换为字符串 @"ax"），您将陷入无限循环。

其次，如果替换字符串为空（即不包含任何字符），则实际上会删除搜索字符串的所有出现。空常量字符串对象由一对相邻的引号指定，中间没有空格：

```
replace = @"";
```


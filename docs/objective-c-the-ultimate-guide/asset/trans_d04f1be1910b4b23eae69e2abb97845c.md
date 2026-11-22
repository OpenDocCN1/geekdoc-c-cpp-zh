

```
// Check if it is worked.
if (content == nil) {
    // Some kind of the error occurred.
    NSLog(@"The Error loading file %@!",
    path);
    NSLog(@"Description: %@", [error localizedDescription]);
    NSLog(@"Reason: %@", [error localizedFailureReason]);
} else {
    // Content loaded successfully.
    NSLog(@"Content-loaded!");
    NSLog(@"%@", content);
}
return 0;
}
```

这段代码很可能会导致错误，因为 ~/Desktop/SomeContent.txt 文件在我们的计算机上不存在。请在桌面上创建一个 SomeContent.txt 文件，以便加载成功。

## 自定义错误

我们可以通过获取 NSError 对象的双重引用并用您的数据填充它来设置自定义错误。请记住，您的函数或方法应根据其成功与否返回对象或 nil（不要返回 NSError 引用）。

以下示例使用错误而非异常来处理传递给 generateRandomInteger() 方法的错误参数。请注意，**错误** 是双指针，允许我们在方法内部初始化基础值。使用 if (error!= NULL) 验证用户是否提供了真实的 **错误** 参数至关重要。这是在生成错误的函数中执行的操作。由于 **错误** 参数是双指针，**错误** 参数可以为基础变量赋值。同样，我们使用返回值（if (result == nil)）而不是错误变量来检查错误。

```
#import <Foundation/Foundation.h>
NSNumber *generateRandomInteger(int minimum, int maximum, NSError **error) {
    if (minimum >= maximum) {
        if (error != NULL) {
            // Create error.
            NSString *domain = @"com.MyCompany.RandomProject.ErrorDomain";
            int errorCode = 4;
            NSMutableDictionary *userInfo =
            [NSMutableDictionary dictionary];
            [userInfo setObject:@"The Maximum parameter is not greater than minimum parameter"
            forKey:NSLocalizedDescriptionKey];
        }
        // Populate the error reference.
        *error = [[NSError alloc] initWithDomain:domain
        code:errorCode
        userInfo:userInfo];
        return nil;
    }
    // Return random integer.
    return [NSNumber numberWithInt:arc4random_uniform((maximum - minimum) + 1) + minimum];
}
```

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSError *error;
        NSNumber *result = generateRandomInteger
        (0, -10, &error);
        if (result == nil) {
            // Check to see what went wrong.
            NSLog(@"An error occurred!");
            NSLog(@"Domain: %@ Code: %li", [error domain], [error code]);
            NSLog(@"Description: %@", [error localizedDescription]);
        } else {
            // Safe to use returned value.
            NSLog(@"The Random Number: %i", [result intValue]);
        }
    }
    return 0;
}
```

NSError 的 localizedDescription、localizedFailureReason 和相关属性存储在其 userInfo 字典中，使用 NSLocalizedDescriptionKey、NSLocalizedFailureReasonErrorKey 等特殊键。因此，要描述问题，我们只需将一些字符串添加到相应的键中，如前示例所示。

通常，我们应为特定的错误域和代码提供常量，以确保类之间的一致性。

## Objective-C 语言的特性

以下是我认为使 Objective-C 成为一种强大且令人愉快的编程语言的因素简要列表。

### 类即对象

Objective-C 中的每个类都是由运行时自动生成和处理的元类的实例。可以创建类方法、将类作为参数传递、将其存储在集合中等。我们只需向要实例化的 Objective-C 类发送消息即可生成实例。无需重新设计“工厂”系统。语言级别不需要特定的构造函数机制。这有助于保持语言的简单和高效。

此外，元类也是对象！

### 动态类型

类似于 Ruby、Python、Smalltalk 和 Groovy……这非常有益，因为我们并不总是事先知道运行时对象会是什么。在 Objective-C 中使用动态类型非常简单。例如，这定义了一个可以存储对象引用的变量：

```
id myObject ;
```

### 可选静态类型

尽管如此，Objective-C 也支持静态类型。两全其美。

这定义了一个可以存储 NSView 类型或其子类对象引用的变量：

```
NSView *myObject;
```

### 分类

分类允许我们设计新方法并将其添加到我们不知道源代码的类中（例如 Apple 提供的标准 Cocoa 类）。这有助于在无需子类化的情况下扩展类。对于将现有类调整为我们想要使用或构建的框架的规范，这非常有帮助。

### 消息发送

我们通过消息与对象进行通信。通常，消息的接收者有一个与消息直接对应的方法（即，具有相同的名称，或在 Objective-C 术语中，相同的选择器）。在这种情况下，将调用该方法。不过，这不是唯一可能的结果。对象还可以通过将消息转发给另一个对象、广播到多个对象、对其进行内省、应用自定义逻辑等方式来处理消息。

### 表达消息的语法

Objective-C 的消息模式类似于带有空格（冒号前缀）的自然语言短语。当我们创建代码向对象传达消息时，我们用实际数据填空以形成连贯的语句。这种表达消息源自 Smalltalk，使代码极具表现力。

例如，向有序集合发送消息，请求它在索引 10 处插入指定项目：

```
[myCollection insert:myObject atIndex:10]
```

消息发送表达式可以被解释为一个句子，主语是接收者，消息是句子的其余部分（例如，我们希望接收者执行的操作）：“myCollection insert myObject at index 10。”

### 内省

对象内省很简单。例如，我们可以使用以下语法询问对象的类：

```
[myObject class]
```

确定对象是否包含方法“foo”：

```
[myObject respondsToSelector:@selector(foo)]
```

请求对象方法“foo”的签名。

```
[myObject methodSignatureForSelector:@selector(foo)]
```

询问一个类是否是另一个类的子类：

```
[class1 isSubclassOfClass:class2]
```

### 动态运行时

Objective-C 具有动态运行时。它允许在运行时创建消息、动态创建类、动态向现有类添加方法、修改方法实现等。

### 自动垃圾回收

自动垃圾回收器在其线程上与应用程序代码同时工作。它采用分代方法，通过专注于更可能包含垃圾的内存区域来提高效率。它适用于对象和使用 NSAllocateCollectable() 方法及等效技术分配的原始 C 内存块。malloc() 按预期工作，使我们能够访问回收器不维护的内存。

垃圾回收器是一项可选服务；如果我们不希望使用它，应用程序可以改为依赖引用计数机制。该系统有一种用于延迟释放的创新方法，可显著减少手动引用计数的工作量。

请注意，撰写本文时，iPhone 不支持自动垃圾回收器。

### 内部 C

Objective-C 编程语言是 C 编程语言的面向对象扩展，也是 C 的超集。这意味着 C 的原始功能可访问，并且可以直接使用 C 库（有很多！）。此外，这在语言和操作系统之间提供了共生链接，因为 Mac OS X 是一种 UNIX 系统，主要用 C 编写，高级部分则用 Objective-C 编写。

### C++ 通用

Objective-C 不仅仅是 C 的超集，还可以解释和执行 C++ 代码。在此设置中，该语言称为 Objective-C++，允许混合 Objective-C 和 C++ 代码语句。它还允许直接使用 C++ 库。

### 简单性

Objective-C 受 Smalltalk 启发的对象系统倾向于简单性。许多倾向于使语言变得困难的特性（模板、重载、多重继承等）在 Objective-C 中缺失，它通过利用其动态特性提供了更简单的编程范式。

### 访问 Apple 的产品

通过 Objective-C，Mac OS X 的每个新版本，现在还有 iPhone OS，都加载了可直接从 Objective-C 访问的激动人心的新功能。这使得使用 Objective-C 更加愉快。

### 使用 Objective-C 文件

在 Objective-C 中，我们在《使用 Objective-C 处理目录》中查看了 NSFileHandle、NSFileManager 和 NSData Foundation Framework 类。我们特别考察了 NSFileManager 类如何允许我们在 Objective-C 中与目录交互。本章从处理目录进展到利用这三个类处理文件的具体细节。

### 获取 NSFileManager 引用

首先，我们必须回顾获取引用以创建 NSFileManager 类实例所需的流程。


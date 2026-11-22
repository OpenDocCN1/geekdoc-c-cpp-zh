
向现有类添加方法的最简单方式，也许是为了添加功能使你的应用程序中某些事情更容易完成，就是使用分类。

Objective-C 中的 @interface 关键字用于声明分类，就像在标准 Objective-C 类描述中一样，但它不表示任何来自子类的继承。相反，它使用括号来指定分类名称，例如：

```
@interface Class_Name (Category_Name)

@end
```

## 分类特征

即使我们没有原始实现源代码，也可以为 Objective-C 中的任何类建立分类。

在 Objective-C 分类中声明的任何方法都可用于原始类的所有实例及其任何子类。

在运行时，分类添加的方法与由原始类实现的方法没有区别。

让我们看一个分类实现的示例。让我们为 Cocoa 类 NSString 添加一个分类。这个分类将允许我们添加一个名为 getCopyRightString 的新方法来返回版权字符串。如下所示。

```
#import <Foundation/Foundation.h>

@interface NSString (MyAdditions)
+ (NSString *)getCopyRightString;
@end

@implementation NSString (MyAdditions)

+ (NSString *)getCopyRightString {
    return @"Copyright Point.com 2022";
}

@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    NSString *copyrightString = [NSString
    getCopyRightString];
    NSLog(@"Accessing Category: %@", copyrightString);

    [pool drain];
    return 0;
}
```

尽管分类引入的任何方法都可用于所有类实例和子类，但我们必须在任何想要使用新方法的源代码文件中导入分类头文件。否则，您可能会遇到编译器警告和失败。

因为我们的示例中只有一个类，所以没有包含任何头文件；在这种情况下，我们需要包含上述提到的头文件。

## Objective-C 中的假冒

在讨论 Objective-C 中的假冒之前，需要注意的是，假冒在 Mac OS X 10.5 中已被声明为弃用，不再可用。因此，那些不关心弃用方法的人可以跳过本章。

Objective-C 中的一个类可以完全替换程序中的另一个类。据说替换类“伪装为”目标类。相反，在允许假冒的版本中，假冒类会接收发送到目标类的所有消息。

如上所示，NSObject 中的 poseAsClass 方法允许我们替换现有类。

## 假冒限制

- 只使用一个类的直接或间接超类。
- 假冒类中未定义目标类中不存在的新实例变量（尽管它可以定义或重写方法）。
- 在假冒之前，目标类可能未接收过任何消息。
- 假冒类可以使用 super 调用重写的方法，集成目标类的实现。
- Objective-C 中的假冒类可以重写在分类中定义的方法。

```
#import <Foundation/Foundation.h>

@interface MyString : NSString

@end

@implementation MyString

- (NSString *)stringByReplacingOccurrencesOfString:(NSString *)target
                      withString:(NSString *)replacement {
    NSLog(@"Target string: %@",target);
    NSLog(@"Replacement string: %@",replacement);
}

@end

int main() {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
                                 alloc] init];
    [MyString poseAsClass:[NSString class]];
    NSString *string = @"Test";
    [string stringByReplacingOccurrencesOfString:@"a"
                                 withString:@"c"];

    [pool drain];
    return 0;
}
```

## Objective-C 中的扩展

Objective-C 中的类扩展类似于分类，但只能应用于编译时可用源代码的类（该类同时编译）。

我们不能在框架类（例如 Cocoa 或 Cocoa Touch 类如 NSString）上声明类扩展，因为类扩展声明的方法是在原始类的实现块中实现的。

扩展只是没有名称的分类。它也被称为“匿名分类”。

@interface 关键字用于声明扩展，与常规 Objective-C 类描述中的用法完全相同，但它不显示任何来自子类的继承。相反，如下所示，它只是添加括号。

```
@interface ClassName ()

@end
```

## 扩展特征

- 扩展仅为我们知道原始源代码实现的类声明。
- 类扩展仅添加该类可用的私有方法和变量。
- 即使是继承类也无法访问扩展内部声明的任何方法或变量。

## 扩展示例

让我们创建一个名为 Sample_Class 的带扩展的类。让我们在扩展中有一个名为 internalID 的私有变量。

然后，处理 internalID 之后，创建一个名为 getExternalID 的方法来返回 externalID。

以下示例无法在在线编译器中工作。

```
#import <Foundation/Foundation.h>
@interface Sample_Class : NSObject {
    NSString *name;
}
- (void)setInternalID;
- (NSString *)getExternalID;
@end
@interface Sample_Class() {
    NSString *internalID;
}
@end
```

```
@implementation Sample_Class

- (void)setInternalID {
    internalID = [NSString stringWithFormat:
    @"UNIQUEINTERNALKEY%@UNIQUEINTERNALKEY",arc4random()%100];
}

- (NSString *)getExternalID {
    return [internalID
    stringByReplacingOccurrencesOfString:
    @"UNIQUEINTERNALKEY" withString:@""] ;
}

@end

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    Sample_Class *sample_Class = [[Sample_Class alloc]
    init];
    [sample_Class setInternalID];
    NSLog(@"ExternalID: %@",[sample_Class
    getExternalID]);
    [pool drain];
    return 0;
}
```

在前面的情况中，internalID 未被显式返回。我们删除 UNIQUEINTERNALKEY，并简单地将剩余值提供给 getExternalID 函数。

上面的示例仅使用字符串操作，但可能包括许多功能，例如加密和解密。

## Objective-C 中的协议

Objective-C 允许我们设计协议，以指定特定上下文中使用的技术。协议在符合协议的类中实现。

例如，一个网络 URL 处理类将有一个协议，包含诸如 processCompleted 委托方法等方法，该方法在网络 URL 获取操作完成后通知调用者类。

协议语法如下所示。

```
@protocol ProtocolName
@required
// list of the required methods
@optional
// list of the optional methods
@end
```

带有 @required 关键字的方法在遵循协议的类中实现，而带有 @optional 关键字的方法是可选的。

语法如下：

```
@interface MyClass : NSObject <MyProtocol>
....
@end
```

这意味着 MyClass 的任何实例不仅会响应接口中直接声明的方法，还会响应 MyProtocol 中所需的方法。无需在类接口中重新声明协议方法；只需实现协议即可。

如果要让类使用多个协议，请将它们描述为逗号分隔的列表。我们有一个委托对象，保留对实现协议的调用对象的引用。

示例如下所示。

```
#import <Foundation/Foundation.h>

@protocol PrintProtocolDelegate
- (void)processCompleted;

@end

@interface PrintClass :NSObject {
    id delegate;
}

- (void) printDetails;
- (void) setDelegate:(id)newDelegate;
@end
```

```
@implementation PrintClass
- (void)printDetails {
    NSLog(@"Printing Details");
    [delegate processCompleted];
}

- (void) setDelegate:(id)newDelegate {
    delegate = newDelegate;
}

@end
```

```
@interface Sample_Class:NSObject<PrintProtocolDelegate>
- (void)startAction;
@end
```

```
@implementation Sample_Class
- (void)startAction {
    PrintClass *printClass = [[PrintClass alloc]init];
    [printClass setDelegate:self];
    [printClass printDetails];
}

- (void)processCompleted {
    NSLog(@"The Printing Process Completed");
}

@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Sample_Class *sampleClass = [[Sample_Class alloc] init];
    [sampleClass startAction];
    [pool drain];
    return 0;
}
```

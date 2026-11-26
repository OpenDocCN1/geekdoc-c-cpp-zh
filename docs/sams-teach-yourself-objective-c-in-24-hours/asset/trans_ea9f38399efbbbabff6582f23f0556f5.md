

对于字典，这三种方法略有不同，因为字典由键值对组成。此外，第二种和第三种方法使用对象的 NSArray，而不是逗号分隔列表或 C 风格列表。另外，请注意，虽然字典通常使用字符串作为键，但这些方法中的键参数类型为 id：

```
+ (instancetype)dictionaryWithObject:(id)anObject forKey:(id<NSCopying>)aKey
+ (instancetype)dictionaryWithObjects:(NSArray *)objects forKeys:(NSArray *)keys
+ (instancetype)dictionaryWithObjects:(const id [])objects forKeys:(const id<NSCopying> [])keys count:(NSUInteger)count
```

## 注意

## 以 nil 结尾的 init 列表

像 initWithObjects 这样接受列表的方法通常接受逗号分隔的列表，并且必须以 nil 作为最终值结尾。有关以更简单、更现代的方式指定列表，请参见下一节关于 Objective-C 字面量语法的内容。

除了这些通用方法外，还有针对特定集合类型的特定创建方法。它们将在以下各节中介绍。

## 使用 Objective-C 字面量语法

在 Xcode 的最近版本中，您可以使用字面量而不是上一节所示的方法来创建集合。

例如，您可以使用以下代码，而不是使用 arrayWithObjects:：

```
myArray = @[ a, b, c ];
```

假设 a、b 和 c 是 NSObject 实例（或其子类的实例）。

此外，您可以使用类似以下的语法构建带有键值对的字典：

```
myDictionary = @{key1: value1, key2: value2};
```

您也可以对数组和字典使用字面量下标。这些下标替换了 objectAtIndex: 和 objectForKey:。

```
anArrayElement = myArray[counter];
aValue = myDictionary[@"key"];
```

## 读取和写入数组

Foundation 经常允许您同时使用 NSString 中的文件路径和 NSURL 实例中的 URL 来引用文件。方法允许您使用这两种引用来读取和写入数组。在这两种情况下，您都有一对方法。按时间顺序，它们是写出数组的方法，然后是读取数组的方法。

## 注意

Apple 的最近代码示例倾向于使用 NSURL 风格。

## 使用文件路径

给定内存中的 NSArray 实例，以下是将其写入文件的方法：

```
- (BOOL)writeToFile:(NSString *)path atomically:(BOOL)flag
```

atomically 参数在发生故障时提供一定程度的保护。如果为 YES，则会写出并保存文件的副本。然后更改名称。如果为 NO，则直接写出文件，如果在过程中发生硬件或其他故障，您可能会丢失数据。

配套方法是一个类方法；它读取由实例写入的文件：

```
+ (id)arrayWithContentsOfFile:(NSString *)aPath
```

## 使用 URL

如果您使用 URL，以下是写出 NSArray 的实例方法：

```
- (BOOL)writeToURL:(NSURL *)aURL atomically:(BOOL)flag
```

配套方法如下：

```
+ (id)arrayWithContentsOfURL:(NSURL *)aURL
```

## 读取和写入字典

字典的读取和写入方式与数组类似，因为您可以使用文件路径或 URL。主要区别在于使用的格式：读取和写入方法使用属性列表作为其格式，这意味着字典的内容必须符合属性列表的数据类型（NSData、NSDate、NSNumber、NSString、NSArray 或 NSDictionary）。

## 使用文件路径

以下是将字典作为属性列表写出的实例方法：

```
- (BOOL)writeToFile:(NSString *)path atomically:(BOOL)flag
```

要从文件路径创建新字典，请使用以下方法。请注意，这是一个类方法，而不是实例方法。

```
+ (id)dictionaryWithContentsOfFile:(NSString *)path
```

## 使用 URL

以下是写出字典的实例方法：

```
- (BOOL)writeToURL:(NSURL *)aURL atomically:(BOOL)flag
```

这是从 URL 创建字典的配套类方法：

```
+ (id)dictionaryWithContentsOfURL:(NSURL *)aURL
```

## 创建集合

有一些额外的方法可以创建集合。例如，您可以从数组创建集合。集合是无序的，因此数组的顺序会丢失，但有时这并不重要。

```
+ (instancetype)setWithArray:(NSArray *)array
```

您还可以通过向现有集合添加单个对象、数组或集合，从现有集合创建新集合。结果是一个新集合。以下是三个相关方法：

```
- (NSSet *)setByAddingObject:(id)anObject
- (NSSet *)setByAddingObjectsFromArray:(NSArray *)other
- (NSSet *)setByAddingObjectsFromSet:(NSSet *)other
```

## 枚举集合

枚举器（类 NSEnumerator）使您能够遍历集合。集合实例可以返回为该实例正确配置的 NSEnumerator。枚举器只有两个方法：nextObject 和 allObjects。

## 检查 NSEnumerator 方法

此枚举器方法将带您进入集合中的下一个对象。如果您刚刚创建了枚举器，则下一个对象是第一个对象。

```
- (id)nextObject
```

## 注意

## 获取特定对象

有序集合允许您获取特定对象，例如第一个和最后一个对象，如本节稍后“在集合中访问对象”部分所示。

此枚举器方法返回所有尚未枚举对象的数组：

```
- (NSArray *)allObjects
```

## 为集合创建 NSEnumerator 实例

对于所有三种类型的集合，您可以使用 objectEnumerator 方法创建 NSEnumerator：

```
- (NSEnumerator *)objectEnumerator
```

对于 NSArray 实例，您还可以创建反向枚举器：

```
- (NSEnumerator *)reverseObjectEnumerator
```

对于 NSDictionary，您可以枚举键以及对象（值）：

```
- (NSEnumerator *)keyEnumerator
```

请记住，集合是无序的，因此 nextObject 暗示序列的建议不适用于 NSSet 实例。

有关枚举的更多信息，请转到第 19 章“使用关联引用和快速枚举”，第 249 页。

## 亲自试一试

## 创建 NSArray 并遍历它

您可以将“创建集合”和本节中关于枚举器的一些代码组合在一起作为示例。按照以下步骤创建带有多个对象的 NSArray，然后使用 NSEnumerator：

1. 使用测试项目。要创建新项目，请参阅第 6 章“探索消息传递和测试应用”中的说明，或修改现有项目。如果您使用 Git，也可以在现有项目中创建分支。

2. 找到 applicationDidFinishLaunchingWithOptions:。如果需要，删除现有代码以回到基本方法。

```
- (BOOL)application:(UIApplication *)application didFinishLaunching:
(NSNotification *)aNotification
{
 // Insert code here to initialize your application
}
```

3. 创建 NSString 并设置其值：

NSString *myString = @"Test String";

4. 创建 NSNumber 并使用类方法设置其值：

NSNumber *myNumber = [NSNumber numberWithInt:1234];

5. 创建 NSDate 并使用类方法将其值设置为当前日期：

NSDate *myDate = [NSDate date];

6. 从您创建的三个对象创建 NSArray：

NSArray *myArray = @[myString, myNumber, myDate];

7. 使用日志消息验证 NSArray：

NSLog(@"%@:%@\n", [myArray description]);

8. 运行代码时，您应该会看到此消息。（间距可能不同。）

2013-12-11 15:31:25.650 Testbed[15808:707] myArray: (
"Test String",
1234,
"2013-12-11 20:31:23 +0000"
)

9. 在 NSArray 上创建 NSEnumerator：

NSEnumerator *myEnumerator = [myArray objectEnumerator];

10. 声明一个对象以在枚举器循环中使用：

id anObject;

11. 使用枚举器遍历每个对象并记录其描述：

while ((anObject = [myEnumerator nextObject])) {
 NSLog(@"%@:%@\n", [anObject description]);
}


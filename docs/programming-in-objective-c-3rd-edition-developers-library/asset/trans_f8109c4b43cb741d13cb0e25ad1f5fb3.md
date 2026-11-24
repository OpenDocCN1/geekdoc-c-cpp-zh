

| 定义的数据类型 | 描述 | 包装方法 | 解包方法 |
|---|---|---|---|
| CGPoint | 由 x 和 y 值组成的点 | valueWithPoint: | pointValue |
| CGSize | 由宽度和高度组成的大小 | valueWithSize: | sizeValue |
| CGRect | 由原点和大小组成的矩形 | valueWithRect: | rectValue |
| NSRange | 描述位置和大小的范围 | valueWithRange: | rangeValue |

下面是一个代码片段，它获取一个 CGPoint 结构体并将其添加到名为 touchPoints 的可变数组中：

```
CGPoint myPoint;
NSValue *pointObj;
NSMutableArray *touchPoints = [NSMutableArray array];
...
myPoint.x = 100; // set the point to (100, 200)
myPoint.y = 200;
...
pointObj = [NSValue valueWithPoint: myPoint]; // make it an object
[touchPoints addObject: pointObj];
```

请务必意识到这样做的必要性。由于 myPoint 是一个结构体，你无法将其直接存储在 touchPoints 数组中。因此，你必须先将其转换为对象。我们使用 valueWithPoint: 方法来完成此操作。

如果你随后想要从 touchPoints 数组中获取最后一个点并将其转换回 CGPoint 结构体，这一行就能搞定：

```
myPoint = [(touchPoints lastObject) pointValue];
```

## 字典对象

字典是由键-对象对组成的数据集合。就像你在字典中查找单词定义一样，你可以通过键从 Objective-C 字典中获取值（对象）。字典中的键必须是唯一的，它们可以是任何对象类型，尽管通常是字符串。与键关联的值也可以是任何对象类型，但不能是 nil。

字典可以是可变的或不可变的；可变字典可以动态添加和删除条目。字典可以根据特定键进行搜索，其内容可以被枚举。程序 15.14 设置了一个可变字典，用作 Objective-C 术语的术语表，并填充了前三个条目。

### 程序 15.14

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *glossary = [NSMutableDictionary dictionary];

    // Store three entries in the glossary
    [glossary setObject: @"A class defined so other classes can inherit from it"
                     forKey: @"abstract class" ];
    [glossary setObject: @"To implement all the methods defined in a protocol"
                     forKey: @"adopt" ];
    [glossary setObject: @"Storing an object for later use"
                     forKey: @"archiving" ];
    // Retrieve and display them
    NSLog (@"abstract class: %@", [glossary objectForKey: @"abstract class"]);
    NSLog (@"adopt: %@", [glossary objectForKey: @"adopt"]);
    NSLog (@"archiving: %@", [glossary objectForKey: @"archiving"]);
    [pool drain];
    return 0;
}
```

### 程序 15.14 输出

abstract class: 供其他类继承的类定义
adopt: 实现协议中定义的所有方法
archiving: 存储对象以供以后使用

### 表达式

[NSMutableDictionary dictionary]
创建一个空的可变字典。你可以使用 setObject:forKey: 方法向字典中添加键-值对。构建字典后，你可以使用 objectForKey: 方法检索给定键的值。程序 15.14 展示了如何检索和显示术语表中的三个条目。在更实际的应用中，用户会输入要定义的单词，程序会在术语表中搜索其定义。

### 枚举字典

程序 15.15 说明了如何使用 dictionaryWithObjectsAndKeys: 方法定义带有初始键-值对的字典。将创建一个不可变字典，程序还展示了如何使用快速枚举循环一次按一个键从字典中检索每个元素。与数组对象不同，字典对象是无序的，因此放入字典中的第一个键-对象对在枚举字典时可能不是首先提取的键。

### 程序 15.15

```
#import <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSDictionary *glossary =
    [NSDictionary dictionaryWithObjectsAndKeys:
     @"A class defined so other classes can inherit from it",
     @"abstract class",
     @"To implement all the methods defined in a protocol",
     @"adopt",
     @"Storing an object for later use",
     @"archiving",
     nil
    ];

    // Print all key-value pairs from the dictionary
    for ( NSString *key in glossary )
        NSLog (@"%@: %@", key, [glossary objectForKey: key]);
    [pool drain];
    return 0;
}
```

### 程序 15.15 输出

```
abstract class: A class defined so other classes can inherit from it
adopt: To implement all the methods defined in a protocol
archiving: Storing an object for later use
```

dictionaryWithObjectsAndKeys: 的参数是对象-键对列表（是的，顺序就是这样），每个对之间用逗号分隔。列表必须以特殊的 nil 对象结束。

程序创建字典后，会设置一个循环来枚举其内容。如所述，键会按顺序从字典中检索，没有特定顺序。

如果你想按字母顺序显示字典的内容，可以先从字典中检索所有键，对其进行排序，然后按排序后的键顺序依次从字典中检索所有值。你可以先使用 NSDictionary 的 allKeys 方法将字典中的所有键提取到数组中，然后对该数组进行排序。接下来，你可以枚举排序后的键数组并从字典中检索相应的值。例如，假设你有一个名为 states 的字典，其中包含美国州名作为键，其对应的首府作为值。下面是一个代码片段，它将按字母顺序显示每个州名及其对应的首府：

```
NSArray *keys = [states allKeys];
keys = [keys sortedArrayUsingComparator:
^(id obj1, id obj2) {
    return [obj1 compare: obj2];
}];
for (NSString *aState in keys)
    NSLog (@"State: %@ Capital: %@", aState, [states objectForKey: aState]);
```

这里我们刚刚展示了字典的一些基本操作。表 15.7 和 15.8 分别总结了用于处理不可变字典和可变字典的一些更常用方法。因为 `NSMutableDictionary` 是 `NSDictionary` 的子集，所以它继承了其方法。

在表 15.7 和 15.8 中，`key`、`key1`、`key2`、`obj`、`obj1` 和 `obj2` 是任意对象，而 `size` 是一个 `NSUInteger` 无符号整数。

### 表 15.7 常用 NSDictionary 方法

| 方法 | 描述 |
|---|---|
| + (id) dictionaryWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil | 使用键-对象对 (key1, obj1), (key2, obj2), ... 创建字典 |
| - (id) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil | 使用键-对象对 (key1, obj1), (key2, obj2), ... 初始化新分配的字典 |
| - (NSArray *) allKeys | 返回包含字典中所有键的数组 |
| - (NSUInteger) count | 返回字典中的条目数 |
| - (NSEnumerator *) keyEnumerator | 返回字典中所有键的 NSEnumerator 对象 |
| - (NSArray *) keysSortedByValueUsingSelector: (SEL) selector | 返回字典中按比较方法 selector 排序的对应值的键数组 |
| - (NSEnumerator *) objectEnumerator | 返回字典中所有值的 NSEnumerator 对象 |
| - (id) objectForKey: key | 返回指定键的对象 |

### 表 15.8 常用 NSMutableDictionary 方法

| 方法 | 描述 |
|---|---|
| + (id) dictionaryWithCapacity: size | 创建具有初始指定大小的可变字典 |
| - (id) initWithCapacity: size | 将新分配的字典初始化为初始指定大小 |
| - (void) removeAllObjects | 从字典中删除所有条目 |
| - (void) removeObjectForKey: key | 从字典中删除指定键的条目 |
| - (void) setObject: obj forKey: key | 将 obj 添加到字典中以供键 key 使用，如果键已存在则替换值 |


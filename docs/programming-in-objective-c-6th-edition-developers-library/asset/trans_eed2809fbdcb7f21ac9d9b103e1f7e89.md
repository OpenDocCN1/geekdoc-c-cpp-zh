

### 表 15.7 常用 NSDictionary 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) dictionaryWithObjectsAndKeys:obj1, key1, obj2, key2, ..., nil` | 使用键-对象对 `{key1, obj1}, {key2, obj2}, ...` 创建字典 |
| `-(instancetype) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | 使用键-对象对 `{key1, obj1}, {key2, obj2}, ...` 初始化新分配的字典 |
| `-(NSArray *) allKeys` | 返回包含字典中所有键的数组 |
| `-(NSUInteger) count` | 返回字典中的条目数 |
| `-(NSEnumerator *) keyEnumerator` | 返回字典中所有键的 NSEnumerator 对象 |
| `-(NSArray *) keysSortedByValueUsingSelector: (SEL) selector` | 返回字典中按比较方法 `selector` 排序其对应值的键数组 |
| `-(NSEnumerator *) objectEnumerator` | 返回字典中所有值的 NSEnumerator 对象 |
| `-(id) objectForKey: key` | 返回指定 `key` 的对象 |
| `-(void) enumerateKeysAndObjectsUsingBlock: (void (^)(id key, id obj, BOOL *stop)) block` | 对字典中的每个条目执行 block，传入键和对应对象。处理将持续，直到所有条目都已枚举或 `stop` 指向的变量被设置为 YES。 |

### 表 15.8 常用 NSMutableDictionary 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) dictionaryWithCapacity: size` | 创建初始指定 `size` 的可变字典 |
| `-(instancetype) initWithCapacity: size` | 将新分配的字典初始化为初始指定 `size` |
| `-(void) removeAllObjects` | 从字典中移除所有条目 |
| `-(void) removeObjectForKey: key` | 从字典中移除指定 `key` 的条目 |
| `-(void) setObject: obj forKey: key` | 将 `obj` 添加到键为 `key` 的字典中，如果 `key` 已存在则替换其值 |

## 集合对象

集合是唯一对象的集合，可以是可变的或不可变的。操作包括搜索、添加和移除成员（可变集合）；比较两个集合；以及查找两个集合的交集和并集。

在本节中，我们将快速了解三个集合类：NSSet、NSMutableSet 和 NSIndexSet。我们还顺便提及 NSCountedSet 类，以便你知道何时可能需要或想要使用该集合。

程序 15.19 展示了集合的一些基本操作。例如，假设你想在程序执行期间多次显示集合的内容。因此，你决定创建一个名为 print 的新方法。你通过创建一个名为 Printing 的新类别，将 print 方法添加到 NSSet 类中。NSMutableSet 是 NSSet 的子类，因此可变集合也可以使用新的 print 方法。

程序 15.19

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

// Add a print method to NSSet with the Printing category

@interface NSSet (Printing)
-(void) print;
@end

@implementation NSSet (Printing)
-(void) print {
    printf (" ( ");
    for (NSNumber *element in self)
        printf (" %li ", (long) [element integerValue]);
    printf (" )\n");
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
    
    NSMutableSet *set1 = [NSMutableSet setWithObjects:
    @1, @3, @5, @10, nil];
    NSSet *set2 = [NSSet setWithObjects:
    @5, @100, @3, @5, nil];
    NSSet *set3 = [NSSet setWithObjects:
    @12, @200, @3, nil];
    
    NSLog (@"set1: ");
    [set1 print];
    NSLog (@"set2: ");
    [set2 print];
    
    // Equality test
    if ([set1 isEqualToSet: set2] == YES)
    NSLog (@"set1 equals set2");
    else
    NSLog (@"set1 is not equal to set2");
    
    // Membership test
    if ([set1 containsObject: @10] == YES)
    NSLog (@"set1 contains 10");
    else
    NSLog (@"set1 does not contain 10");
    
    if ([set2 containsObject: @10] == YES)
    NSLog (@"set2 contains 10");
    else
    NSLog (@"set2 does not contain 10");
    
    // add and remove objects from mutable set set1
    [set1 addObject: @4];
    [set1 removeObject:@10];
    NSLog (@"set1 after adding 4 and removing 10: ");
    [set1 print];
    
    // get intersection of two sets
    [set1 intersectSet: set2];
    NSLog (@"set1 intersect set2: ");
    [set1 print];
    
    // union of two sets
    [set1 unionSet:set3];
    NSLog (@"set1 union set3: ");
    [set1 print];
    
    }
    return 0;
}
```

## 程序 15.19 输出

单击此处查看代码图像

```
set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 5 }
set1 is not equal to set2
set1 contains 10
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 3 1 5 4 }
set1 intersect set2:
{ 3 5 }
set1 union set3:
{ 12 3 5 200 }
```

print 方法使用之前描述的快速枚举技术从集合中检索每个元素。当然，你的 print 方法不够通用，因为它仅适用于包含整数成员的集合。但这里很好地提醒了如何通过类别向类添加方法。²（请注意，print 方法中使用了 C 库的 printf 例程，以在单行上显示每个集合的元素。）

更通用的方法可以调用每个对象的 description 方法来显示集合中的每个成员。这样，包含任何类型对象的集合都可以以可读格式显示。还要注意，你可以使用 NSLog 的单次调用，使用“打印对象”格式字符“%@”来显示任何集合的内容。

setWithObjects: 从以 nil 结尾的对象列表创建一个新集合。创建三个集合后，程序使用你的新 print 方法显示前两个。然后 isEqualToSet: 方法测试 set1 是否等于 set2。它不相等。

containsObject: 方法首先检查整数 10 是否在 set1 中，然后检查是否在 set2 中。该方法返回的布尔值验证它在第一个集合中，不在第二个集合中。

接下来，程序使用 addObject: 和 removeObject: 方法分别向 set1 添加和移除 4 和 10。显示集合的内容验证了操作是否成功。

你可以使用 intersect: 和 union: 方法计算两个集合的交集和并集。在这两种情况下，操作的结果都会替换消息的接收者。

Foundation 框架还提供一个名为 NSCountedSet 的类。这些集合可以表示同一对象的多次出现；但是，对象在集合中不重复出现多次，而是维护一个出现次数计数。因此，第一次将对象添加到集合时，其计数为 1。随后将对象添加到集合会递增计数，而从集合中移除对象会递减计数。如果计数达到零，则实际对象本身会从集合中移除。countForObject: 检索集合中指定对象的计数。

计数集合的一个应用可能是单词计数器应用程序。每次在某些文本中找到单词时，都可以将其添加到计数集合中。当文本扫描完成后，可以从集合中检索每个单词及其计数，该计数指示单词在文本中出现的次数。

我们刚刚展示了集合的一些基本操作。表 15.9 和 15.10 分别总结了用于处理不可变集合和可变集合的常用方法。因为 `NSMutableSet` 是 `NSSet` 的子类，所以它继承了其方法。

在表 15.9 和 15.10 中，`obj`、`obj1` 和 `obj2` 是任意对象；`nsset` 是 `NSSet` 或 `NSMutableSet` 对象；`size` 是 `NSUInteger` 整数。

### 表 15.9 常用 `NSSet` 方法

| 方法 | 描述 |
| :--- | :--- |
| `+(instancetype) setWithObjects: obj1, obj2, ..., nil` | 从对象列表创建一个新集合 |
| `-(id) anyObject` | 返回集合中的任意对象 |
| `-(instancetype) initWithObjects: obj1, obj2, ..., nil` | 使用对象列表初始化新分配的集合 |
| `-(NSUInteger) count` | 返回集合中的成员数 |
| `-(BOOL) containsObject: obj` | 确定集合是否包含 `obj` |
| `-(BOOL) member: obj` | 确定集合是否包含 `obj`（使用 `isEqual:` 方法） |
| `-(NSEnumerator *) objectEnumerator` | 返回集合中所有对象的 `NSEnumerator` 对象 |
| `-(BOOL) isSubsetOfSet: nsset` | 确定接收者的每个成员是否都存在于 `nsset` 中 |
| `-(BOOL) intersectsSet: nsset` | 确定接收者的至少一个成员是否出现在 `nsset` 中 |
| `-(BOOL) isEqualToSet: nsset` | 确定两个集合是否相等 |


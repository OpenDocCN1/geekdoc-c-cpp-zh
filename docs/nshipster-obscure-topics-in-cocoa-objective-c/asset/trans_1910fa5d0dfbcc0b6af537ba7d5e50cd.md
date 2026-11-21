

{
    NSLog(@"%@", error);
}

根据 Cocoa 约定，返回 BOOL 以指示成功或失败的方法，如果有多个失败条件需要区分，鼓励将最终的 NSError ** 参数作为最后一个参数。

一个很好的准则是，你是否能想象 NSError 向上冒泡，并呈现给用户。

- 生成

```
- (BOOL)validateObject:(id)object error:(NSError * __autoreleasing *)error
{
    BOOL success = // ...
    if (!success && error)
    {
        *error = [NSError errorWithDomain:NSHipsterErrorDomain code:42 userInfo:nil];
        return NO;
    }
    return YES;
}
```

## NSOperation

## NSSortDescriptor

```
NSMutableArray *people = [NSMutableArray array];

[firstNames enumerateObjectsUsingBlock:
^(id obj, NSUInteger idx, BOOL *stop)
{
    Person *person = [[Person alloc] init];
    person.firstName = [firstNames objectAtIndex:idx];
    person.lastName = [lastNames objectAtIndex:idx];
    person.age = [ages objectAtIndex:idx];
    [people addObject:person];
}];

NSSortDescriptor *ageSortDescriptor = [NSSortDescriptor sortDescriptorWithKey:@"age" ascending:NO];

NSLog(@"By age: %@", [people sortedArrayUsingDescriptors:@[ageSortDescriptor]]);
```

## NSPredicate

```
NSMutableArray *people = [NSMutableArray array];

[firstNames enumerateObjectsUsingBlock:^(id obj,
    NSUInteger idx, BOOL *stop) {
    Person *person = [[Person alloc] init];
    person.firstName = [firstNames objectAtIndex:idx];
    person.lastName = [lastNames objectAtIndex:idx];
    person.age = @(arc4random() % 100);
    [people addObject:person];
}];

NSPredicate *bobPredicate = [NSPredicate predicateWithFormat:@"firstName = 'Bob'"];
NSPredicate *smithPredicate = [NSPredicate predicateWithFormat:@"lastName = %@", @"Smith"];
NSPredicate *thirtiesPredicate = [NSPredicate predicateWithFormat:@"age >= 30"];
```

- 1. 将 NSPredicate 与集合一起使用

- 2. 将 NSPredicate 与 Core Data 一起使用

### 谓词语法

#### 1. 替换

- %@ 是对象值的可变参数替换——通常是字符串、数字或日期。

- %K 是键路径的可变参数替换。

```
NSPredicate *ageIs33Predicate = [NSPredicate predicateWithFormat:@"%K = %@", @"age", @33];
```

- $VARIABLE_NAME 是一个可以使用 NSPredicate -predicateWithSubstitutionVariables: 替换的值。

```
NSPredicate *namesBeginningWithLetterPredicate = [NSPredicate predicateWithFormat:@"firstName BEGINSWITH[c] $letter"];
NSLog(@"'A' Names: %@", [people filteredArrayUsingPredicate:
    [namesBeginningWithLetterPredicate predicateWithSubstitutionVariables:@{@"letter": @"A"}]
]);
```

#### 2. 基本比较

- = , ==：左侧表达式等于右侧表达式。

- >=, =>：左侧表达式大于或等于右侧表达式。

- <=, =<：左侧表达式小于或等于右侧表达式。

- >, >>：左侧表达式大于右侧表达式。

- <, <<：左侧表达式小于右侧表达式。

- !=, <>：左侧表达式不等于右侧表达式。

- BETWEEN：左侧表达式介于右侧指定的值之间，或等于其中任一值。右侧是一个两值数组（需要数组来指定顺序），给出上界和下界。例如，1 BETWEEN { 0 , 33 } 或 $INPUT BETWEEN { $LOWER, $UPPER }。

#### 3. 基本复合谓词

- AND, &&：逻辑 AND。

- OR, ||：逻辑 OR。

- NOT, !：逻辑 NOT。

#### 4. 字符串比较

- BEGINSWITH：左侧表达式以右侧表达式开头。

- CONTAINS：左侧表达式包含右侧表达式。

- ENDSWITH：左侧表达式以右侧表达式结尾。

- LIKE：左侧表达式等于右侧表达式：? 和 * 可作为通配符，其中 ? 匹配 1 个字符，* 匹配 0 个或多个字符。

- MATCHES：左侧表达式使用正则表达式风格的比较等于右侧表达式（根据 ICU v3，更多详情请参阅 ICU 正则表达式用户指南）。

#### 5. 关系运算

- ANY, SOME：指定以下表达式中的任意元素。例如，ANY children.age < 18。

- ALL：指定以下表达式中的所有元素。例如，ALL children.age < 18。

- NONE：指定以下表达式中没有任何元素。例如，NONE children.age < 18。这在逻辑上等同于 NOT (ANY ...) 。

- IN：等效于 SQL IN 操作，左侧必须出现在右侧指定的集合中。例如，name IN { 'Ben', 'Melissa', 'Nick' }。

## NSCompoundPredicate

AND & OR 可用于谓词格式字符串中以创建复合谓词。不过，使用 NSCompoundPredicate 也可以完成相同的操作。

例如，以下谓词是等价的：

```
[NSCompoundPredicate
andPredicateWithSubpredicates:@[
[NSPredicate predicateWithFormat:@"age > 25"],
[NSPredicate predicateWithFormat:
@"firstName == %@", @"Quentin"]
];

[NSPredicate predicateWithFormat:@"(age > 25) AND (firstName == %@)", @"Quentin"];
```

## NSComparisonPredicate

### 块谓词

```
NSPredicate *shortNamePredicate = [NSPredicate predicateWithBlock:
^BOOL(id evaluatedObject, NSDictionary *bindings) {
    return [[evaluatedObject firstName] length] <= 5;
}];

NSLog(@"Short Names: %@", [people filteredArrayUsingPredicate:shortNamePredicate]);
// ["Alice Smith", "Bob Jones"]
```

由于块可以封装任何类型的计算，因此存在一整类无法使用 NSPredicate 格式字符串表达的查询（例如，针对在运行时动态计算的值进行求值）。

使用 predicateWithBlock: 创建的 NSPredicate 不可用于由 SQLite 存储支持的 Core Data 获取请求。

## NSExpression

### 求值数学

```
NSExpression *expression = [NSExpression expressionWithFormat:@"4 + 5 - 2**3"];
id value = [expression expressionValueWithObject:nil context:nil];
// 1
```

### 函数

- 1. 统计
  - average:
  - sum:
  - count:
  - min:
  - max:
  - median:
  - mode:
  - stddev:
- 2. 基本算术
  - addTo:
  - from:subtract:
  - multiplyBy:
  - divideBy:
  - modulusBy:
  - abs:
- 3. 高级算术
  - sqrt:
  - log:
  - ln:
  - raiseToPower:
  - exp:
- 4. 界限函数
  - ceiling: - 数组中不小于该值的最小整数值
  - trunc: - 不大于该值的最近整数值
- 5. 遮蔽 math.h 函数的函数
  - floor:
- 6. 随机函数
  - random
  - random:
- 7. 二进制算术
  - bitwiseAnd:with:
  - bitwiseOr:with:
  - bitwiseXor:with:
  - leftshift:by:
  - rightshift:by:
  - onesComplement:

- 8. 日期函数
  - now

- 9. 字符串函数
  - lowercase:
  - uppercase:

### 自定义函数

首先，在分类中定义相应的方法：

```
@interface NSNumber (Factorial)
- (NSNumber *)factorial;
@end

@implementation NSNumber (Factorial)
- (NSNumber *)factorial
{
    return @(tgamma([self doubleValue] + 1));
}
@end
```

然后，这样使用该函数：

```
NSExpression *expression = [NSExpression expressionWithFormat:@"FUNCTION(4.2, 'factorial')"];
id value = [expression expressionValueWithObject:nil context:nil];
// 32.578...
```

## NSFileManager

### 确定文件是否存在

```
NSFileManager *fileManager = [NSFileManager defaultManager];

NSString *documentsPath =
    [[NSSearchPathForDirectoriesInDomains(
     NSDocumentDirectory, NSUserDomainMask, YES) firstObject];

NSString *filePath = [documentsPath stringByAppendingPathComponent:@"file.txt"];

BOOL fileExists = [fileManager
    fileExistsAtPath:filePath];
```

### 列出目录中的所有文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSURL *bundleURL = [[NSBundle mainBundle] bundleURL];
NSArray *contents =
    [fileManager contentsOfDirectoryAtURL:bundleURL
    includingPropertiesForKeys:@[]
    options:NSDirectoryEnumerationSkipsHiddenFiles
    error:nil];

NSPredicate *predicate =
    [NSPredicate predicateWithFormat:
     @"pathExtension ENDSWITH \"png\""];
for (NSString *path in
     [contents filteredArrayUsingPredicate:predicate])
{
    // Enumerate each .png file in directory
}
```

### 递归枚举目录中的文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSURL *bundleURL = [[NSBundle mainBundle] bundleURL];
NSDirectoryEnumerator *enumerator =
    [fileManager enumeratorAtURL:bundleURL
    includingPropertiesForKeys:@[NSURLNameKey,
                                 NSURLIsDirectoryKey]
    options:NSDirectoryEnumerationSkipsHiddenFiles
    errorHandler:^BOOL(NSURL *url, NSError *error)
    {
        NSLog(@"[Error] %@ %@", error, url);
        return YES;
    }];

NSMutableArray *usableFileURLs = [NSMutableArray array];
for (NSURL *fileURL in enumerator)
{
    NSNumber *isDirectory;
    [fileURL getResourceValue:&isDirectory forKey:NSURLIsDirectoryKey error:nil];
    NSNumber *isHiddenFile;
    [fileURL getResourceValue:&isHiddenFile forKey:NSURLIsHiddenKey error:nil];
    // Skip directories with "." prefix, for example
    // (isDirectory boolValue) &&
    //     [[fileName hasPrefix:@"."]]
    {
        [enumerator skipDescendants];
        continue;
    }
}
```


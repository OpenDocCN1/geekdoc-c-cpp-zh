

## AddressBook 实现文件

```objective-c
-(void) print
{
    NSLog (@"=====================================");
    NSLog (@"%-3ls ", name UTF8String);
    NSLog (@"%-3ls ", email UTF8String);
    NSLog (@"");
    NSLog (@"");
    NSLog (@"");
    NSLog (@" 0 0");
    NSLog (@"=====================================");
}
```

```objective-c
-(id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard retainName: name andEmail: email];
    return newCard;
}
```

```objective-c
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

```objective-c
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
```

```objective-c
-(id) initWithCoder: (NSCoder *) decoder
{
    name = [[decoder decodeObjectForKey: @"AddressCardName"] retain];
    email = [[decoder decodeObjectForKey: @"AddressCardEmail"] retain];
    return self;
}
```

```objective-c
-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
@end
```

## AddressBook 实现文件

```objective-c
#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

// set up the AddressBook's name and an empty book
-(id) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [[NSString alloc] initWithString: name];
        book = [[NSMutableArray alloc] init];
    }

    return self;
}

-(id) init
{
    return [self initWithName: @"Unnamed Book"];
}

-(void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}

// Alternate sort using blocks
-(void) sort2
{
    [book sortUsingComparator:
        ^(id obj1, id obj2) {
            return [[obj1 name] compare: [obj2 name]];
        }];
}

-(void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}
```

```objective-c
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

-(int) entries
{
    return [book count];
}

-(void) list
{
    NSLog (@"======= Contents of: %@ =======", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%-20s %-32s", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"======= End of Contents =======");
}

// lookup address card by name - assumes an exact match

-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [[nextCard name] caseInsensitiveCompare: theName]
             == NSOrderedSame )
            return nextCard;
    return nil;
}

-(void) dealloc
{
    [bookName release];
    [book release];
    [super dealloc];
}

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}
```

```objective-c
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookName"]
                     retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}

// Method for NSCopying protocol

-(id) copyWithZone: (NSZone *) zone
{
    id newBook = [[self class] allocWithZone: zone];

    [newBook initWithName: bookName];

    // The following will do a shallow copy of the address book

    [newBook setBook: book];

    return newBook;
}
@end
```

## 索引

### 符号

- == (双等号), 98
- ; (分号), 19
- _ (下划线), 33
- \0\ (空字符), 251
- \ (反斜杠), 20
- != (不等于) 运算符, 72
- #define 语句, 233-239
- #else 语句, 243-244
- #else 语句, 241-243
- #ifdef 语句, 241-243
- #ifndef 语句, 241-243
- #if 语句, 243-244
- #import 语句, 234, 240-241
- #include 语句, 234
- #undef 语句, 244
- % (取模运算符), 60-61
- & 运算符, 239
- & (地址) 运算符, 274
- * (星号), 42, 55,
- ++ (自增运算符), 282, 287
- + (加号), 55
- + (一元加运算符), 59
- += (加等于) 运算符, 63
- ++ (自增) 运算符, 287
- , (逗号), 268
- -- (自减运算符), 282
- - (减号), 35, 55
- / (斜杠), 18, 55
- : (冒号), 118, 188
- ; (分号), 236
- < (小于) 运算符, 72
- <= (小于或等于) 运算符, 72
- == (等号), 262
- === (等于) 运算符, 72
- > (大于) 运算符, 72
- >= (大于或等于) 运算符, 72
- ? (问号), 118
- @catch 块, 193
- @class 指令, 159-163
- @finally 块, 193
- @implementation 部分, 37-38
- @interface 指令, 423
- @interface 部分, 32-37
- @optional 指令, 226
- @package 指令, 200
- @private 指令, 200
- @property 指令, 128
- @protected 指令, 200
- @protocol 指令, 225
- @public 指令, 200
- @ 符号, 19
- @throw 指令, 193
- @try, 处理异常, 191-193
- { } (花括号), 256
- ~ (波浪号), 370, 383

### A

- absoluteValue 函数, 259
- 抽象类, 175
- 访问
  - 文档, 306
  - 文件, 369
  - 实例变量, 45-48
  - 局部变量, 137
  - Mac OS X 参考库, 308
  - 属性, 130
- 访问器方法。另请参阅 getter 方法；setter 方法
  - 事件循环, 412
  - 合成的, 128-130
- 操作, 449
- 添加, 462
  - 在对象中, 28
- addCard: 方法, 340
- 添加
  - 操作, 462
  - 类别, 219
  - 类, 124
  - 描述方法, 315
  - else 子句, 101
  - 扩展, 220
  - 分数, 30
  - 实例变量, 173-175
  - 标签, 460
  - 方法, 154-167, 219
- add: 方法, 133, 140, 141, 182, 220
  - 测试, 142
- AddressBook 类, 226, 340-342
  - 归档, 433
- AddressCard 类, 332-337
  - 合成方法, 337-339
- addresscard.h 接口文件, 434
- 地址
  - 地址簿, 格式化, 332-337
  - 内存指针, 291-292
- addSubView: 方法, 401
- 高级类型定义, 235
- 算法
  - 公约数, 257
  - while 语句, 82
- allKeys 方法, 358
- 分配
  - 内存, 19, 39, 423
  - 事件循环, 411-413
  - 继承, 157-158
  - 对象, 141-146, 413, 424
- allocF 类, 203
- alloc 消息, 39
- alloc 方法, 153, 204
- 替代名称, 分配数据类型, 208
- 分析
  - 字符, 104
  - 内存泄漏, 413
- AND 运算符, 213, 239
  - 复合关系测试, 98
- AppKit, 446
- Apple Computer, 1
- 应用程序
  - Fraction_Calculator 项目, 465-467
  - 层次结构, 445
  - iOS
    - SDK (软件开发工具包), 449
    - 编写, 449
  - iPhone
    - 分数计算器, 464-477
    - 模板, 452
    - 编写, 449-464
- 终端, 15-17
- 终止, 411
- Xcode, 8。另请参阅 Xcode
- 应用程序文件夹, 15
- 应用程序服务层, 446
- 应用
  - 目录, 376
  - 分数, 30-32
  - NSData 类, 374
  - 路径, 383
  - Xcode, 8-15
- 归档, 429
  - 解码方法, 433-440
  - 编码方法, 433-440
  - NSData, 440-443
  - NSKeyedArchiver, 431-433
  - 对象, 复制, 443-444
  - XML 属性列表, 429-431
- 参数
  - 命令行, 298
  - 带动态类型, 186-187
  - 函数, 255
  - 实例变量, 引用, 134
  - 方法, 36-37, 136-137
  - 多个, 130-135
  - 名称, 无参数方法, 133
  - 区域, 423
- 算术
  - 表达式, 55-63
  - 整数, 58-59
  - 运算符, 组合赋值运算符, 63
  - 运算符, 63
- 数组, 248-254, 309
  - 字符, 251
  - 复制, 421
  - 元素, 初始化, 250
  - 索引, 330
  - 方法, 412
  - 多维, 252-254
  - 对象, 328-356
    - 地址簿, 332-337
    - 引用, 419
    - 保存, 431
    - 排序, 350-355
  - 传递, 260-261
  - 指针, 280-290
  - 排序, 350-355
  - 二维, 252
- arraySum 函数, 251
- arrayWithObjects: 方法, 330
- 分配
  - 替代名称到数据类型, 208
  - 块, 262
  - 常量, 235
  - 整数值到枚举数据类型, 208
- 赋值运算符, 63-64
- 赋值语句, 417
- 星号 (*), 42, 55,
- atomically 参数, 430
- AT&T 贝尔实验室, 1
- 属性
  - 标签, 修改, 461
  - nonatomic, 337
- attributesFromAttributedPath: 方法, 371
- 自动局部变量, 256
- 自动释放池, 22, 30, 142, 411, 425
  - 示例, 409-410
  - 内存, 397-398
- NSAutoreleasePool, 306
- 数字对象, 311-314
- availableData 方法, 389

### B

- 反斜杠 (), 20
- 备份文件, 430
- 基本数据类型, 54-55
- 二进制表示法转换, 212


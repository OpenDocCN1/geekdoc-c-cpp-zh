

```objective-c
#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}

// Compare the two names from the specified address cards
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}

- (void) print
{
    NSLog (@"-------------------------------------------");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|     O                 O     |");
    NSLog (@"-------------------------------------------");
}

- (id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}

- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}

- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];
    return self;
}
@end
```

## AddressBook 实现文件

[点击此处查看代码图片]()

```objective-c
#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

// set up the AddressBook's name and an empty book
-(instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

-(instancetype) init
{
    return [self initWithName: @"Unnamed Book"];
}

// Write our own book setter to create a mutable copy
-(void) setBook: (NSArray *) theBook
{
    book = [theBook mutableCopy];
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
         return [obj1 name] compare: [obj2 name]];
     }];
}

-(void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

-(NSUInteger) entries
{
    return [book count];
}

-(void) list
{
    NSLog(@"========== Contents of: %@ =========", bookName);

    for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-32s", [theCard.name UTF8String],
        [theCard.email UTF8String]);

    NSLog(@"==============================================");
}

// lookup address card by name – assumes an exact match
-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
    if ( [nextCard name] caseInsensitiveCompare: theName) == NSOrderedSame )
        return nextCard;

    return nil;
}

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}

-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];

    return self;
}

// Method for NSCopying protocol
-(id) copyWithZone: (NSZone *) zone
{
    id newBook = [[[self class] allocWithZone: zone] init];

    [newBook setBookName: bookName];

    // The following will do a shallow copy of the address book
    [newBook setBook: book];

    return newBook;
}
```

## Index

### Symbols

- +（加法）运算符；54-58
- &（地址）运算符；278
- +=（赋值）运算符；64
- =（赋值）运算符；64-65, 74
- -=（赋值）运算符；64
- *（星号），42
- @（at符号），20, 317
- &（按位与）运算符；215
- |（按位或）运算符；216
- ^（按位异或）运算符；216-217
- ^（插入符号），267
- :（冒号），123
- ,（逗号）运算符；299
- /* */ 注释语法；19
- // 注释语法；19
- { }（花括号），20
- --（递减）运算符；78, 291-294
- /（除法）运算符；54-58
- $（美元符号），16
- .（点）运算符；135-136
- “（双引号），132
- ==（等于）运算符；74
- >（大于）运算符；74
- >=（大于或等于）运算符；74
- ++（递增）运算符；78, 291-294
- *（间接）运算符；278
- <<（左移）运算符；218-219
- <（小于）运算符；74
- <=（小于或等于）运算符；74
- &&（逻辑与）运算符；101
- !（逻辑非）运算符；121
- ||（逻辑或）运算符；101
- -（减号），35
- %（取模）运算符；60-61
- *（乘法）运算符；54-58
- !=（不等于）运算符，74
- ~（按位取反）运算符，217-218
- #（井号），237
- ?（问号），123
- >>（右移）运算符，219-220
- ;（分号），84
- -（减法）运算符，54
- ~（波浪号），378
- -（一元负号）运算符，58-60
- _（下划线），34, 201

### A

- 绝对值，计算，94
- 抽象类，176, 485
- 访问
- 实例变量，45-49
- 带点运算符的属性，135-136
- 访问器方法
- 定义，485
- 说明，48-49
- 合成的访问器，133-135, 201-202, 491
- add: 方法，139-143, 149-151, 411
- 加法（+）运算符，54-58
- addObject: 方法，359, 370
- 地址（&）运算符，278
- 通讯录程序，2
- 自定义归档，442-445
- 定义，344-347
- 编码-解码方法，438-441
- 快速枚举，347-348
- @implementation 部分，345-346
- @implementation 部分，495-498
- @interface 部分，345, 494
- lookup: 方法，349-351
- removeCard: 方法，352-355
- sortedArrayUsingComparator: 方法，357
- sortUsingComparator: 方法，358-359
- sortUsingSelector: 方法，355-359
- AddressCard 类
- 定义，338-341
- @implementation 部分，339-342
- @implementation 部分，494-495
- @interface 部分，338-339, 493
- 合成的方法，341-344
- 条目
- 查找，349-351
- 删除，352-355
- 排序，355-359
- 快速枚举，347-348
- 概述，338
- 源代码，493-498

### AddressBook class

- 自定义归档，442-445
- 定义，344-347
- 编码/解码方法，438-441
- 快速枚举，347-348
- @implementation 部分，345-346
- @implementation 部分，495-498
- @interface 部分，345, 494
- lookup: 方法，349-351
- removeCard: 方法，352-355
- sortedArrayUsingComparator: 方法，357
- sortUsingComparator: 方法，358-359
- sortUsingSelector: 方法，355-359

### AddressCard class

- 定义，338-341
- @implementation 部分，339-342
- @implementation 部分，494-495
- @interface 部分，338-339, 493
- 合成的方法，341-344

### addresses

- 内存地址，296-297
- URL 地址，从中读取文件，403-404

- 算法，最大公约数（gcd），86-87
- allKeys 方法，365
- alloc 方法，40

### allocation

- 实例，40
- 内存，135-137
- 对象，149-151, 162-163
- allocF 方法，205-206
- allocWithZone: 方法，425
- 替代名称，分配给数据类型，210-211
- AND 运算符
- &（按位与），215
- &&（逻辑与），101
- anyObject 方法，370
- 追加文件，402-403
- appendString: 方法，333
- AppKit，307, 485
- 应用程序包，404-405
- Application Kit，307, 485
- Application Services 层，450
- 应用程序模板，457
- ARC（自动引用计数），41
- @autoreleasepool 块，417-418
- 定义，486
- 说明，415
- 与非 ARC 编译的代码一起使用，418
- 强变量，415-416
- 弱变量，416-417
- archiveRootObject: 方法，434
- 归档
- 使用它复制对象，446-447
- 定义，431, 485
- 编码/解码方法，435-442
- 与 NSData 一起使用，442-445
- 与 NSKeyedArchiver 一起使用，434-435
- 与 XML 属性列表一起使用，431-433
- 参数
- 参数类型，263-265
- 命令行参数，300-302
- 函数参数，259-261
- 方法参数
- 声明，36-37
- 局部变量，144
- 没有参数名的方法，139
- 多个参数，137-143
- arguments 方法，396
- 算术运算符


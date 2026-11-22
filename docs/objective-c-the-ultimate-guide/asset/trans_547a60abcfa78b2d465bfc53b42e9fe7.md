

## OBJECTIVE-C 中的指针

Objective-C 指针简单且易于学习。使用指针可以更轻松地完成某些 Objective-C 编程任务，而另一些任务（例如动态内存分配）则离不开指针。因此，学习指针是成为熟练的 Objective-C 程序员所必需的。让我们从小步骤开始逐步学习。

如你所知，每个变量都是一个内存位置。在 Objective-C 中，每个内存位置都有一个地址，可以使用取地址运算符（&）来访问，该运算符表示内存地址。请参考以下示例，它打印指定变量的地址。

```
#import <Foundation/Foundation.h>

int main () {
   int var1;
   char var2[10];

   NSLog(@"The Address of var1 variable is: %x\n",
   &var1 );

   NSLog(@"The Address of var2 variable is: %x\n",
   &var2 );

   return 0;
}
```

## OBJECTIVE-C 中的指针究竟是什么？

在 Objective-C 中，指针是一个变量，其值是另一个变量的地址，即内存位置的直接地址。与任何变量或常量一样，指针在用于存储任何变量地址之前必须先声明。指针变量声明的一般形式如下：

```
type *var_name;
```

在 Objective-C 中，指针的基类型是 type，它必须是有效的 Objective-C 数据类型，指针变量的名称是 var_name。Objective-C 中用于声明指针的星号 * 与用于乘法的星号相同。不过，在这里，星号表示该变量为指针。有效的指针声明如下：

```
int     *ip;    /* pointer to integer */
double  *dp;    /* pointer to double */
float   *fp;    /* pointer to float */
char    *ch;    /* pointer to character */
```

所有指针值（无论是整数、浮点数、字符还是其他类型）的真实数据类型都是表示内存位置的长十六进制数。不同数据类型指针之间唯一的区别在于指针所指向的变量或常量的数据类型。

## 指针如何工作？

使用指针时，我们经常执行的重要操作只有少数几个。(a) 创建指针变量，(b) 将变量的地址赋值给指针，(c) 最终通过指针变量访问地址处的值。这是使用一元运算符 * 完成的，该运算符返回其参数所给位置的变量值。以下示例使用了这些操作：

```
#import <Foundation/Foundation.h>

int main () {
    int   var = 30;   /* actual variable-declaration */
    int   *ip;        /* pointer variable-declaration */

    ip  = &var;       /* store address of var in the pointer variable*/

    NSLog(@"Address of var variable: %x\n", &var  );

    /* address stored in the pointer variable */
    NSLog(@"Address stored in the ip variable: %x\n", ip );

    /* access value using the pointer */
    NSLog(@"The Value of *ip variable: %d\n", *ip );

    return 0;
}
```

## OBJECTIVE-C 空指针

在 Objective-C 中，如果未知分配的地址，通常最好将 NULL 值赋给指针变量。这在变量声明期间完成。空指针是在 Objective-C 中被赋予 NULL 值的指针。

Objective-C 中的 NULL 指针是多个标准库中声明的零值常量。请查看以下程序：

```
#import <Foundation/Foundation.h>

int main () {
   int  *ptr = NULL;
   NSLog(@"Value of the ptr is : %x\n", ptr );
   return 0;
}
```

在 Objective-C 中编译和执行给定代码时，会产生以下结果：

Value of ptr is: 0

大多数操作系统禁止应用程序访问地址 0 处的内存，因为操作系统保留了该内存。但是，内存地址 0 很重要，因为它指示指针不应指向可访问的内存区域。同样，如果指针具有 null（零）值，则假定它指向空。

要检查空指针，请使用以下语句：

if(ptr)    /* 如果 x 不为 null 则成功 */
if(!ptr)   /* 如果 x 为 null 则成功 */

## 关于 OBJECTIVE-C 指针的详细信息

指针在 Objective-C 编程中至关重要，包含几个简单的概念。以下是每位 Objective-C 开发者都应了解的几个关键指针概念：

| 序号 | 概念和描述 |
|---|---|
| 1 | Objective-C - 指针运算<br>指针上可用四个算术运算符：++、--、+、- |
| 2 | Objective-C - 指针数组<br>数组可用于包含指针集合。 |
| 3 | Objective-C - 指针的指针<br>Objective-C 支持指针的指针，以此类推。 |
| 4 | 在 Objective-C 中将指针传递给函数<br>通过引用或地址传递参数允许被调用的函数<br>更改调用代码中提供的参数。 |
| 5 | 在 Objective-C 中从函数返回指针<br>Objective-C 中的函数可以返回指向局部变量、静态变量或动态分配内存的指针。 |

## OBJECTIVE-C 中的字符串

在 Objective-C 编程语言中，字符串由 NSString 表示，其子类 NSMutableString 提供了用于构建字符串对象的众多方法。Objective-C @"..." 语法是生成字符串对象的最简单方法。

```
NSString *greeting = @"Heyyy";
```

以下是生成和打印字符串的简单示例。

```
#import <Foundation/Foundation.h>

int main () {
   NSString *greeting = @"Heyyy";

   NSLog(@"The Greeting message is: %@\n", greeting );

   return 0;
}
```

Objective-C 提供了大量操作字符串的技术。

| 序号 | 方法和用途 |
|---|---|
| 1 | – (NSString *)capitalizedString;<br>返回接收者的大写形式。 |
| 2 | – (unichar)characterAtIndex:(NSUInteger)index;<br>返回给定数组位置的字符。 |
| 3 | – (double)doubleValue;<br>作为 double，此方法返回接收者文本的浮点值。 |
| 4 | – (float)floatValue;<br>作为 float，它返回接收者文本的浮点值。 |
| 5 | – (BOOL)hasPrefix:(NSString *)aString;<br>布尔值指示提供的字符串是否匹配接收者的起始字符。 |
| 6 | – (BOOL)hasSuffix:(NSString *)aString;<br>布尔值指示提供的字符串是否匹配接收者的结束字符。 |
| 7 | – (id)initWithFormat:(NSString *)format ...;<br>返回通过将给定格式字符串作为模板进行格式化，然后替换其余参数值而创建的 NSString 对象。 |
| 8 | – (NSInteger)integerValue;<br>返回接收者文本的 NSInteger 值。 |
| 9 | – (BOOL)isEqualToString:(NSString *)aString;<br>返回布尔值，指示提供的字符串和接收者是否使用基于 Unicode 的字面比较相等。 |
| 10 | – (NSUInteger)length;<br>返回接收者中的 Unicode 字符数。 |
| 11 | – (NSString *)lowercaseString;<br>返回接收者的小写形式。 |
| 12 | – (NSRange)rangeOfString:(NSString *)aString;<br>返回指定字符串在接收者中首次出现的范围。 |
| 13 | – (NSString *)stringByAppendingFormat:(NSString *)format ...;<br>返回通过将由提供的格式字符串和以下参数组成的字符串附加到接收者而创建的字符串。 |
| 14 | – (NSString *)stringByTrimmingCharactersInSet:(NSCharacterSet *)set;<br>返回通过从接收者特定字符集的两端消除字符而创建的新字符串。 |
| 15 | – (NSString *)substringFromIndex:(NSUInteger)anIndex;<br>返回包含接收者从提供的索引到末尾的字符的新字符串。 |

以下示例使用了上述讨论的几个函数：

```
#import <Foundation/Foundation.h>

int main ()
{
    NSString *str1 = @"Hello";
    NSString *str2 = @"Everyone";
    NSString *str3;
    int len ;
}
```


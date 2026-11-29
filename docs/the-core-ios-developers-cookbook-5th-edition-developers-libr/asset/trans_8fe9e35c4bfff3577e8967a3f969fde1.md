

## Objective-C 字面量

想想你在代码中有多少次需要输入像 [NSNumber numberWithInteger:5] 这样千篇一律的模板来生成数字对象。也许你已经定义了宏来简化编码。从 Xcode 4.4 和 LLVM 4.0 开始，Objective-C 字面量引入了一些特性，把诸如 NSNumber 和 NSArray 创建实例这类笨拙的构造，变成了易读而精简的表达式。

作为长期为 NSNumber 声明创建/使用宏定义的人，我们非常喜欢这些字面量所带来的更可读、更简洁的代码。这些字面量省去了大量的输入，并提供了自然、连贯的呈现方式。

现在，你不必再建立一连串没完没了的声明，而可以直接使用像 @5 这样简单的字面量。这种数字字面量和你多年来使用的字符串字面量如出一辙。字符串是在 @ 符号后跟一个字符串常量（例如 @"hello"）；数字则是在 @ 符号后跟一个数值。类似的字面量还简化了 NSDictionary 和 NSArray 的创建与索引。

这一新进展把以往冗长的构造压缩在一起，形成更简单、更简洁的表示形式。

### 数字

借助其 LLVM Clang 编译器的魔力，Xcode 的数字字面量允许你把整数、浮点数之类的标量值包装进对象容器中。只需在标量前加上 @ 前缀。例如，你可以按如下方式把 2.7182818 转换为一个符合规范的 NSNumber 对象：

```
NSNumber *eDouble = @2.7182818;
```

这个字面量在功能上等价于下面的写法：

```
NSNumber *eDouble = [NSNumber numberWithDouble: 2.7182818];
```

区别在于，编译器替你完成了繁重的活儿。你不必使用类方法调用，也不必写出完整的方法（连同方括号一起）。相反，你只需在数字前加上 @，剩下的工作交给 Clang 去做。

标准后缀让你可以指定一个数字是 float（f）、long（L）、long long（LL）还是 unsigned（U）。下面是一些使用它们的示例。注意每个声明多么简单，不需要你使用大量专门的方法调用：

```
NSNumber *two = @2; // [NSNumber numberWithInt:2];
NSNumber *twoUnsigned = @2U; // [NSNumber numberWithUnsignedInt:2U];
NSNumber *twoLong = @2L; // [NSNumber numberWithLong:2L];
NSNumber *twoLongLong = @2LL; // [NSNumber numberWithLongLong:2LL];
NSNumber *twoDouble = @2.7182818; // [NSNumber numberWithDouble: 2.7182818];
NSNumber *efloat = @2.7182818F; // [NSNumber numberWithFloat: 2.7182818F];
```

遗憾的是，根据 Clang 规范，你无法包装 long double 类型的数字。（Apple 的运行时也不支持 long double。）请注意，下面的语句会导致编译器报错：

```
NSNumber *longDouble = @2.7182818L; // Will not compile
```

布尔常量 @YES 和 @NO 会生成等价于 [NSNumber numberWithBool:YES] 和 [NSNumber numberWithBool:NO] 的数字对象。

最后，注意 @-5 在 Xcode 4.5 及更高版本中可用。你不必把值括在圆括号里。

### 装箱

Xcode 4.4 只支持在 @ 之后使用字面量标量常量。如果你想先对一个值求值，再把它转换为数字对象，就必须使用传统的方法调用：

```
NSNumber *two = [NSNumber numberWithInt:(1+1)];
```

Xcode 4.5 引入了装箱表达式支持，避免了这种笨拙的做法。装箱表达式是指先被求值、然后转换为数字对象的值。装箱表达式用圆括号括起来，它告诉编译器先求值，再转换为对象。例如：

```
NSNumber *two = @(1+1);
```

以及

```
int foo = ...; // some value
NSNumber *another = @(foo);
```

装箱表达式并不限于数字，它们同样适用于字符串。下面的赋值会对 @"str1") 的结果求值，并由这些结果构造出一个 NSString（也就是 @"World!"）：

```
NSString *results = @{@"Hello World!", @""};
```

### 枚举

在使用装箱时，你还需要考虑其他一些因素。以枚举为例。虽然你可能认为自己应该能够定义一个枚举然后直接使用它，但允许以 @ 开头、后接文本的用户自定义序列会引发问题。请看下面这个选得不太好的枚举：

```
enum { interface, implementation, protocol };
```

你可能会设想，通过下面的定义就能创建一个值为 2 的 NSNumber：

```
NSNumber *which = @protocol;
```

很明显，这样做很糟糕。装箱可以避免与当前及未来以 @ 作分隔的字面量产生任何冲突：

```
NSNumber *which = @(protocol); // [NSNumber numberWithInt:2];
```

### 容器字面量

容器字面量为 LLVM Clang 编译器又增添了一项出色的语言特性。在此之前，你必须像下面这段代码那样创建字典和数组，它创建了一个含三个元素的数组和一个含三个键的字典：

```
NSArray *array = [NSArray arrayWithObjects: @"one", @"two", @"three", nil];
NSDictionary *dict = [NSDictionary dictionaryWithObjectsAndKeys:
    @"value 1", @"key 1",
    @"value 2", @"key 2",
    @"value 3", @"key 3",
    nil];
```

这些写法冗长，而且需要一个 nil 终止符。这并不总是坏事，但它确实容易被忘记，而且几乎每位开发者都在某个时候被它坑过。更重要的是，字典声明要求先写值、后写键。这与大多数人构想和表达字典条目的方式正好相反，尽管方法名已经表明了正确的顺序。

容器字面量通过引入一种全新的、更简单的语法解决了这两个问题。下面的示例声明了一个数组和一个字典，其内容与前面详细介绍的手动示例相同：

```
NSArray *array = @[@"one", @"two", @"three"];
NSDictionary *dict = @{
    @"key 1": @"value 1",
    @"key 2": @"value 2",
    @"key 3": @"value 3"
};
```

数组字面量由方括号和逗号分隔的项列表组成。字典则由花括号括起来的列表构成，其中逗号分隔的键/值对通过冒号关联。在这两种情况下，你都不需要添加 nil 终止符。注意，键/值的顺序被改成了合理得多的“先键后值”，而不是旧式的“先对象后键”布局。

求值时，这些表达式产生的结果与前面用传统方式声明的两个赋值相同。标准的容器规则依然适用：

-   不要添加求值结果为 nil 的键或值。
-   确保每一项的类型都是对象指针。
-   键必须符合 <NSCopying>。

### 下标

Clang 引入了使用标准下标（通过方括号）访问容器的方式。换句话说，现在你可以像访问 C 数组那样访问 NSArray。对 NSDictionary 也可以这样做，只不过是用键而不是数字来索引。下面是用前面声明的数组和字典进行访问的几个示例：

```
NSLog(@"%@", array[1]); // @"two"
NSLog(@"%@", dictionary[@"key2"]); // @"value 2"
```

但你并不局限于值的查找。使用这种新语法，你还可以对可变实例执行赋值。下面演示如何在简单赋值中使用新的下标特性：

```
mutableArray[0] = @"first";
mutableDictionary[@"some key"] = @"new value";
```

你仍然要留意索引。读取或写入超出数组范围的索引会抛出异常。

最棒的是，你可以通过实现对几个核心方法的支持，把这种下标行为扩展到自定义类。因此，如果你想让自定义类的某个元素提供索引访问，只需实现下列一个或多个方法即可提供该支持：

-   (id) objectAtIndexedSubscript: anIndex
-   (void) setObject: newValue atIndexedSubscript: anIndex
-   (id) objectForKeyedSubscript: aKey
-   (void) setObject: newValue forKeyedSubscript: aKey

你可以选择按序号访问（数组式索引）还是按关键字访问（字典式键），以及该访问是否可以更新值（可变风格）。只需实现你想支持的方法，剩下的交给编译器为你处理。


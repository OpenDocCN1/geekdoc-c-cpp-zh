

异常，除非是真正特殊的情况（例如，设备内存耗尽）。

我们介绍了 NSError 的基本用法，但请记住，有几个内置类专门用于处理和显示错误。不幸的是，这些都是图形组件，因此超出了本书的范围。《iOS Succinctly 续篇》有关于显示和从错误中恢复的专门章节。

在《Objective-C Succinctly》的最后一章中，我们将讨论 Objective-C 中较为令人困惑的主题之一。我们将发现块如何让我们像处理数据一样处理功能。这将对 Objective-C 应用程序中可能实现的内容产生深远影响。

## 第 9 章 块

**块**实际上是 C 编程语言的扩展，但 Apple 的 Objective-C 框架大量使用它们。它们与 C# 的 lambda 表达式相似，因为它们允许你内联定义一段语句，并像对象一样将其传递给其他函数。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_101_0.png)

图 36：使用函数处理数据与使用块执行任意操作

块对于定义回调方法非常方便，因为它们允许你在调用点而不是程序中的其他位置定义所需功能。此外，块作为闭包实现（就像 C# 中的 lambda 表达式一样），这使得无需任何额外工作即可捕获块周围的局部状态。

### 创建块

与本书中一直使用的 Objective-C 语法相比，块语法可能有点令人不安，所以如果需要一段时间才能熟悉它们，请不要担心。我们将从一个简单的示例开始：

```
^(int x) {
    return x * 2;
};
```

这定义了一个接受整数参数 x 并返回该值乘以二的块。除了插入符（^）之外，这类似于一个普通函数：它在括号中有一个参数列表，一个用花括号括起来的指令块，以及一个（可选的）返回值。在 C# 中，这写作：

```
x => x * 2;
```

但是，块不仅限于简单表达式——它们可以包含任意数量的语句，就像函数一样。例如，你可以在返回值之前添加一个 NSLog() 调用：

```
^(int x) {
    NSLog(@"About to multiply %i by 2.", x);
    return x * 2;
};
```

### 无参数块

如果你的块不接受任何参数，你可以完全省略参数列表：

```
^ {
    NSLog(@"This is a pretty contrived block.");
    NSLog(@"It just outputs these two messages.");
};
```

### 将块用作回调

单独来看，块并不十分有用。通常，你会将它们作为回调函数传递给另一个方法。这是一个非常强大的语言特性，因为它让你将功能作为参数，而不是局限于数据。你可以像传递任何其他字面量值一样将块传递给方法：

```
[anObject doSomethingWithBlock:^(int x) {
    NSLog(@"Multiplying %i by two");
    return x * 2;
}];
```

doSomethingWithBlock: 实现可以像运行函数一样运行块，这为许多新的组织范式打开了大门。

作为一个更实际的示例，让我们来看看 NSMutableArray 定义的 sortUsingComparator: 方法。它提供了与我们在数据类型章节中使用的 sortedArrayUsingFunction: 方法完全相同的功能，只是你在块中定义排序算法，而不是定义一个完整的函数：

### 包含的代码示例：SortUsingBlock

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray arrayWithObjects:
                                   [NSNumber numberWithFloat:3.0f],
                                   [NSNumber numberWithFloat:5.5f],
                                   [NSNumber numberWithFloat:1.0f],
                                   [NSNumber numberWithFloat:12.2f], nil];

        [numbers
         sortUsingComparator:^NSComparisonResult(id obj1, id obj2) {
             float number1 = [obj1 floatValue];
             float number2 = [obj2 floatValue];
             if (number1 < number2) {
                 return NSOrderedAscending;
             } else if (number1 > number2) {
                 return NSOrderedDescending;
             } else {
                 return NSOrderedSame;
             }
         }];

        for (int i=0; i<[numbers count]; i++) {
            NSLog(@"%i: %0.1f", i, [[numbers objectAtIndex:i] floatValue]);
        }

        return 0;
    }
}
```

同样，这是一个简单的升序排序，但能够在函数调用的同一位置定义排序算法，比在程序的其他地方定义独立函数更直观。还要注意，你可以在块中声明局部变量，就像在函数中一样。

标准 Objective-C 框架使用这种设计模式来处理从排序、枚举到动画的所有事情。事实上，你甚至可以用 NSArray 的 enumeratedObjectsUsingBlock: 方法替换上一个示例中的 for 循环，如下所示：

```
[sortedNumbers
 enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
     NSLog(@"%i: %0.1f", idx, [obj floatValue]);
     if (idx == 2) {
         // Stop enumerating at the end of this iteration.
         *stop = YES;
     }
 }];
```

obj 参数是当前对象，idx 是当前索引，*stop 是提前退出枚举的一种方式。将 *stop 指针设置为 YES 告诉方法在当前迭代后停止枚举。所有这些行为都由 enumeratedObjectsUsingBlock: 方法指定。

虽然动画对本书来说有点偏离主题，但简要解释一下仍然值得，以帮助理解块的实用性。UIView 是 iOS 编程中最常用的类之一。它是一个通用图形容器，允许你通过 animateWithDuration:animations: 方法对其内容进行动画处理。第二个参数是一个定义动画最终状态的块，该方法会自动使用第一个参数来确定如何动画化属性。这是定义过渡和其他基于计时器的行为的一种优雅、用户友好的方式。我们将在即将出版的《iOS Succinctly》一书中更详细地讨论动画。

### 存储和执行块

除了将块传递给方法之外，块还可以存储在变量中以供以后使用。这种用例本质上充当定义函数的一种替代方式：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int (^addIntegers)(int, int);
        
        addIntegers = ^(int x, int y) {
            return x + y;
        };
        
        int result = addIntegers(24, 18);
        NSLog(@"%i", result);
    }
    return 0;
}
```

首先，让我们来看看声明块变量的语法：int (^addIntegers)(int, int)。这个变量的名称只是 addIntegers（不带插入符）。如果你使用块的时间不长，这可能会令人困惑。将插入符视为块版本的解引用运算符（*）会有所帮助。例如，名为 addIntegers 的指针会声明为 *addIntegers——同样，同名的块声明为 ^addIntegers。但是，请记住这仅仅是表面上的相似。

除了变量名之外，你还需要声明与块相关的所有元数据：参数的数量、它们的类型以及返回类型。这使编译器能够对块变量强制执行类型安全。请注意，插入符不是变量名的一部分——它只在声明中需要。

接下来，我们使用标准赋值运算符（=）将块存储在变量中。当然，块的参数 ((int x, int y)) 必须与变量声明的参数类型 ((int, int)) 匹配。块定义后面也需要一个分号，就像普通变量赋值一样。一旦变量被赋值，就可以像调用函数一样调用它：addIntegers(24, 18)。

### 无参数块变量

如果你的块不接受任何参数，你必须在变量中通过在参数列表中放置 void 来显式声明这一点：

```
void (^contrived)(void) = ^ {
    NSLog(@"This is a pretty contrived block.");
    NSLog(@"It just outputs these two messages.");
};
contrived();
```

### 使用变量

块内的变量行为与普通函数中的变量非常相似。你可以在块中创建局部变量，访问传递给块的参数，并使用全局变量和函数（例如，NSLog()）。但是，块还可以访问非局部变量，即封闭词法作用域中的变量。

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    return initialValue + x;
};
NSLog(@"%i", addToInitialValue(10)); // 42
```

在这种情况下，initialValue 在块中被视为非局部变量，因为它在块外部定义（相对于块来说不是局部的）。当然，非局部变量是只读的这一事实意味着你不能对它们进行赋值：

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    initialValue = 5; // This will throw a compiler error.
    return initialValue + x;
};
```

在将内联块用作方法参数时，能够访问周围（非局部）变量是一件大事。它提供了一种方便的方式来表示块中所需的任何状态。


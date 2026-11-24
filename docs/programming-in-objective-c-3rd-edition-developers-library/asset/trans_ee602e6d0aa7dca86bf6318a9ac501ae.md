

## 从方法中分配和返回对象

我们注意到 add: 方法会更改接收消息的对象的值。让我们创建一个新版本的 add:，它将创建一个新的分数来存储加法结果。在这种情况下，我们需要将新的 Fraction 返回给消息发送者。以下是新 add: 方法的定义：

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

方法定义的第一行是这样的：

```
-(Fraction *) add: (Fraction *) f
```

它表明你的 add: 方法将返回一个 Fraction 对象，并且它还将一个 Fraction 对象作为其参数。该参数将被添加到消息的接收者中，该接收者也是一个 Fraction。

该方法分配并初始化一个名为 result 的新 Fraction 对象来存储加法结果。

该方法像以前一样执行加法，将结果的分子和分母分配给你新分配的 Fraction 对象 result。在缩减结果后，你使用 return 语句将其值返回给发送者。请注意，这次我们不想缩减接收者，因为我们没有更改它。相反，我们想缩减 result，这就是为什么这次消息被发送到该对象的原因。

请注意，在 add: 方法内部分配的 Fraction result 所占用的内存被返回且不会被释放。你无法从 add: 方法中释放它，因为方法的调用者需要该对象。因此，使用此方法的用户必须知道返回的对象是一个新实例，并且随后必须释放它。这可以通过提供给类用户的合适文档来传达。

> 注意
> 这里可以利用自动释放池来标记 Fraction 对象以便稍后释放。你将在第 15 章“数字、字符串和集合”和第 17 章“内存管理”中看到如何做到这一点。

## 程序 7.5 测试文件 main.m

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    Fraction *resultFraction;

    [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@"+");
    [bFraction print];
    NSLog (@"=");

    resultFraction = [aFraction add: bFraction];
    [resultFraction print];

    // This time giving the result directly to print
    // memory leakage here!
    [[aFraction add: bFraction] print];

    [aFraction release];
    [bFraction release];
    [resultFraction release];

    [pool drain];

    return 0;
}
```

## 程序 7.5 输出

```
1/4
+
1/2
=
3/4
3/4
```

这里需要一些解释。首先，你定义两个 Fraction——aFraction 和 bFraction——并分别将它们的值设置为 1/4 和 1/2。你还定义了一个名为 resultFraction 的 Fraction。该变量将存储随后的加法操作的结果。

以下代码行将 add: 消息发送给 aFraction，并将 Fraction bFraction 作为其参数传递：

```
resultFraction = [aFraction add: bFraction];
```

在方法内部，分配了一个新的 Fraction 对象并执行了结果加法。存储在 Fraction 对象 result 中的结果随后由方法返回，然后存储在变量 resultFraction 中。你可能已经注意到，我们从未在 main 中为 resultFraction 分配（或初始化）Fraction 对象；这是因为 add: 方法为我们分配了该对象，然后返回了对该对象的引用。该引用随后存储在 resultFraction 中。因此，resultFraction 最终存储了在 add: 方法中分配的 Fraction 对象的引用。

请注意，在程序结束时必须小心释放 resultFraction，即使你没有在 main 中自己分配它。add: 方法分配了它，但清理它仍然是你的责任。

以下消息表达式看起来可能不错，但实际上会造成一个问题：

```
[[aFraction add: bFraction] print];
```

因为你获取 add: 返回的 Fraction 并向其发送 print 消息，你无法随后释放 add: 创建的 Fraction 对象。这是一个内存泄漏的示例。如果你在程序中多次进行这种嵌套消息传递，你最终会累积存储那些内存不会被释放的分数。每次，你都会增加或泄漏一点无法直接恢复的内存。

解决这个问题的一个方法是让 print: 方法返回其接收者，然后你可以释放它。但这似乎有点绕。更好的解决方案是将嵌套消息分为两条独立的消息，就像程序中前面所做的那样。

让我们最后看一下本章中的分数。作为我们的示例，让我们考虑计算以下级数：

![](img/5fde706c2403471710635b881cbb8ab4_161_0.png)

西格玛符号是求和的简写。在这里，它的意思是将 1/2^i 的值相加，其中 i 从 1 变化到 n。也就是说，加 1/2 + 1/4 + 1/8 ... 。如果你使 n 的值足够大，这个级数的和应该趋近于 1。让我们尝试不同的 n 值，看看我们能多接近。

## 程序 7.6 FractionTest.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *sum = [[Fraction alloc] init];
    Fraction *sum2 = [[Fraction alloc] init];
    int i, n, pow2;

    [sum setTo: 0 over: 1]; // set 1st fraction to 0

    NSLog (@"Enter your value for n:");
    scanf ("%i", &n);

    pow2 = 2;
    for (i = 1; i <= n; ++i) {
        [aFraction setTo: 1 over: pow2];
        sum2 = [sum add: aFraction];
        [sum release]; // release previous sum
        sum = sum2;
        pow2 *= 2;
    }

    NSLog (@"After %i iterations, the sum is %g", n, [sum convertToNum]);
    [aFraction release];
    [sum release];

    [pool drain];
    return 0;
}
```

## 程序 7.6 输出

```
Enter your value for n:
5
After 5 iterations, the sum is 0.96875
```

## 程序 7.6 输出（重新运行）

```
Enter your value for n:
10
After 10 iterations, the sum is 0.999023
```

## 程序 7.6 输出（重新运行）

```
Enter your value for n:
15
After 15 iterations, the sum is 0.999969
```

通过将分子设置为 0 并将分母设置为 1，将 Fraction sum 设置为值 0（如果将分子和分母都设置为 0 会发生什么？）。然后程序提示用户输入 n 的值，并使用 scanf 读取它。然后你进入一个 for 循环来计算级数的和。首先，你将变量 pow2 初始化为 2。该变量用于存储 2^i 的值。每次循环时，其值都乘以 2。

for 循环从 1 开始并遍历到 n。每次循环时，你将 aFraction 设置为 1/pow2，即 1/2^1。

让我们逐一查看循环中的三个关键语句：

- 1. sum = [sum add: aFraction];
  这调用 add: 方法，传递参数 aFraction。在该方法中，aFraction 与接收者（sum）相加，结果存储在方法内部分配的分数 result 中。add: 方法返回的分数的引用通过赋值语句存储在变量 sum2 中。在继续下一步之前，请确保你理解这一点。

- 2. [sum release];
  这释放 sum 分数占用的内存。最初，这是程序开始执行时在 main 中分配的分数。但是，每次循环时（由随后的语句），该变量都会被修改以指向不同的分数：即 add: 方法返回的那个分数。

- 3. sum = sum2;
  这获取 add: 方法返回的分数的引用（即我们在 add: 方法中称为 result 的分数，并在上面 #1 中分配给 sum2 的分数），并简单地将其复制到 sum。这是为循环的下一次迭代做准备。在该语句结束时，sum 和 sum2 都指向同一个分数对象，即 add: 方法分配并返回的那个对象。

当 for 循环完成时，你使用 convertToNum 方法以十进制值显示最终结果。你只剩下两个对象需要释放：aFraction 和存储在 sum 中的最终 Fraction 对象。然后程序执行完成。

输出显示了我们在 MacBook Air 上分别运行程序三次时发生的情况。第一次，计算了级数的和并显示了结果值 0.96875。第三次，我们使用 n 的值为 15 运行了程序，这给出了非常接近 1 的结果。


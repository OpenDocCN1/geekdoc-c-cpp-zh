

## 条件编译

如您在此处所示，在以 # 开头的预处理器语句后面，可以放置一个或多个空格。

#ifdef、#else 和 #endif 语句的行为与您预期的一致。如果 #ifdef 行中指定的符号已经定义（通过 #define 语句或在编译程序时通过命令行定义），编译器将处理其后直到 #else、#elif 或 #endif 的行，否则将忽略这些行。

要向预处理器定义符号 POWER_PC，请使用以下语句：

```
#define POWER_PC 1
```

或者甚至只需

```
#define POWER_PC
```

即可。如您所见，在定义的名称后面不需要出现任何文本即可满足 #ifdef 测试。编译器还允许您在编译程序时，通过编译器命令的特殊选项向预处理器定义一个名称。命令行

```
gcc -framework Foundation -D POWER_PC program.m -
```

该命令行向预处理器定义名称 POWER_PC，导致 program.m 内的所有 #ifdef POWER_PC 语句求值为 TRUE（请注意，必须在命令行上在程序名称之前键入 -D POWER_PC）。这种技术使您无需编辑源程序即可定义名称。

在 Xcode 中，您可以在“项目设置”下选择“添加用户定义设置”来添加新的定义名称并指定其值。

#ifndef 语句与 #ifdef 遵循相同的原则。该语句的用法类似，只不过它会在指定符号未定义时处理随后的行。

如前所述，条件编译在调试程序时非常有用。

您的程序中可能嵌入了许多 printf 调用，用于显示中间结果和跟踪执行流程。如果定义了特定名称（例如 DEBUG），您可以通过条件编译将这些语句编译到程序中来启用它们。例如，您可以使用以下语句序列，仅在程序已使用定义的名称 DEBUG 进行编译时才显示某些变量的值：

```
#ifdef DEBUG
NSLog (@"User name = %s, id = %i", username, userid);
#endif
```

您的程序中可能有许多这样的调试语句。在调试程序时，可以定义 DEBUG 进行编译，以便编译所有调试语句。当程序正常工作时，可以在未定义 DEBUG 的情况下重新编译。这还有一个额外的好处，即减小程序的大小，因为所有调试语句都不会被编译进去。

## #if 和 #elif 预处理器语句

#if 预处理器语句提供了一种更通用的方式来控制条件编译。#if 语句可用于测试常量表达式是否求值为非零。如果表达式的结果非零，则处理随后直到 #else、#elif 或 #endif 的行；否则，将跳过这些行。

作为这种用法的示例，Foundation 头文件 NSString.h 中出现了以下行：

```
#ifndef NS_MAX_STRING_LENGTH
#define NSMaximumStringLength (INT_MAX-1)
#endif
```

这会测试已定义变量 MAC_OS_X_VERSION_MIN_REQUIRED 的值与已定义变量 MAC_OS_X_VERSION_10_5 的值。如果前者小于后者，则处理随后的 #define；否则，将跳过它。推测，如果程序在 MAC OS X 10.5 或更高版本上编译，这会将字符串的最大长度设置为整数的最大大小减 1。

特殊运算符

```
defined (name)
```

也可以在 #if 语句中使用。这组预处理器语句的作用相同：

```
#if defined (DEBUG)
#endif
```

和

```
#ifdef DEBUG
...
#endif
```

以下语句出现在 NSObjCRuntime.h 头文件中，目的是根据正在使用的特定编译器定义 NS_INLINE（如果尚未定义）：

```
#if defined(__NS_INLINE__)
 #if defined(__GNUC__)
 #define NS_INLINE __attribute__((always_inline))
 #elif defined(__MWERKS__) || defined(__cplusplus)
 #define NS_INLINE static __inline
 #elif defined(__MSC_VER)
 #define NS_INLINE static __inline
 #elif defined(__WATCOMC__)
 #define NS_INLINE static __inline__
#endif
```

#if 的另一种常见用法出现在如下所示的代码序列中：

```
#if defined (DEBUG) && DEBUG
...
#endif
```

这会导致 #if 之后直到 #endif 之前的语句仅在 DEBUG 已定义且具有非零值时才被处理。

## #undef 语句

有时您需要使已定义的名称变为未定义。您可以使用 #undef 语句来实现这一点。要删除特定名称的定义，请编写以下内容：

```
#undef name
```

因此，此语句删除 POWER_PC 的定义：

```
#undef POWER_PC
```

随后的 #ifdef POWER_PC 或 #if defined (POWER_PC) 语句求值为 FALSE。

至此，我们对预处理器的讨论结束。附录 B，“Objective-C 语言摘要”描述了此处未介绍的其他一些预处理器语句。

## 练习

- 1. 在您的机器上找到系统头文件 limits.h 和 float.h。检查这些文件以查看其中包含的内容。如果这些文件包含其他头文件，请务必也找到它们，以检查其内容。

- 2. 定义一个名为 MIN 的宏，用于返回两个值中的较小值。然后编写一个程序来测试该宏定义。

- 3. 定义一个名为 MAX3 的宏，用于返回三个值中的最大值。编写一个程序来测试该定义。

- 4. 编写一个名为 IS_UPPER_CASE 的宏，如果字符是大写字母，则返回非零值。

- 5. 编写一个名为 IS_ALPHABETIC 的宏，如果字符是字母字符，则返回非零值。该宏应使用章节文本中定义的 IS_LOWER_CASE 宏和练习 4 中定义的 IS_UPPER_CASE 宏。

- 6. 编写一个名为 IS_DIGIT 的宏，如果字符是 0 到 9 的数字，则返回非零值。在另一个名为 IS_SPECIAL 的宏的定义中使用此宏，如果字符是特殊字符（即不是字母也不是数字），则该宏返回非零结果。请务必使用练习 5 中开发的 IS_ALPHABETIC 宏。

254 第 12 章 预处理器

- 7. 编写一个名为 `ABSOLUTE_VALUE` 的宏，用于计算其参数的绝对值。确保该宏能正确求值类似这样的表达式：`ABSOLUTE_VALUE (x + delta)`

- 8. 考虑本章中 `printf` 宏的定义：

```
#define printx(n) printf ( "%i\n", x # n )
```

以下代码能否用于显示 100 个变量 x1-x100 的值？为什么或为什么不？

```
for ( i = 1; i <= 100; ++i )
    printx ( i );
```

## 第 13 章

### 底层 C 语言特性

本章描述了编写 Objective-C 程序不一定需要知道的 Objective-C 语言特性。事实上，其中大部分来自底层 C 编程语言。函数、结构、指针、联合和数组等特性最好按需学习。由于 C 是过程式语言，其中一些特性与面向对象编程相悖。它们还可能干扰 Foundation 框架实现的一些策略，例如内存分配方法或处理包含多字节字符的字符串。

> **注意**
> 在 Objective-C 层面有处理多字节字符的方法，但 Foundation 通过其 `NSString` 类提供了一个更优雅的解决方案。

另一方面，某些应用程序可能要求您使用较低级别的方法，也许是为了优化。例如，如果您正在处理大型数据数组，可能希望使用 Objective-C 的内置数组数据结构，而不是 Foundation 的数组对象（在第 15 章“数字、字符串和集合”中有描述）。如果需要将重复操作分组并模块化程序，函数也很有用。

浏览本章以了解材料概览，读完第二部分“Foundation 框架”后再回来。或者，您可以完全跳过本章，直接进入第二部分（涵盖 Foundation 框架）。如果您最终需要支持他人的代码或开始浏览某些 Foundation 框架头文件，您将遇到本章中介绍的一些结构。几个 Foundation 数据类型，例如 `NSRange`、`NSPoint` 和 `NSRect`，需要对结构有基本的了解，结构在此章中有描述。在这种情况下，您可以返回本章并阅读相应部分以理解这些概念。


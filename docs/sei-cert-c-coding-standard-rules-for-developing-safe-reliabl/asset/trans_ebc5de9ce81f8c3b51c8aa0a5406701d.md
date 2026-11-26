

### 3.1.2 符合解决方案（相同存储持续时间）

在这个符合解决方案中，p 与 c_str 具有相同的存储持续时间，防止 p 在 this_is_OK() 之外取得不确定的值：

```c
void this_is_OK(void) {
    const char c_str[] = "Everything OK";
    const char *p = c_str;
    /* ... */
}
/* p is inaccessible outside the scope of string c_str */
```

或者，p 和 c_str 都可以声明为静态存储持续时间。

### 3.1.3 符合解决方案（不同存储持续时间）

如果有必要让 p 使用静态存储持续时间定义，而 c_str 使用更有限的持续时间，那么在 c_str 销毁之前可以将 p 设置为 NULL。这种做法防止 p 取得不确定的值，尽管对 p 的任何引用都必须检查 NULL。

```c
const char *p;
void is_this_OK(void) {
    const char c_str[] = "Everything OK?";
    p = c_str;
    /* ... */
    p = NULL;
}
```

### 3.1.4 不符合规范的代码示例（返回值）

在这个不符合规范的代码示例中，函数 init_array() 返回指向具有自动存储持续时间的字符数组的指针，调用者可以访问该指针：

```c
char *init_array(void) {
    char array[10];
    /* Initialize array */
    return array;
}
```

当从函数返回指向具有自动存储持续时间的对象的指针时，一些编译器会生成诊断消息，如本示例所示。程序员应在高警告级别下编译代码并解决任何诊断消息。（参见 MSC00-C. 在高警告级别下干净编译。）

### 3.1.5 符合解决方案（返回值）

在这种情况下，解决方案取决于程序员的意图。如果意图是修改 array 的值并使该修改在 `init_array()` 作用域之外持续存在，则可以通过在其他地方声明 `array` 并将其作为参数传递给 `init_array()` 来实现所需行为。

```c
#include <stddef.h>

void init_array(char *array, size_t len) {
    /* Initialize array */
    return;
}

int main(void) {
    char array[10];
    init_array(array, sizeof(array) / sizeof(array[0]));
    /* ... */
    return 0;
}
```

### 3.1.6 不符合规范的代码示例（输出参数）

在这个不符合规范的代码示例中，函数 `squirrel_away()` 将指向局部变量 `local` 的指针存储到函数参数 `ptr_param` 所指向的位置。在 `squirrel_away()` 返回后，指针 `ptr_param` 指向一个生命周期已过期的变量。

```c
void squirrel_away(char **ptr_param) {
    char local[10];

    /* Initialize array */
    *ptr_param = local;
}

void rodent(void) {
    char *ptr;
    squirrel_away(&ptr);
    /* ptr is live but invalid here */
}
```

### 3.1.7 符合解决方案（输出参数）

在这个符合解决方案中，变量 `local` 具有静态存储持续时间；因此，`ptr` 可以用于在 `rodent()` 函数中引用 `local` 数组：

```c
char local[10];

void squirrel_away(char **ptr_param) {
    /* Initialize array */
    *ptr_param = local;
}

void rodent(void) {
    char *ptr;
    squirrel_away(ptr);
    /* ptr is valid in this scope */
}
```

### 3.1.8 风险评估

在对象生命周期之外引用对象可能导致攻击者能够执行任意代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| DCL30-C | 高 | 可能 | 高 | P6 | L2 |

### 3.1.9 相关指南

| 指南 | 详情 |
|---|---|
| CERT C 安全编码标准 | MSC00-C. 在高警告级别下干净编译 |
| SEI CERT C++ 编码标准 | EXP54-CPP. 不要在对象生命周期之外访问对象 |
| ISO/IEC TR 24772:2013 | 对栈帧的悬空引用 [DCM] |
| ISO/IEC TS 17961 | 自动对象地址的泄露 [address] |
| MISRA C:2012 | 规则 18.6（必需） |

### 3.1.10 参考文献

| 参考文献 | 详情 |
|---|---|
| [Coventry 2007] | |
| [ISO/IEC 9899:2011] | 6.2.4, "对象的存储持续时间" |

## 3.2 DCL31-C. 在使用前声明标识符

C11 标准要求类型说明符并禁止隐式函数声明。C90 标准允许变量和函数的隐式类型。因此，一些现有的旧代码使用隐式类型。一些 C 编译器仍然通过允许隐式类型来支持旧代码，但不应在新代码中使用。此类实现可以选择假设隐式声明并继续翻译，以支持使用此功能的现有程序。

### 3.2.1 不符合规范的代码示例（隐式 int）

C 不再允许声明中缺少类型说明符。C 标准 6.7.2 [ISO/IEC 9899:2011] 规定：

> 每个声明的声明说明符中以及每个结构体声明和类型名的说明符-限定符列表中，至少应给出一个类型说明符。

这个不符合规范的代码示例省略了类型说明符：

```c
extern foo;
```

一些 C 实现不会对违反此约束的行为发出诊断。这些不符合规范的 C 翻译器继续将此类声明视为隐含 int 类型。

### 3.2.2 符合解决方案（隐式 int）

这个符合解决方案明确包含类型说明符：

```c
extern int foo;
```

### 3.2.3 不符合规范的代码示例（隐式函数声明）

不允许隐式函数声明；每个函数在被调用之前都必须显式声明。在 C90 中，如果在没有显式原型的情况下调用函数，编译器会提供隐式声明。

C90 标准 [ISO/IEC 8989:1990] 包含此要求：

> 如果函数调用中括号化参数列表之前的表达式仅由一个标识符组成，并且对该标识符不可见任何声明，则该标识符被隐式声明，就好像在包含函数调用的最内层块中出现了声明 extern int identifier(); 一样。

如果在函数调用点不可见函数声明，C90 兼容平台会假设 extern int identifier(); 的隐式声明。

此声明意味着函数可以接受任意数量和类型的参数并返回 int。但是，为了符合当前 C 标准，程序员必须在调用每个函数之前显式原型化它。符合 C 标准的实现可能执行也可能不执行隐式函数声明，但 C 确实要求符合的实现在遇到使用未声明的函数时发出诊断。

在这个不符合规范的代码示例中，如果未显式声明 malloc() 或未包含 stdlib.h，则仅符合 C90 的编译器可能会将 malloc() 隐式声明为 int malloc()。如果平台的 int 大小为 32 位，但指针大小为 64 位，则生成的指针可能会因 malloc() 的隐式声明而被截断，返回一个 32 位整数。

```c
#include <stdio.h>
/* #include <stdlib.h> is missing */
int main(void) {
    for (size_t i = 0; i < 100; ++i) {
        /* int malloc() assumed */
        char *ptr = (char *)malloc(0x100000000);
        *ptr = 'a';
    }
    return 0;
}
```

### 3.2.3.1 实现细节

当使用 Microsoft Visual Studio 2013 为 64 位平台编译时，这个不符合规范的代码示例最终会在循环中解引用 ptr 时导致访问违例。

### 3.2.4 符合解决方案（隐式函数声明）

这个符合解决方案通过包含适当的头文件来声明 malloc()：

```c
#include <stdlib.h>
int main(void) {
    for (size_t i = 0; i < 100; ++i) {
        char *ptr = (char *)malloc(0x100000000);
        *ptr = 'a';
    }
    return 0;
}
```

有关函数声明的更多信息，请参见 DCL07-C. 在函数声明符中包含适当的类型信息。

### 3.2.5 不符合规范的代码示例（隐式返回类型）

不要使用隐式返回类型声明函数。例如，如果函数返回有意义的整数值，请将其声明为返回 `int`。如果它不返回有意义的值，请将其声明为返回 `void`。

```c
#include <limits.h>
#include <stdio.h>
foo(void) {
  return UINT_MAX;
}
int main(void) {
  long long int c = foo();
  printf("%lld\n", c);
  return 0;
}
```

因为编译器假设 `foo()` 对于这个不符合规范的代码示例返回 `int` 类型的值，所以 `UINT_MAX` 被错误地转换为 -1。

### 3.2.6 符合解决方案（隐式返回类型）

这个符合解决方案明确将 `foo()` 的返回类型定义为 `unsigned int`。因此，函数正确返回 `UINT_MAX`。

```c
#include <limits.h>
#include <stdio.h>
unsigned int foo(void) {
  return UINT_MAX;
}
int main(void) {
  long long int c = foo();
  printf("%lld\n", c);
  return 0;
}
```


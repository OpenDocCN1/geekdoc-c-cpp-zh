

这并非完整集合，但这些是最有用、最常用的函数。我们将简要说明它们的用法。

我们可以比较字符串。相等运算符（==）比较指针值；标准库函数 strcmp() 比较 C 风格字符串的值：

```c
const char* s1 = "asdf";
const char* s2 = "asdf";
if (s1 == s2) { /* do s1 and s2 point to the same array? */
    /* (typically not what you want) */
}
if (strcmp(s1, s2) == 0) { /* do s1 and s2 hold the same characters? */
}
```

strcmp() 函数对其两个参数进行三向比较。给定上述 s1 和 s2 的值，strcmp(s1, s2) 将返回 0，表示完全匹配。如果 s1 在字典序上位于 s2 之前，它将返回负数；如果 s1 在字典序上位于 s2 之后，它将返回正数。“字典序”一词大致意思是“如同在字典中一样”。例如：

```c
strcmp("dog", "dog") == 0
strcmp("ape", "dodo") < 0 /* "ape" comes before "dodo" in a dictionary */
strcmp("pig", "cow") > 0 /* "pig" comes after "cow" in a dictionary */
```

指针比较 s1 == s2 的值不保证为 0（false）。实现可能决定使用相同的内存来保存字符串字面量的所有副本，因此我们会得到答案 1（true）。通常，strcmp() 是比较 C 风格字符串的正确选择。

我们可以使用 strlen() 查找 C 风格字符串的长度：

```c
int lgt = strlen(s1);
```

请注意，strlen() 计算字符数时不包括终止符 0。在此例中，strlen(s1) == 4，而存储 "asdf" 需要 5 个字节。这个微小的差别是许多差一错误的根源。

我们可以将一个 C 风格字符串（包括终止符 0）复制到另一个中：

```c
strcpy(s1, s2); /* copy characters from s2 into s1 */
```

你的工作是确保目标字符串（数组）有足够的空间来容纳源字符串中的字符。

strncpy()、strncat() 和 strncmp() 函数是 strcpy()、strcat() 和 strcmp() 的变体，它们最多考虑 n 个字符，其中 n 是它们的第三个参数。请注意，如果源字符串中有超过 n 个字符，strncpy() 不会复制终止符 0，因此结果将不是有效的 C 风格字符串。

strchr() 和 strstr() 函数在第一个参数所指的字符串中查找第二个参数，并返回指向匹配项首字符的指针。与 find() 类似，它们从左到右在字符串中搜索。

令人惊叹的是，这些简单的函数既能完成大量工作，又非常容易犯下小错误。考虑一个简单的问题：将用户名与地址连接起来，中间插入 @ 字符。使用 std::string 可以这样做：

```cpp
string s = id + "@" + addr;
```

使用标准 C 风格字符串函数，我们可以这样写：

```c
char* cat(const char* id, const char* addr)
{
    int sz = strlen(id) + strlen(addr) + 2;
    char* res = (char*) malloc(sz);
    strcpy(res, id);
    res[strlen(id) + 1] = '@';
    strcpy(res + strlen(id) + 2, addr);
    res[sz - 1] = 0;
    return res;
}
```

我们写对了吗？谁来释放 cat() 返回的字符串？

## 试一试

测试 cat()。为什么是 2？我们在 cat() 中留下了一个初学者的性能错误；找出它并删除它。我们“忘记”为代码添加注释。为假设了解标准 C 字符串函数的人添加适当的注释。

## 27.5.1 C 风格字符串和 const

考虑：

```c
char* p = "asdf";
p[2] = 'x';
```

在 C 中这是合法的，但在 C++ 中不是。在 C++ 中，字符串字面量是常量，是不可变的值，因此 p[2] = 'x'（使所指向的值变为 "asdf"）是非法的。不幸的是，很少有编译器能捕捉到导致问题的对 p 的赋值。如果你运气好，会发生运行时错误，但不要依赖于此。相反，请编写

```cpp
const char* p = "asdf"; // now you can't write to "asdf" through p
```

此建议适用于 C 和 C++。

C 的 strchr() 有一个类似但更难发现的问题。考虑：

```cpp
char* strchr(const char* s, int c); /* find c in constant s (not C++) */
const char aa[] = "asdf"; /* aa is an array of constants */
char* q = strchr(aa, 'd'); /* finds 'd' */
*q = 'x'; /* change 'd' in aa to 'x'! */
```

同样，这在 C 和 C++ 中都是非法的，但编译器无法捕捉。有时这被称为“常量性转变”：它将常量变为非常量，违反了关于代码的合理假设。

在 C++ 中，标准库通过不同地声明 strchr() 来解决这个问题：

```cpp
char const* strchr(const char* s, int c); // find c in constant s
char* strchr(char* s, int c); // find c in s
```

strstr() 也是如此。

## 27.5.2 字节操作

在遥远的黑暗时代（20 世纪 80 年代初），在 void* 发明之前，C（和 C++）程序员使用字符串操作来处理字节。现在，基本内存操作标准库函数具有 void* 参数和返回类型，以警告用户他们正在直接操作本质上无类型的内存：

```c
/* copy n bytes from s2 to s1 (like strcpy): */
void* memcpy(void* s1, const void* s2, size_t n);
```

```c
/* copy n bytes from s2 to s1 (|s1|s1+n| may overlap with |s2|s2+n|): */
void* memmove(void* s1, const void* s2, size_t n);
```

```c
/* compare n bytes from s2 to s1 (like strcmp): */
int memcmp(const void* s1, const void* s2, size_t n);
```

```c
/* find c (converted to an unsigned char) in the first n bytes of s: */
void* memchr(const void* s, int c, size_t n);

/* copy c (converted to an unsigned char)
   into each of the first n bytes that s points to: */
void* memset(void* s, int c, size_t n);
```

在 C++ 中不要使用这些函数。特别是，memset() 通常会干扰构造函数提供的保证。

## 27.5.3 示例：strcpy()

strcpy() 的定义既著名又臭名昭著，作为 C（和 C++）能够做到的简洁风格的示例：

```c
char* strcpy(char* p, const char* q)
{
    while (*p++ = *q++);
    return p;
}
```

我们留给你解释为什么这实际上将 C 风格字符串 q 复制到 p 中。后自增在 §A.5 中有描述：p++ 的值是递增前 p 的值。

## 试一试

这个 strcpy() 的实现正确吗？解释原因。

如果你无法解释原因，我们不会认为你是 C 程序员（无论你在其他语言编程方面多么熟练）。每种语言都有自己的惯用法，这是 C 语言的惯用法之一。

## 27.5.4 风格问题

我们在一个长期存在、常常激烈争论且大多无关紧要的风格问题上悄悄选了边。我们这样声明指针：

```c
char* p;       // if p is a pointer to a char
```

而不是这样：

```c
char *p;       // *p is something that you can dereference to get a char
```

空格的位置对编译器完全无关紧要，但程序员在意。我们的风格（在 C++ 中常见）强调被声明变量的类型，而另一种风格（在 C 中更常见）强调变量的用途。请注意，我们不建议在单个声明中声明多个变量：

```c
char c, *p, a[177], *f(); /* legal, but confusing */
```

这样的声明在旧代码中并不罕见。相反，使用多行，并利用额外的水平空间来添加注释和初始化器：

```c
char c = 'a'; /* termination character for input using f() */
char* p = 0; /* last char read by f() */
char a[177]; /* input buffer */
char* f(); /* read into buffer a; return pointer to first char read */
```

另外，选择有意义的名称。

## 27.6 输入/输出：stdio

C 中没有 iostreams，因此我们使用在 <stdio.h> 中定义的 C 标准 I/O，通常称为 stdio。stdio 中对应 cin 和 cout 的是 stdin 和 stdout。stdin 和 iostream 的使用可以在单个程序中混合（针对相同的 I/O 流），但我们不推荐这样做。如果你觉得需要混合使用，请在专家级教程中阅读关于 stdin 和 iostreams（尤其是 ios_base::sync_with_stdio()）的内容。另请参见 §B.11。

## 27.6.1 输出

stdio 中最流行且最有用的函数是 printf()。printf() 最基本的用法只是打印一个（C 风格）字符串：

```c
#include <stdio.h>

void f(const char* p)
{
    printf("Hello, World!\n");
    printf(p);
}
```


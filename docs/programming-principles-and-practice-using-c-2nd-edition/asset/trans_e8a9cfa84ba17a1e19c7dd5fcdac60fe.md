

更好的做法是，使用头文件：

```
/* in file x.h: */
extern int x;    /* a declaration, not a definition */

/* in file x.c: */
#include "x.h"
int x = 0;       /* the definition */

/* in file y.c: */
#include "x.h"
/* the declaration of x is in the header */
```

更好的做法是，避免使用全局变量。

### 27.3.4 C 风格的强制类型转换

在 C（和 C++）中，你可以使用这种简洁的表示法显式地将值 v 转换为类型 T：

```
(T)v
```

这种“C 风格的强制类型转换”或“旧式强制类型转换”受到拙劣程序员和粗心思考者的诟病，因为它简洁，你不需要知道如何从 v 构造出 T。另一方面，维护程序员理所当然地害怕这种强制类型转换，因为它几乎不可见，也没有留下关于作者意图的任何线索。C++ 的强制类型转换（_具名转换_ 或 _模板样式转换_；参见 §A.5.7）被引入是为了让显式类型转换容易被发现（丑陋）且具体。在 C 中，你别无选择：

```
int* p = (int*)7;   /* reinterpret bit pattern: reinterpret_cast<int*>(7) */
int x = (int)7.5;   /* truncate double: static_cast<int>(7.5) */
```

```
typedef struct S1 { /* ... */ } S1;
typedef struct S2 { /* ... */ } S2;
S2 a;
const S2 b;         /* uninitialized consts are allowed in C */

S1* p = (S1*)&a;    /* reinterpret bit pattern: reinterpret_cast<S1*>(&a) */
S2* q = (S2*)&b;    /* cast away const: const_cast<S2*>(&b) */
S1* r = (S1*)&b;    /* remove const and change type: probably a bug */
```

即使在 C 中，我们也犹豫是否要推荐使用宏（§27.8），但表达意图的一种思路是这样做：

```
#define REINTERPRET_CAST(T,v) ((T)(v))
#define CONST_CAST(T,v) ((T)(v))

S1* p = REINTERPRET_CAST (S1*,&a);
S2* q = CONST_CAST(S2*,&b);
```

这并不能提供 reinterpret_cast 和 const_cast 所做的类型检查，但它确实使这些本质上丑陋的操作变得可见，并明确了程序员的意图。

### 27.3.5 void* 的转换

在 C 中，void* 可以作为任何指针类型变量的赋值或初始化的右操作数；在 C++ 中则不行。例如：

```
void* alloc(size_t x);    /* allocate x bytes */

void f (int n)
{
    int* p = alloc(n*sizeof(int));    /* OK in C; error in C++ */
    /* ... */
}
```

在这里，alloc() 返回的 void* 会被隐式转换为 int*。在 C++ 中，我们必须将那一行重写为

```
int* p = (int*)alloc(n*sizeof(int));    /* OK in C and C++ */
```

我们使用了 C 风格的强制类型转换（§27.3.4），以便在 C 和 C++ 中都是合法的。为什么在 C++ 中 void* 到 T* 的隐式转换是非法的？因为这种转换可能是不安全的：

```
void f()
{
    char j = 0;
    char* p = &j;
    void* q = p;
    int* pp = q;    /* unsafe: legal in C, error in C++ */
    *pp = 1;    /* overwrite memory starting at &i */
}
```

在这里，我们甚至无法确定被覆盖的是哪块内存。也许是 j 和 p 的一部分？也许是用于管理 f() 调用的某些内存（它的栈帧）？无论这里被覆盖的是什么数据，调用 f() 都是坏消息。

请注意，（相反的）将 T* 转换为 void* 是完全安全的——你无法为那种情况构造像上面那样的糟糕示例——并且在 C 和 C++ 中都允许这样做。

不幸的是，隐式的 void*-to-T* 转换在 C 中很常见，并且可能是实际代码中 C/C++ 兼容性的主要问题（参见 §27.4）。

### 27.3.6 枚举

在 C 中，你可以在不进行强制类型转换的情况下，将 int 赋值给 enum。例如：

```c
enum color { red, blue, green };
int x = green;    /* OK in C and C++ */
enum color col = 7; /* OK in C; error in C++ */
```

这的一个含义是，在 C 中可以对枚举类型的变量使用自增（++）和自减（--）。这可能很方便，但确实隐藏着隐患：

```c
enum color x = blue;
++x;    /* x becomes green; error in C++ */
++x;    /* x becomes 3; error in C++ */
```

“枚举值越界”可能也是我们想要的，也可能不是。

请注意，与结构体标签一样，枚举名称有自己的命名空间，因此每次使用时都必须加上关键字 enum 作为前缀：

```c
color c2 = blue;    /* error in C: color not in scope; OK in C++ */
enum color c3 = red;    /* OK */
```

### 27.3.7 命名空间

C 中没有命名空间（C++ 中的那个含义）。那么，当你想要在大型 C 程序中避免名称冲突时该怎么办呢？通常，人们使用前缀或后缀。例如：

```c
/* Bjarne's */
typedef struct bs_string { /* ... */ } bs_string;    /* Bjarne's string */
typedef int bs_bool;    /* Bjarne's Boolean type */
```

```
/* in pete.h: */
typedef char* pete_string;          /* Pete's string */
typedef char pete_bool;           /* Pete's Boolean type */
```

这种技术非常流行，因此使用一到两个字母的前缀通常是个坏主意。

## 27.4 自由存储区

C 不提供用于处理对象的 new 和 delete 运算符。要使用自由存储区，你需要使用处理内存的函数。最重要的函数定义在“通用实用程序”标准头文件 <stdlib.h> 中：

```
void* malloc(size_t sz); /* allocate sz bytes */
void free(void* p); /* deallocate the memory pointed to by p */
void* calloc(size_t n, size_t sz); /* allocate n*sz bytes initialized to 0 */
void* realloc(void* p, size_t sz); /* reallocate the memory pointed to by p to a space of size sz */
```

typedef size_t 是一种无符号类型，也定义在 <stdlib.h> 中。

为什么 malloc() 返回 void*？因为 malloc() 不知道你想把什么类型的对象放入那块内存。初始化是你的问题。例如：

```
struct Pair {
    const char* p;
    int val;
};
struct Pair p2 = {"apple",78};
struct Pair* pp = (struct Pair*) malloc(sizeof(Pair)); /* allocate */
pp->p = "pear"; /* initialize */
pp->val = 42;
```

请注意，在 C 和 C++ 中都不能写

```
*pp = {"pear", 42}; /* error: not C or C++98 */
```

然而，在 C++ 中，我们会为 Pair 定义一个构造函数并写

```
Pair* pp = new Pair("pear", 42);
```

在 C 中（但不是 C++；参见 §27.3.4），你可以省略 malloc() 前面的强制类型转换，但我们不推荐这样做：

```cpp
int* p = malloc(sizeof(int)*n); /* avoid this */
```

省略强制类型转换很流行，因为它节省了一些敲击，并且能捕捉到在使用 malloc() 之前（非法地）忘记包含 <stdlib.h> 这种罕见错误。然而，它也可能移除一个视觉线索，即大小计算错误：

```cpp
p = malloc(sizeof(char)*m); /* probably a bug — no room for m ints */
```

不要在 C++ 程序中使用 malloc()/free()；new/delete 不需要强制类型转换，处理初始化（构造函数）和清理（析构函数），通过异常报告内存分配错误，并且速度同样快。不要 delete 由 malloc() 分配的对象，也不要 free() 由 new 分配的对象。例如：

```cpp
int* p = new int[200];
// ...
free(p); // error

X* q = (X*)malloc(n*sizeof(X));
//
delete q; // error
```

这可能有效，但不是可移植代码。此外，对于带有构造函数或析构函数的对象，混合使用 C 风格和 C++ 风格的自由存储区管理是灾难的根源。

realloc() 函数通常用于扩展缓冲区：

```cpp
int max = 1000;
int count = 0;
int c;
char* p = (char*)malloc(max);
while ((c=getchar())!=EOF) { /* read: ignore chars on eof line */
    if (count==max-1) { /* need to expand buffer */
        max += 2*max; /* double the buffer size */
        p = (char*)realloc(p,max);
        if (p==0) quit();
    }
}
p[count++] = c;
```

有关 C 输入操作的说明，参见 §27.6.2 和 §B.11.2。

realloc() 函数可能会也可能不会将旧分配移动到新分配的内存中。甚至不要考虑在由 new 分配的内存上使用 realloc()。

使用 C++ 标准库，大致等价的代码是

```
vector<char> buf;
char c;
while (cin.get(c)) buf.push_back(c);
```

请参阅论文《以新语言学习标准 C++》（参见 §27.1 中的参考文献列表），以获取关于输入和分配策略的更详细讨论。

## 27.5 C 风格字符串

在 C 中，字符串（在 C++ 文献中常称为 C 字符串或 C 风格字符串）是一个以空字符结尾的字符数组。例如：

```
char* p = "asdf";
char s[] = "asdf";
```

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1078_0.png)

在 C 中，我们不能有成员函数，不能重载函数，也不能为结构体定义运算符（如 ==）。因此，我们需要一组（非成员）函数来操作 C 风格字符串。C 和 C++ 标准库在 <string.h> 中提供了此类函数：

```
size_t strlen(const char* s); /* count the characters */
char* strcat(char* s1, const char* s2); /* copy s2 onto the end of s1 */
int strcmp(const char* s1, const char* s2); /* copy lexicographically */
char* strcpy(char* s1, const char* s2); /* copy s2 into s1 */
char* strchr(const char *s, int c); /* find c in s */
char* strstr(const char *s1, const char *s2); /* find s2 in s1 */
char* strncpy(char*, const char*, size_t n); /* strcpy, max n chars */
char* strncat(char*, const char, size_t n); /* strcat with max n chars */
int strncmp(const char*, const char*, size_t n); /* strcmp with max n chars */
```


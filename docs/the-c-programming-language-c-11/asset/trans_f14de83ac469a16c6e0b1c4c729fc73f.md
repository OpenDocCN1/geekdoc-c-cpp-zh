

为少数几种标准字符类型提供了特化：

```
using string = basic_string<char>;
using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
using wstring = basic_string<wchar_t>;
```

所有这些字符串都提供大量操作。

与容器（第31章）一样，basic_string 不打算用作基类，并提供移动语义，以便可以高效地按值返回。

### 36.3.1 string 与 C 风格字符串

假设读者已通过本书中的许多示例熟悉 string，因此我从几个示例开始，对比 string 与 C 风格字符串（§43.4）的使用，后者主要受熟悉 C 和 C 风格 C++ 的程序员欢迎。

考虑通过连接用户标识符和域名来构建电子邮件地址：

```
string address(const string& identifier, const string& domain)
{
    return identifier + '@' + domain;
}

void test1()
{
    string t = address("bs","somewhere");
    cout << t << '\n';
}
```

这很简单。现在考虑一个合理的 C 风格版本。C 风格字符串是指向以零结尾的字符数组的指针。用户控制分配并负责释放：

```
char* address(const char* identifier, const char* domain)
{
    int iden_len = strlen(identifier);
    int dom_len = strlen(domain);
    char* addr = (char*)malloc(iden_len+dom_len+2);  // I remember space for 0 and '@'
    strcpy(addr, identifier);
    addr[iden_len] = '@';
    strcpy(addr+iden_len+1, domain);
    return addr;
}

void test2()
{
    char* t = address("bs","somewhere");
    printf("%s\n", t);
    free(t);
}
```

我写对了吗？我希望如此。至少它给出了我预期的输出。像大多数经验丰富的 C 程序员一样，我第一次就写对了 C 版本（我希望），但有很多细节需要正确处理。然而，经验（即错误日志）表明情况并非总是如此。通常，这种简单的编程任务会交给相对新手，他们还不了解所有做对所需的技术。C 风格 `address()` 的实现包含大量棘手的指针操作，并且其使用要求调用者记得释放返回的内存。你更愿意维护哪段代码？

有时有人声称 C 风格字符串比 `string` 更高效。然而，对于大多数用途，`string` 进行的分配和释放比 C 风格等价物更少（因为小字符串优化和移动语义：§19.3.3, §19.3.1）。另外，`strn()` 是 log(N) 操作，而 `string::size()` 是简单的读取。在示例中，这意味着 C 风格代码遍历每个输入字符串两次，而 `string` 版本每个输入只遍历一次。这种层面的效率问题往往是错误的，但 `string` 版本具有根本优势。

C 风格字符串与 `string` 之间的根本区别在于，`string` 是一个具有常规语义的合适类型，而 C 风格字符串是一组由少数有用函数支持的约定。考虑赋值和比较：

```
void test3() {
    string s1 = "Ring";
    if (s1=="Ring") insanity();
    if (s1=="Opera") cout << "check";
    string s2 = address(s1,"Valkyrie");
    char s3[] = "Ring";
    if (strcmp(s3,"Ring")==0) insanity();
    if (strcmp(s3,"Opera")==0) cout << "check";
    char* s4 = address(s3,"Valkyrie");
    free(s4);
}
```

最后，考虑排序：

```
void test4() {
    vector<string> vs = { "Grieg", "Williams", "Bach", "Handel" };
    sort(vs.begin(),vs.end()); // assuming that I haven't defined sort(vs)
    const char* as[] = { "Grieg", "Williams", "Bach", "Handel" };
    qsort(as, size(as), sizeof(*as), (int(*)(const void*, const void*))strcmp);
}
```

C 风格字符串排序函数 `qsort()` 在 §43.7 中介绍。同样，`sort()` 与 `qsort()` 一样快（通常快得多），因此没有性能理由选择更低级、更冗长且更难维护的编程风格。

### 36.3.2 构造函数

`basic_string` 提供了令人眼花缭乱的各种构造函数：

| 构造函数 | 说明 |
|---|---|
| `basic_string<C,Tr,Al>::Constructors (§iso.21.4.2)` | |
| `x 可以是 basic_string、C 风格字符串或 initializer_list<char_type>` | |
| `basic_string s (a);` | `s 是带有分配器 a 的空字符串; explicit` |
| `basic_string s ();` | `默认构造函数: basic_string s (A{});` |
| `basic_string s (x,a);` | `s 从 x 获取字符; 使用分配器 a` |
| `basic_string s (x);` | `移动和复制构造函数: basic_string s (x, A{});` |
| `basic_string s (s2,pos,n,a);` | `s 获取字符 s2[pos:pos+n); 使用分配器 a` |
| `basic_string s (s2,pos,n);` | `basic_string s (s2,pos,n,A{});` |
| `basic_string s (s2,pos);` | `basic_string s (s2,pos,strlen(s2));` |
| `basic_string s (p,n,a);` | `从 [p:p+n) 初始化 s; p 是 C 风格字符串; 使用分配器 a` |
| `basic_string s (p,n);` | `basic_string s (p,n,A{});` |
| `basic_string s (n,c,a);` | `s 保持字符 c 的 n 个副本; 使用分配器 a` |
| `basic_string s (n,c);` | `basic_string s (n,c,A{});` |
| `basic_string s (b,e,a);` | `s 从 [b:e) 获取字符; 使用分配器 a` |
| `basic_string s (b,e);` | `basic_string s (b,e,A{});` |
| `~basic_string()` | `析构函数: 释放所有资源` |
| `s=x` | `复制: s 从 x 获取字符` |
| `s2=move(s)` | `移动: s2 从 s 获取字符; noexcept` |

最常见的变体也是最简单的：

```
string s0; // the empty string
string s1 ("As simple as that!"); // construct from C-style string
string s2 {s1}; // copy constructor
```

几乎总是隐式调用析构函数。

没有仅接受元素数量的 string 构造函数：

```
string s3 (7); // error: no string(int)
string s4 {'a'}; // error: no string(char)
string s5 (7,'a'); // OK: 7 'a's
string s6 (0); // danger: passing nullptr
```

s6 的声明显示了习惯于 C 风格字符串的程序员有时会犯的一个错误：

```
const char * p = 0; // set p to "no string"
```

不幸的是，编译器无法捕获 s6 的定义，或者持有 nullptr 的 const char* 这种更棘手的情况：

```
string s6 (0); // danger: passing nullptr
string s7 {p}; // ok or may not be OK depending on the value of p
string s8 ("OK"); // OK: pass pointer to C-style string
```

不要尝试用 nullptr 初始化 string。最好的情况是，你会得到一个棘手的运行时错误。最坏的情况是，你会得到神秘的未定义行为。

如果尝试构建一个包含比实现能处理的更多字符的 `string`，构造函数会抛出 `std::length_error`。例如：

```
string s9 (string::npos,'x'); // throw length_error
```

值 `string::npos` 表示超出 `string` 长度的位置，通常用于表示“字符串末尾”。例如：

```
string ss ("Fleetwood Mac");
string ss2 (ss,0,9);          // "Fleetwood"
string ss3 (ss,10,string::npos); // "Mac"
```

请注意，子字符串表示法是 (position,length) 而不是 [start,end)。

没有类型为 `string` 的字面量。可以使用用户定义字面量来实现这一点（§19.2.6），例如 "The Beatles"s 和 "Elgar"s。请注意 `s` 后缀。

### 36.3.3 基本操作

`basic_string` 提供比较、大小和容量控制以及访问操作。

| 表达式 | 含义 |
|---|---|
| s==s2 | s 是否等于 s2？使用 traits_type 比较字符值 |
| s==s2 | (s==s2) |
| s<s2 | s 在字典序上是否在 s2 之前？ |
| s<=s2 | s 在字典序上是否在 s2 之前或等于 s2？ |
| s>s2 | s 在字典序上是否在 s2 之后？ |
| s>=s2 | s 在字典序上是否在 s2 之后或等于 s2？ |

有关更多比较操作，请参见 §36.3.8。

`basic_string` 的大小和容量机制与 `vector`（§31.3.3）相同：

| 表达式 | 含义 |
|---|---|
| n==size() | n 是 s 中的字符数 |
| n==length() | n==size() |
| n==max_size() | n 是 s.size() 的最大可能值 |
| s.resize(n,c) | 使 s.size()==n；新增元素的值为 c |
| s.resize(n) | s.resize(n,c()) |
| s.reserve(n) | 确保 s 可以容纳 n 个字符而无需进一步分配 |
| s.reserve() | 无效：s.reserve(0) |
| s.capacity() | 可以容纳 n 个字符而无需进一步分配 |
| s.shrink_to_fit() | 使 s.capacity()==size() |
| s.clear() | 使 s 为空 |
| s.empty() | s 是否为空？ |
| s.get_allocator() | 返回 s 的分配器 |

如果 `resize()` 或 `reserve()` 会导致 `size()` 超过 `max_size()`，则会抛出 `std::length_error`。


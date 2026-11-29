

在任何情况下，不存在或较小的字段宽度都不会导致字段被截断；填充仅在指定的字段宽度超过实际宽度时才会发生。

下面是一个更详细的示例：

```
char *line_format = "#line %d \"%s\"\n";
int line = 13;
char *file_name = "C++/main.c";
printf("int %c\n", 'a');
printf(line_format, line, file_name);
```

它生成：

```
int a;
#line 13 "C++/main.c"
```

使用 printf() 是不安全的，因为它不进行类型检查。例如，下面是一种众所周知的方式，可能导致不可预测的输出、段错误或更糟的情况：

```
char *x = "q";
printf("bad input char: %s\n"); // %s should have been %c
```

然而，printf() 函数确实以 C 程序员熟悉的形式提供了很大的灵活性。

因为 C 没有像 C++ 那样的用户定义类型，所以没有为用户定义类型（如 complex、vector 或 string）定义输出格式的机制。strftime()（§43.6）的格式就是试图设计另一组格式说明符时可能陷入的扭曲局面的一个示例。

C 标准输出 stdout 对应 cout。C 标准输入 stdin 对应 cin。C 标准错误输出 stderr 对应 cerr。C 标准 I/O 与 C++ I/O 流之间的这种对应关系非常紧密，以至于 C 风格 I/O 和 I/O 流可以共享缓冲区。例如，可以混合使用 cout 和 stdout 操作来生成单个输出流（在混合 C 和 C++ 代码中并不罕见）。这种灵活性是有代价的。为了更好的性能，不要为单个流混合使用 stdio 和 iostream 操作。为确保这一点，请在第一个 I/O 操作之前调用 ios_base::sync_with_stdio(false)（§38.4.4）。

stdio 库提供了一个函数 scanf()，它是一种模仿 printf() 风格的输入操作。例如：

```
int x;
char s[buf_size];
int i = scanf("the value of x is %d and the value of s is \"%s\"", &x, s);
```

在这里，scanf() 尝试将整数读入 x，将非空白字符序列读入 s。非格式字符指定输入应包含该字符。例如：

"x 的值是 123 且 s 的值是 n"

将 123 读入 x，并将字符串后跟一个 0 读入 s。如果 scanf() 调用成功，则返回值（在上述调用中）将是分配给的参数指针的数量（示例中希望为 2）；否则为 EOF。这种指定输入的方式容易出错（例如，如果你忘记了该输入行中字符串后面的空格会怎样？）。所有传递给 scanf() 的参数都必须是指针。我强烈建议不要使用 scanf()。

如果我们不得不使用 stdio，那么输入方面可以做什么呢？一个流行的答案是“使用标准库函数 gets()”：

```
char s[buf_size];
char * p = gets(s); // read a line into s
```

调用 p=gets(s) 会将字符读入 s，直到遇到换行符或文件结束，并在写入 s 的最后一个字符后放置一个 ‘\0’。如果遇到文件结束或发生错误，p 将被设置为 nullptr；否则，它将被设置为 s。永远不要使用 gets(s) 或其近似等价物（scanf("%s",s)）。多年来，它们一直是病毒编写者的最爱：通过提供会溢出输入缓冲区（示例中的 s）的输入，程序可能会被损坏，计算机可能被攻击者控制。sprintf() 函数也可能遭遇类似的缓冲区溢出问题。C11 版本的 C 标准库提供了一整套备用的 stdio 输入函数，它们接受一个额外参数以防止溢出，例如 gets_s(n)。至于 iostream 的非格式化输入，它让用户面临确定确切遇到了哪种终止条件的问题（§38.4.1.2；例如，字符过多、终止符字符或文件结束）。

stdio 库还提供了简单实用的字符读写函数：

| | Stdio 字符函数 |
|---|---|
| x=getc(st) | 从输入流 st 读取一个字符；x 是字符的整数值，如果发生文件结束或错误，则为 EOF |
| x=putc(c,st) | 将字符 c 写入输出流 st；x 是写入的字符的整数值，如果发生错误，则为 EOF |
| x=getchar() | x=getc(stdin) |
| x=putchar(c) | x=putc(c,stdout) |
| x=ungetc(c,st) | 将 c 放回输入流 st；x 是 c 的整数值，如果发生错误，则为 EOF |

这些操作的结果是 int（不是 char，否则无法返回 EOF）。例如，这是一个典型的 C 风格输入循环：

```
int ch; // note: not "char ch!"
while ((ch=getchar())!=EOF) // do something
```

不要在流上连续执行两次 ungetc(s)。其结果是未定义的且不可移植的。

还有更多 stdio 函数；如果需要了解更多，请参阅一本好的 C 教科书（例如，“K&R”）。

## 43.4 C 风格字符串

C 风格字符串是一个以零结尾的 char 数组。这种字符串概念由定义在 <string>（或 <cstring.h>；注意：不是 <string>）和 <cstring> 中的一组函数支持。这些函数通过 char* 指针（仅读取内存的 const char* 指针，但不是 unsigned char* 指针）操作 C 风格字符串：

| 函数 | 描述 |
| :--- | :--- |
| x=strlen(s) | 计算 C 风格字符数（不包括终止符 0） |
| p=strcpy(s,s2) | 将 s2 复制到 s；[s,s+n) 和 [s2,s2+n) 不得重叠；p=s；终止符 0 被复制 |
| p=strcat(s,s2) | 将 s2 复制到 s 的末尾；p=s；终止符 0 被复制 |
| x=strcmp(s, s2) | 按字典序比较；如果 <s2，则 x 为负；如果 ==s2，则 x==0；如果 >s2，则 x 为正 |
| p=strncpy(s,s2,n) | 最多 n 个字符的 strcpy；可能无法复制终止符 0 |
| p=strncat(s,s2,n) | 最多 n 个字符的 strcat；可能无法复制终止符 0 |
| x=strncmp(s,s2,n) | 最多 n 个字符的 strcmp |
| p=strchr(s,c) | p 指向 s 中第一个 c |
| p=strrchr(s,c) | p 指向 s 中最后一个 c |
| p=strstr(s,s2) | p 指向 s 中开始于与 s2 相等的子串的第一个字符 |
| p=strpbrk(s,s2) | p 指向 s 中也在 s2 中出现的第一个字符 |

请注意，在 C++ 中，`strchr()` 和 `strstr()` 被复制以使其类型安全（它们不能像 C 等价物那样将 `const char*` 转换为 `char*`）。另请参见 §36.3.2、§36.3.3 和 §36.3.7。

| 函数 | 描述 |
| :--- | :--- |
| b 是数字的基数 [2:36] 或 0，表示使用 C 源代码风格的数字 | |
| x=atof(s) | x 是由 s 表示的 double |
| x=atoi(s) | x 是由 s 表示的 int |
| x=atol(s) | x 是由 s 表示的 long |
| x=atoll(s) | x 是由 s 表示的 long long |
| x=strtod(s,p) | x 是由 s 表示的 double |
| x=strtof(s,p) | x 是由 s 表示的 float |
| x=strtold(s,p) | x 是由 s 表示的 long double； |
| x=strtol(s,p,b) | x 是由 s 表示的 long |
| x=strtoll(s,p,b) | x 是由 s 表示的 long long |
| x=strtoul(s,p,b) | x 是由 s 表示的 unsigned long |
| x=strtoull(s,p,b) | x 是由 s 表示的 unsigned long long |

如果转换为浮点值的结果不适合目标类型，则将 errno 设置为 ERANGE（§40.3）。另请参见 §36.3.5。

## 43.5 内存

内存操作函数通过 `void*` 指针（仅读取内存的 `const void*` 指针）操作“原始内存”（未知类型）：

| 函数 | 描述 |
|---|---|
| q=memcpy(p,p2,n) | 将 n 个字节从 p2 复制到 p（类似 strcpy）；[p:p+n] 和 [p2:p2+n] 不得重叠；q=p |
| q=memmove(p,p2,n) | 将 n 个字节从 p2 复制到 p；q=p |
| x=memcmp(p,p2,n) | 比较 p2 的 n 个字节与 p 的等效 n 个字节；x<0 表示 <，x==0 表示 ==，0<x 表示 > |
| q=memchr(p,c,n) | 在 [p:p+n) 中查找 c（转换为 unsigned char）；q 指向该元素；如果未找到，q=0 |
| q=memset(p,c,n) | 将 c（转换为 unsigned char）复制到 [p:p+n) 中的每个位置；q=p |
| p=calloc(n,s) | p 指向自由存储区中初始化为 0 的 n*s 个字节；如果无法分配字节，p=nullptr |
| p=malloc(n) | p 指向自由存储区中 n 个未初始化字节；如果 s 个字节无法分配，p=nullptr |
| q=realloc(p,n) | q 指向自由存储区中的 n 个字节；p 必须是 malloc() 或 calloc() 返回的指针，或 nullptr；如果可能，重用 p 指向的空间；如果不可能，将 p 指向区域中的所有字节复制到新区域；如果 s 个字节无法分配，q=nullptr |
| free(p) | 释放 p 指向的内存；p 必须是 nullptr 或由 malloc()、calloc() 或 realloc() 返回的指针 |

请注意，malloc() 等函数不会调用构造函数，free() 不会调用析构函数。不要对带有构造函数或析构函数的类型使用这些函数。此外，memset() 永远不应用于带有构造函数的任何类型。

请注意，当从 p 开始需要更多内存时，realloc(p,n) 会重新分配（即复制）从 p 开始的存储数据。例如：

```
int max = 1024;
char * p = static_cast<char*>(malloc(max));
char * current_word = nullptr;
bool in_word = false;
int i=0;
while (cin.get(&p[i])) {
    if (isalpha(p[i])) {
        if (!in_word) {
            current_word = p;
            in_word = true;
        }
    } else
        in_word = false;
    if (++i==max)
        p = static_cast<char*>(realloc(p,max*2)); // double allocation
    // ...
}
```

我希望你发现了这个恶心的 bug：如果调用了 realloc()，current_word 可能（也可能不）指向 p 当前分配范围之外的位置。


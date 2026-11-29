

无论何种情况，不存在的或较小的字段宽度都不会导致字段被截断；只有当指定的字段宽度超过实际宽度时，才会进行填充。

下面是一个更复杂的例子：

```c
char* line_format = "#line %d \"%s\"\n";
int line = 13;
char* file_name = "C++/main.c";

printf("int a;\n");
printf(line_format,line,file_name);
```

其输出为：

```c
int a;
#line 13 "C++/main.c"
```

使用`printf()`是不安全的，因为它不进行类型检查。例如，下面是一种众所周知的方式，会导致不可预测的输出、段错误，甚至更糟的情况：

```c
char x = 'q';
printf("bad input char: %s\n", x);    // %s should have been %c
```

不过，`printf()`函数确实以一种C程序员熟悉的形式提供了极大的灵活性。

由于C语言没有像C++那样的用户自定义类型，因此没有为`complex`、`vector`或`string`等用户自定义类型定义输出格式的机制。`strftime()`的格式（§43.6）就是一个例子，说明试图设计又一套格式说明符会让你陷入怎样的扭曲困境。

C标准输出`stdout`对应于`cout`。C标准输入`stdin`对应于`cin`。C标准错误输出`stderr`对应于`cerr`。C标准I/O与C++ I/O流之间的这种对应关系非常紧密，以至于C风格的I/O和I/O流可以共享一个缓冲区。例如，可以混合使用`cout`和`stdout`操作来产生单一的输出流（这在C和C++混合代码中并不罕见）。这种灵活性是有代价的。为了获得更好的性能，不要对单个流混用`stdio`和`iostream`操作。为此，请在第一次I/O操作之前调用`ios_base::sync_with_stdio(false)`（§38.4.4）。

`stdio`库提供了一个函数`scanf()`，它是一种风格模仿`printf()`的输入操作。例如：

```c
int x;
char s[100];
int i = scanf("the value of x is %d and the value of s is %s\n",&x,s);
```

在这里，`scanf()`尝试将一个整数读入`x`，并将一串非空白字符读入`s`。非格式字符指定输入中应包含该字符。例如：

```text
the value of x is "123" and the value of s is "string \n"
```

这会将123读入`x`，将`string`后跟一个`\0`读入`s`。如果`scanf()`调用成功，结果值（上面调用中的`i`）将是已赋值的参数指针数量（在这个例子中希望是2）；否则为`EOF`。这种指定输入的方式容易出错（例如，如果你在那行输入中忘了`string`后面的空格，会发生什么？）。`scanf()`的所有参数都必须是指针。我强烈建议不要使用`scanf()`。

那么，如果我们不得不使用stdio，我们能对输入做些什么呢？一个流行的答案是“使用标准库函数`gets()`”：

```c
// very dangerous code:
char s[bufsize];
char *p = gets(s);  // Read a line into s
```

调用`p=gets(s)`会将字符读入`s`，直到遇到换行符或文件结束，并在写入`s`的最后一个字符之后放置一个`'\0'`。如果遇到文件结束或发生错误，`p`被设为`nullptr`；否则被设为`s`。永远不要使用`gets(s)`或其大致等价物（`scanf("%s",s)`）！多年来，它们一直是病毒编写者的最爱：通过提供使输入缓冲区（示例中的`s`）溢出的输入，程序可能被破坏，计算机可能被攻击者接管。`sprintf`函数也可能遭受类似的缓冲区溢出问题。C11版本的C标准库提供了一整套替代的stdio输入函数，它们接受一个额外的参数来防止溢出，例如`gets_s(p,n)`。至于`istream`的非格式化输入，那会让用户面临判断究竟遇到了哪种终止条件的问题（§38.4.1.2；例如，字符过多、终止符字符或文件结束）。

stdio库还提供了简单有用的字符读写函数：

**Stdio字符函数**

| Function | Description |
| --- | --- |
| `x=getc(st)` | 从输入流`st`读取一个字符； |
| `x=putc(c,st)` | 将字符`c`写入输出流`st`；`x`是写入字符的整数值，若发生错误则为`EOF` |
| `x=getchar()` | `x=getc(stdin)` |
| `x=putchar(c)` | `x=putc(c,stdout)` |
| `x=ungetc(c,st)` | 将`c`放回输入流`st`；`x`是`c`的整数值，若发生错误则为`EOF` |

这些操作的结果是一个`int`（而不是`char`，否则无法返回`EOF`）。例如，这是一个典型的C风格输入循环：

```c
int ch;    // note: not "char ch"
while ((ch=getchar())!=EOF) { /* do something */ }
```

不要对同一个流连续调用两次`ungetc()`。其结果未定义且不可移植。

stdio函数还有很多；如果你需要了解更多，请参阅一本好的C语言教材（例如“K&R”）。

## 43.4 C风格字符串

C风格字符串是以零结尾的`char`数组。这种字符串概念由定义在`<cstring>`（或`<string.h>`；注意：不是`<string>`）和`<cstdlib>`中的一组函数支持。这些函数通过`char*`指针操作C风格字符串（对于只读的存储使用`const char*`指针，但不是`unsigned char*`指针）：

**C风格字符串操作**

| Function | Description |
|---|---|
| `xstrlen(s)` | 统计字符数（不包括结尾的0） |
| `pstrcpy(s,s2)` | 将`s2`复制到`s`；`s`和`[s2,s2+n)`可能不重叠；`p=s`；结尾的0也被复制 |
| `pstrcat(s,s2)` | 将`s2`复制到`s`的末尾；`p=s`；结尾的0也被复制 |
| `xstrcmp(s,s2)` | 按字典序比较；若`s<s2`，则`x`为负；若`s==s2`，则`x=0`；若`s>s2`，则`x`为正 |
| `pstrncpy(s,s2,n)` | 最多`n`个字符的`strncpy`；可能无法复制结尾的0 |
| `pstrncat(s,s2,n)` | 最多`n`个字符的`strncat`；可能无法复制结尾的0 |
| `xstrncmp(s,s2,n)` | 最多`n`个字符的`strncmp` |
| `pstrchr(s,c)` | `p`指向`s`中第一个`c` |
| `pstrrchr(s,c)` | `p`指向`s`中最后一个`c` |
| `pstrstr(s,s2)` | `p`指向`s`中第一个开始与`s2`相等的子串的字符 |
| `pstrpbrk(s,s2)` | `p`指向`s`中第一个也在`s2`中出现的字符 |

注意，在C++中，`strchr()`和`strstr()`被复制了一份以使它们类型安全（它们不能像C中的等价函数那样把`const char*`变成`char*`）。另见§36.3.2、§36.3.3和§36.3.7。

**C风格字符串数值转换**

`p`指向`s`中未用于转换的第一个字符；  
`b`是数字的基数[2:36]或0，表示使用C源代码风格的数值

| Function | Description |
|---|---|
| `x=atof(s)` | `x`是`s`所表示的`double` |
| `x=atoi(s)` | `x`是`s`所表示的`int` |
| `x=atol(s)` | `x`是`s`所表示的`long` |
| `x=atoll(s)` | `x`是`s`所表示的`long long` |
| `x=strtod(s,p)` | `x`是`s`所表示的`double` |
| `x=strtof(s,p)` | `x`是`s`所表示的`float` |
| `x=strtold(s,p)` | `x`是`s`所表示的`long double` |
| `x=strtol(s,p,b)` | `x`是`s`所表示的`long` |
| `x=strtoll(s,p,b)` | `x`是`s`所表示的`long long` |
| `x=strtoul(s,p,b)` | `x`是`s`所表示的`unsigned long` |
| `x=strtoull(s,p,b)` | `x`是`s`所表示的`unsigned long long` |

如果结果无法放入目标类型，转换为浮点值时会将`errno`设为`ERANGE`（§40.3）。另见§36.3.5。

## 43.5 内存

内存操作函数通过`void*`指针操作“原始内存”（类型未知）（对于只读的存储使用`const void*`指针）：

**C风格内存操作**

| Function | Description |
|---|---|
| `q=memcpy(p,p2,n)` | 从**p2**复制**n**个字节到**p**（类似`strcpy`）；[**p:**p+n)和[**p2:**p2+n)可能不重叠；**q=p** |
| `q=memmove(p,p2,n)` | 从**p2**复制**n**个字节到**p**；**q=p** |
| `x=memcmp(p,p2,n)` | 将**p2**的**n**个字节与**p**的等价**n**个字节比较；**x<0**表示**<**，**x==0**表示**==**，**0<x**表示**>** |
| `q=memchr(p,c,n)` | 在[**p:**p+n)中查找**c**（转换为`unsigned char`）；**q**指向该元素；若未找到**c**，则**q=0** |
| `q=memset(p,c,n)` | 将**c**（转换为`unsigned char`）复制到[**p:**p+n)中的每个字节；**q=p** |
| `p=calloc(n,s)` | **p**指向自由存储区上初始化为**0**的**n*s**个字节；若无法分配这些字节，则**p=nullptr** |
| `p=malloc(n)` | **p**指向自由存储区上**n**个未初始化的字节；若无法分配这些字节，则**p=nullptr** |
| `q=realloc(p,n)` | **q**指向自由存储区上的**n**个字节；**p**必须是`malloc()`或`calloc()`返回的指针，或`nullptr`；如果可能，重用**p**所指向的空间；否则，将**p**所指向区域中的所有字节复制到一个新区域；若无法分配**n**个字节，则**q=nullptr** |
| `free(p)` | 释放**p**所指向的内存；**p**必须是`nullptr`或`malloc()`、`calloc()`或`realloc()`返回的指针 |

注意，`malloc()`等不会调用构造函数，`free()`也不会调用析构函数。不要对带有构造函数或析构函数的类型使用这些函数。此外，`memset()`绝不应被用于任何带有构造函数的类型。

注意，当从**p**开始可用的内存不足时，`realloc(p,n)`会重新分配（即复制）从**p**开始存储的数据。例如：

```cpp
int max = 1024;
char* p = static_cast<char*>(malloc(max));
char* current_word = nullptr;
bool in_word = false;
int i=0;
while (cin.get(&p[i])) {
  if (isletter(p[i])) {
    if (!in_word) {
      current_word = p;
      in_word = true;
    }
    else {
      in_word = false;
      if (++i==max)
        p = static_cast<char*>(realloc(p,max*=2)); // double allocation
      // ...
    }
  }
```

我希望你发现了这个讨厌的bug：如果调用了`realloc()`，`current_word`可能（也可能不）指向**p**当前所指向的分配之外的位置。


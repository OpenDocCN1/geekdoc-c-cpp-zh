

## 3.4.13 相关准则

| 标准 | 准则 |
| :--- | :--- |
| CERT C 安全编码标准 | PRE00-C. 优先使用内联或静态函数而非类函数宏<br>PRE06-C. 将头文件包含在包含保护中<br>PRE31-C. 避免在不安全宏的参数中产生副作用 |
| SEI CERT C++ 编码标准 | DCL51-CPP. 不要声明或定义保留标识符 |
| ISO/IEC TS 17961 | 使用为实现保留的标识符 [reserved] |
| MISRA C:2012 | 规则 21.1 (必需)<br>规则 21.2 (必需) |

## 3.4.14 参考文献

| 标准 | 参考文献 |
| :--- | :--- |
| [IEEE Std 1003.1-2013] | 第 2.2 节，“编译环境” |
| [ISO/IEC 9899:2011] | 7.1.3，“保留标识符”<br>7.31.10，“整数类型 <stdint.h>” |

## 3.5 DCL38-C. 声明灵活数组成员时使用正确的语法

灵活数组成员是一种特殊的数组类型，其中具有多个命名成员的结构体的最后一个元素具有不完整的数组类型；也就是说，数组的大小在结构体中未显式指定。这种“结构体技巧”在实践中被广泛使用，并得到多种编译器的支持。因此，声明灵活数组成员使用了多种不同的语法。对于符合标准的 C 实现，请使用 C 标准保证有效的语法。

灵活数组成员在 C 标准 6.7.2.1 第 18 段 [ISO/IEC 9899:2011] 中定义如下：

> 作为一种特殊情况，具有多个命名成员的结构体的最后一个元素可以具有不完整的数组类型；这称为灵活数组成员。在大多数情况下，灵活数组成员被忽略。特别是，结构体的大小就好像省略了灵活数组成员一样，只是可能比省略所暗示的具有更多的尾部填充。但是，当 .（或 ->）运算符的左操作数是（指向）具有灵活数组成员的结构体，且右操作数命名该成员时，其行为就好像该成员被替换为最长的数组（具有相同的元素类型），该数组不会使结构体大于正在访问的对象；数组的偏移量应保持与灵活数组成员相同，即使这与替换数组的偏移量不同。如果该数组没有元素，则其行为就好像它有一个元素，但如果尝试访问该元素或生成其后一个指针，行为是未定义的。

具有灵活数组成员的结构体可以用于生成具有定义行为的代码。但是，适用一些限制：

- 1. 不完整的数组类型 *必须* 是结构体中的最后一个元素。
- 2. 不能存在包含灵活数组成员的结构体的数组。
- 3. 包含灵活数组成员的结构体不能用作另一个结构体的成员，除非是该结构体的最后一个元素。
- 4. 结构体除灵活数组成员外，必须至少包含一个命名成员。

MEM33-C. 动态分配和复制包含灵活数组成员的结构体 描述了如何分配和复制包含灵活数组成员的结构体。

### 3.5.1 不符合规范的代码示例

在 C 标准引入灵活数组成员之前，使用以一个元素数组作为最后一个成员的结构体来实现类似功能。这个不符合规范的代码示例说明了在这种情况下 `struct flexArrayStruct` 的声明方式。

这个不符合规范的代码示例试图以一个元素数组作为最后一个成员来分配类似灵活数组的成员。在实例化结构体时，malloc() 计算的大小会被修改以考虑动态数组的实际大小。

```
#include <stdlib.h>

struct flexArrayStruct {
  int num;
  int data[1];
};

void func(size_t array_size) {
  /* Space is allocated for the struct */
  /* struct flexArrayStruct *structP */
  = (struct flexArrayStruct *)
  malloc(sizeof(struct flexArrayStruct)
         + sizeof(int) * (array_size - 1));

  if (structP == NULL) {
    /* Handle malloc failure */
  }

  structP->num = array_size;

  /*
   * Access data[] as if it had been allocated
   * as data[array_size].
   */
  for (size_t i = 0; i < array_size; ++i) {
    structP->data[i] = 1;
  }
}
```

当访问 data 数组中除第一个元素以外的任何元素时，此示例具有未定义行为。（参见 C 标准 6.5.6。）因此，编译器可以生成在访问 data 的第二个元素时不返回预期值的代码。

对于尚未实现标准 C 语法的编译器，这种方法可能是唯一的替代方案。

### 3.5.2 符合规范的解决方案

这个符合规范的解决方案使用灵活数组成员来实现动态大小的结构体：

```
#include <stdlib.h>

struct flexArrayStruct {
  int num;
  int data[];
};
void func(size_t array_size) {
	/* Space is allocated for the struct */
	struct flexArrayStruct *structP
	= (struct flexArrayStruct *)
	malloc(sizeof(struct flexArrayStruct)
	+ sizeof(int) * array_size);
	if (structP == NULL) {
	/* Handle malloc failure */
	}

	structP->num = array_size;

	/* Access data[] as if it had been allocated
	* as data[array_size].
	*/
	for (size_t i = 0; i < array_size; ++i) {
	structP->data[i] = 1;
	}
}
```

这个符合规范的解决方案允许将结构体视为其成员 data[] 声明为 data[array_size]，且符合 C 标准。

### 3.5.3 风险评估

在声明灵活数组成员时未使用正确的语法可能导致未定义行为，尽管不正确的语法在大多数实现中都能工作。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL38-C | 低 | 不太可能 | 低 | P3 | L3 |

### 3.5.4 相关准则

| CERT C 安全编码标准 | MEM33-C: 动态分配和复制包含灵活数组成员的结构体 |
| :--- | :--- |

### 3.5.5 参考文献

| [ISO/IEC 9899:2011] | 6.5.6，“加法运算符”<br>6.7.2.1，“结构和联合说明符” |
| :--- | :--- |
| [McCluskey 2001] | “C9X 中的灵活数组成员和指示符” |

## 3.6 DCL39-C. 跨越信任边界传递结构体时避免信息泄露

C 标准 6.7.2.1 讨论了结构体字段的布局。它指定非位字段成员以实现定义的方式对齐，并且结构体内部或结构体末尾可能存在填充。此外，初始化结构体的成员并不保证初始化填充字节。C 标准 6.2.6.1 第 6 段 [ISO/IEC 9899:2011] 规定：

> 当将值存储在结构体或联合类型的对象中（包括在成员对象中）时，对象表示中对应于任何填充字节的字节采用未指定的值。

此外，位字段所在的存储单元也可能有填充位。对于具有自动存储期的对象，这些填充位不采用特定值，并可能导致泄露敏感信息。

当将指向结构体的指针跨越信任边界传递到不同的受信任域时，程序员必须确保该结构体的填充字节和位字段存储单元填充位不包含敏感信息。

### 3.6.1 不符合规范的代码示例

这个不符合规范的代码示例在内核空间运行，并将数据从 `struct test` 复制到用户空间。但是，结构体内部可能使用填充字节，例如，为了确保结构体成员的正确对齐。这些填充字节可能包含敏感信息，在将数据复制到用户空间时可能会泄露这些信息。

```
#include <stddef.h>

struct test {
  int a;
  char b;
  int c;
};

/* Safely copy bytes to user space */
extern int copy_to_user(void *dest, void *src, size_t size);

void do_stuff(void *usr_buf) {
  struct test arg = {.a = 1, .b = 2, .c = 3};
  copy_to_user(usr_buf, &arg, sizeof(arg));
}
```


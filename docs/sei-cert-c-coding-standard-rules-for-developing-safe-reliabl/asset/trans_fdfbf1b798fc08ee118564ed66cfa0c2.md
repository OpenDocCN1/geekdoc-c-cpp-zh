

printf("%f ", 1.0 / va_arg(ap, double));
}
va_end(ap);
return 0;
}

## 15.6.2 符合规范的解决方案

该符合规范的解决方案包含 contains_zero()，用于获取指向 va_list 的指针。随后，它使用 va_copy 宏创建列表的副本，遍历该副本并对其进行清理。因此，print_reciprocals() 函数可以自由遍历原始 va_list。

```
#include <stdarg.h>
#include <stdio.h>

int contains_zero(size_t count, va_list *ap) {
  va_list apl;
  va_copy(apl, *ap);
  for (size_t i = 0; i < count; ++i) {
    if (va_arg(apl, double) == 0.0) {
      return 1;
    }
  }
  va_end(apl);
  return 0;
}

int print_reciprocals(size_t count, ...) {
  int status;
  va_list ap;
  va_start(ap, count);

  if (contains_zero(count, &ap)) {
    printf("%s", "0 in arguments!\n");
    status = 1;
  } else {
    for (size_t i = 0; i < count; i++) {
      printf("%f ", 1.0 / va_arg(ap, double));
    }
    printf("\n");
    status = 0;
  }

  va_end(ap);
  return status;
}
```

## 15.6.3 风险评估

使用具有不确定值的 `va_list` 读取可变参数可能会产生意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC39-C | 低 | 不太可能 | 低 | P3 | L3 |

## 15.6.4 参考文献

| 参考文献 | 描述 |
|---|---|
| [ISO/IEC 9899:2011] | 子条款 7.16，“可变参数 <stdarg.h>” |

## 15.7 MSC40-C. 不得违反约束

根据 C 标准 3.8 [ISO/IEC 9899:2011]，约束是“用于解释语言元素阐述的语法或语义限制”。尽管术语相似，运行时约束不是一种约束。

违反 C 标准约束子句中的任何 *shall* 语句都要求实现发出诊断消息，C 标准 5.1.1.3 [ISO/IEC 9899:2011] 规定

> 如果预处理翻译单元或翻译单元包含任何语法规则或约束的违反，符合要求的实现应至少生成一条诊断消息（以实现定义的方式标识），即使该行为也被明确指定为未定义或实现定义。在其他情况下，无需生成诊断消息。

C 标准在脚注中进一步说明

> 意图是实现应识别每次违反的性质，并在可能的情况下对其进行定位。当然，只要有效程序仍能被正确翻译，实现可以生成任意数量的诊断消息。它也可以成功翻译无效程序。

任何约束违反都是对本规则的违反，因为它可能导致无效程序。

### 15.7.1 不符合规范的代码示例（内联，内部链接）

C 标准 6.7.4，第 3 段 [ISO/IEC 9899:2011] 规定

> 具有外部链接的函数的内联定义不得包含具有静态或线程存储期的可修改对象的定义，也不得包含对具有内部链接的标识符的引用。

此约束背后的动机在于内联定义的语义。子条款 6.7.4 的第 7 段部分内容如下：

> 内联定义提供了外部定义的替代方案，翻译器可使用它来实现同一翻译单元中对该函数的任何调用。函数调用是使用内联定义还是外部定义未指定。

也就是说，如果函数同时具有外部定义和内联定义，实现可以自由选择调用哪个定义（函数的两次不同调用可能会调用不同的定义，一次调用外部定义，另一次调用内联定义）。因此，当这些定义引用内部链接对象或具有静态或线程存储期的可变对象时，可能会出现问题。

此不符合规范的代码示例从外部内联函数内部引用了具有文件作用域和内部链接的静态变量：

```
static int I = 12;
extern inline void func(int a) {
    int b = a * I;
    /* ... */
}
```

### 15.7.2 符合规范的解决方案（内联，内部链接）

此符合规范的解决方案省略了 static 限定符；因此，变量 I 默认具有外部链接：

```
int I = 12;
extern inline void func(int a) {
    int b = a * I;
    /* ... */
}
```

### 15.7.3 不符合规范的代码示例（内联，可修改的静态）

此不符合规范的代码示例在 extern 内联函数内定义了一个可修改的静态变量。

```
extern inline void func(void) {
    static int I = 12;
    /* Perform calculations which may modify I */
}
```

### 15.7.4 符合规范的解决方案（内联，可修改的静态）

此符合规范的解决方案从局部变量定义中删除了 static 关键字。如果对 I 的修改必须在 func() 的调用之间保留，则必须在文件作用域声明它，以便将其定义为具有外部链接。

```
extern inline void func(void) {
    int I = 12;
    /* Perform calculations which may modify I */
}
```

### 15.7.5 不符合规范的代码示例（内联，可修改的静态）

此不符合规范的代码示例包含两个翻译单元：file1.c 和 file2.c。第一个文件 file1.c 定义了一个伪随机数生成函数：

```
/* file1.c */

/* Externally linked definition of the function get_random() */
extern unsigned int get_random(void) {
  /* Initialize the seeds */
  static unsigned int m_z = 0xdeadbeef;
  static unsigned int m_w = 0xbabdecaf;

  /* Compute the next pseudorandom value and update the seeds */
  m_z = 36969 * (m_z & 65535) + (m_z >> 16);
  m_w = 18000 * (m_w & 65535) + (m_w >> 16);
  return (m_z << 16) + m_w;
}
```

最后一行的左移操作可能会回绕，但这是规则 INT30-C 的例外 INT30-C-EX3 允许的。确保无符号整数操作不会回绕。

第二个文件 file2.c 定义了该函数的内联版本，该版本引用可变静态对象——即维护伪随机数生成器状态的对象。对 get_random() 函数的单独调用可以调用不同的定义，每个定义在不同的静态对象上操作，从而导致有缺陷的伪随机数生成器。

```
/* file2.c */

/* Inline definition of get_random function */
inline unsigned int get_random(void) {
  /*
   * Initialize the seeds
   * Constraint violation: static duration storage referenced
   * in non-static inline definition
   */
  static unsigned int m_z = 0xdeadbeef;
  static unsigned int m_w = 0xbabdecaf;

  /* Compute the next pseudorandom value and update the seeds */
  m_z = 36969 * (m_z & 65535) + (m_z >> 16);
  m_w = 18000 * (m_w & 65535) + (m_w >> 16);
  return (m_z << 16) + m_w;
}

int main(void) {
  unsigned int rand_no;
  for (int ii = 0; ii < 100; ii++) {
/*
 * Get a pseudorandom number. Implementation defined whether
 * inline definition in this file or the external definition
 * in file2.c is called.
 */
 rand_no = get_random();
 /* Use rand_no... */
/* ... */
/*
 * Get another pseudorandom number. Behavior is
 * implementation defined.
 */
 rand_no = get_random();
 /* Use rand_no... */
 return 0;
}
```

### 15.7.6 符合规范的解决方案（内联，可修改的静态）

此符合规范的解决方案向 file2.c 中的内联函数定义添加了 static 修饰符，使其具有内部链接。file2.c 中对 get_random() 的所有引用现在将引用内部链接的定义。未更改的第一个文件在此不显示。

```
/* file2.c */

/* Static inline definition of get_random function */
static inline unsigned int get_random(void) {
    /*
     * Initialize the seeds.
     * No more constraint violation; the inline function is now
     * internally linked.
     */
    static unsigned int m_z = 0xdeadbeef;
    static unsigned int m_w = 0xbabdecaf;

    /* Compute the next pseudorandom value and update the seeds */
    m_z = 36969 * (m_z & 65535) + (m_z >> 16);
    m_w = 18000 * (m_w & 65535) + (m_w >> 16);

    return (m_z << 16) + m_w;
}

int main(void) {
    /* Generate pseudorandom numbers using get_random() ... */
    return 0;
}
```


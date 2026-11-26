

| Function | Successful Return | Error Return |
|---|---|---|
| strtok_s() | 指向标记首字符的指针 | NULL |
| strtol() | 转换后的值 | LONG_MAX 或 LONG_MIN，errno == ERANGE |
| strtold() | 转换后的值 | 0，或 errno == ERANGE |
| strtoll() | 转换后的值 | LLONG_MAX 或 LLONG_MIN，errno == ERANGE |
| strtoumax() | 转换后的值 | UINTMAX_MAX，errno == ERANGE |
| strtoul() | 转换后的值 | ULONG_MAX，errno == ERANGE |
| strtoull() | 转换后的值 | ULLONG_MAX，errno == ERANGE |
| strxfrm() | 转换后字符串的长度 | >= n |
| swprintf() | 非空宽字符的数量 | 负数 |
| swprintf_s() | 非空宽字符的数量 | 负数 |
| swscanf() | 转换次数（非负数） | EOF（负数） |
| swscanf_s() | 转换次数（非负数） | EOF（负数） |
| thrd_create() | thrd_success | thrd_nomem 或 thrd_error |
| thrd_detach() | thrd_success | thrd_error |
| thrd_join() | thrd_success | thrd_error |
| thrd_sleep() | 0 | 负数 |
| time() | 日历时间 | (time_t) (-1) |
| timespec_get() | 基 | 0 |
| tmpfile() | 指向流的指针 | NULL |
| tmpfile_s() | 0 | 非零 |
| tmpnam() | 非空指针 | NULL |
| tmpnam_s() | 0 | 非零 |
| tss_create() | thrd_success | thrd_error |
| tss_get() | 线程特定存储的值 | 0 |
| tss_set() | thrd_success | thrd_error |

| Function | Successful Return | Error Return |
|---|---|---|
| ungetc() | 字符被推回 | EOF⁸ |
| ungetwc() | 字符被推回 | WEOF |
| vfprintf() | 字符数（非负数） | 负数 |
| vfprintf_s() | 字符数（非负数） | 负数 |
| vfscanf() | 转换次数（非负数） | EOF（负数） |
| vfscanf_s() | 转换次数（非负数） | EOF（负数） |
| vfwprintf() | 宽字符数（非负数） | 负数 |
| vfwprintf_s() | 宽字符数（非负数） | 负数 |
| vfwscanf() | 转换次数（非负数） | EOF（负数） |
| vfwscanf_s() | 转换次数（非负数） | EOF（负数） |
| vprintf_s() | 字符数（非负数） | 负数 |
| vscanf() | 转换次数（非负数） | EOF（负数） |
| vscanf_s() | 转换次数（非负数） | EOF（负数） |
| vsnprintf() | 将要写入的字符数（非负数） | 负数 |
| vsnprintf_s() | 将要写入的字符数（非负数） | 负数 |
| vsprintf() | 非空字符数（非负数） | 负数 |
| vsprintf_s() | 非空字符数（非负数） | 负数 |

8 ungetc() 函数即使在失败时也不会设置错误指示器，因此除非已知参数不等于 EOF，否则无法可靠地检查错误。C 标准 [ISO/IEC 9899:2011] 规定“保证一个字符的推回”，因此如果在再次读取之前最多只推回一个字符，这不应该是问题。（参见 FIO34-C. 永远不要推回除读取的一个字符以外的任何内容。）

| Function | Successful Return | Error Return |
|---|---|---|
| vsscanf() | 转换次数（非负数） | EOF（负数） |
| vsscanf_s() | 转换次数（非负数） | EOF（负数） |
| vswprintf() | 非空宽字符的数量 | 负数 |
| vswprintf_s() | 非空宽字符的数量 | 负数 |
| vswscanf() | 转换次数（非负数） | EOF（负数） |
| vswscanf_s() | 转换次数（非负数） | EOF（负数） |
| vwprintf_s() | 宽字符数（非负数） | 负数 |
| vwscanf() | 转换次数（非负数） | EOF（负数） |
| vwscanf_s() | 转换次数（非负数） | EOF（负数） |
| wctomb() | 存储的字节数 | (size_t)(-1) |
| wschr() | 找到的宽字符的指针 | NULL |
| wcsftime() | 非空宽字符的数量 | 0 |
| wcspbrk() | 找到的宽字符的指针 | NULL |
| wcsrchr() | 找到的宽字符的指针 | NULL |
| wcsrtombs() | 非空字节的数量 | (size_t)(-1)，errno == EILSEQ |
| wcsrtombs_s() | 0 | 非零 |
| wcsstr() | 找到的宽字符串的指针 | NULL |
| wcstod() | 转换后的值 | 0，errno == ERANGE |
| wcstof() | 转换后的值 | 0，errno == ERANGE |
| wcstoimax() | 转换后的值 | INTMAX_MAX 或 INTMAX_MIN，errno == ERANGE |
| wcstok() | 指向标记首宽字符的指针 | NULL |

| Function | Successful Return | Error Return |
|---|---|---|
| wcstok_s() | 指向标记首宽字符的指针 | NULL |
| wcstol() | 转换后的值 | LONG_MAX 或 LONG_MIN，errno == ERANGE |
| wcstold() | 转换后的值 | 0，errno == ERANGE |
| wcstoll() | 转换后的值 | LLONG_MAX 或 LLONG_MIN，errno == ERANGE |
| wcstombs() | 非空字节的数量 | (size_t) (-1) |
| wcstombs_s() | 0 | 非零 |
| wcstoumax() | 转换后的值 | UINTMAX_MAX，errno == ERANGE |
| wcstoul() | 转换后的值 | ULONG_MAX，errno == ERANGE |
| wcstoull() | 转换后的值 | ULLONG_MAX，errno == ERANGE |
| wcsxfrm() | 转换后宽字符串的长度 | >= n |
| wctob() | 转换后的字符 | EOF |
| wctomb(), s != NULL | 存储的字节数 | -1 |
| wctomb_s(), s != NULL | 存储的字节数 | -1 |
| wctrans() | towctrans 的有效参数 | 0 |
| wctype() | iswctype 的有效参数 | 0 |
| wmemchr() | 找到的宽字符的指针 | NULL |
| wprintf_s() | 宽字符数（非负数） | 负数 |
| wscanf() | 转换次数（非负数） | EOF（负数） |
| wscanf_s() | 转换次数（非负数） | EOF（负数） |

注意：根据 FIO35-C. 当 sizeof(int) == sizeof(char) 时，使用 feof() 和 ferror() 检测文件结束和文件错误，调用者应按以下方式验证本表中函数的文件结束和文件错误：

- 1 通过调用 feof() 和 ferror()
- 2 通过调用 ferror()

## 13.3.1 不符合规范的代码示例（setlocale())

在此不符合规范的代码示例中，函数 `utf8_to_wcs()` 尝试将一系列 UTF-8 字符转换为宽字符。它首先调用 `setlocale()` 将全局区域设置设置为实现定义的 `"en_US.UTF-8"`，但不检查失败。`setlocale()` 函数会通过返回空指针来失败，例如，当区域设置未安装时。该函数也可能因其他原因失败，例如资源不足。取决于 `utf8` 指向的字符序列，后续对 `mbstowcs()` 的调用可能失败，或导致函数将意外的宽字符序列存储在提供的缓冲区 `wcs` 中。

```c
#include <locale.h>
#include <stdint.h>

int utf8_to_wcs(wchar_t *wcs, size_t n, const char *utf8,
                size_t *size) {
  if (NULL == size) {
    return -1;
  }

  setlocale(LC_CTYPE, "en_US.UTF-8");
  *size = mbstowcs(wcs, utf8, n);
  return 0;
}
```

## 13.3.2 符合规范的解决方案（setlocale())

此符合规范的解决方案会检查 `setlocale()` 返回的值，并在函数失败时避免调用 `mbstowcs()`。该函数还会注意在将控制权返回给调用者之前，将区域设置恢复为初始设置。

```c
#include <locale.h>
#include <stdint.h>

int utf8_to_wcs(wchar_t *wcs, size_t n, const char *utf8,
                size_t *size) {
  if (NULL == size) {
    return -1;
  }

  const char *save = setlocale(LC_CTYPE, "en_US.UTF-8");
  if (NULL == save) {
    return -1;
  }

  *size = mbstowcs(wcs, utf8, n);
  if (NULL == setlocale(LC_CTYPE, save)) {
    return -1;
  }
}
```

## 13.3.3 不符合规范的代码示例（calloc())

在此不符合规范的代码示例中，`temp_num`、`tmp2` 和 `num_of_records` 源自受污染的来源。因此，攻击者可以通过为 `num_of_records` 提供大值来轻易导致 `calloc()` 失败。

```c
#include <stdio.h>
#include <string.h>

enum { SIG_DESC_SIZE = 32 };

typedef struct {
  char sig_desc[SIG_DESC_SIZE];
} signal_info;

void func(size_t num_of_records, size_t temp_num,
          const char *tmp2, size_t tmp2_size_bytes) {
  signal_info *start = (signal_info *)calloc(num_of_records,
                                             sizeof(signal_info));

  if (tmp2 == NULL) {
    /* Handle error */
  } else if (temp_num > num_of_records) {
    /* Handle error */
  } else if (tmp2_size_bytes < SIG_DESC_SIZE) {
    /* Handle error */
  }

  signal_info *point = start + temp_num - 1;
  memcpy(point->sig_desc, tmp2, SIG_DESC_SIZE);
  point->sig_desc[SIG_DESC_SIZE - 1] = '\0';
  /* ... */
  free(start);
}
```

当 `calloc()` 失败时，它会返回一个被赋给 `start` 的空指针。如果 `start` 为空，攻击者可以为 `temp_num` 提供一个值，该值在按 `sizeof(signal_info)` 缩放后引用一个可写地址，控制权最终会被转移到该地址。然后可以使用 `tmp2` 引用的字符串的内容来覆盖该地址，从而导致任意代码执行漏洞。


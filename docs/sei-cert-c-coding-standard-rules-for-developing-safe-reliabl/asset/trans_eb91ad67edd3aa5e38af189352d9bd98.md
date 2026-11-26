

## 文件类型和影响

| 类型 | 效果说明 |
| :--- | :--- |
| 另一个常规文件 | `fstat()` 验证失败。 |
| FIFO | `open()` 返回 -1 并将 `errno` 设置为 `ENXIO`，或者 `open()` 成功但 `fstat()` 验证失败。 |
| 符号链接 | 如果可用 `O_NOFOLLOW`，则 `open()` 返回 -1；否则，`fstat()` 验证失败。 |
| 特殊设备 | 通常 `fstat()` 在 `st_mode` 上验证失败。如果设备仅打开（或关闭）就会产生副作用，这仍可能是一个问题。如果 `st_mode` 相等，则该设备在打开后看起来像常规文件。随后它将在 `st_dev` 和 `st_ino` 上失败 `fstat()` 验证（除非它恰好是同一文件，如 Solaris 上的 `/dev/fd/*` 可能发生，但这不构成问题。） |

要符合此规则并防止此 TOCTOU 竞争条件，`file_name` 必须引用安全目录中的文件。（参见 FIO15-C. 确保文件操作在安全目录中执行。）

## 10.2.3 不符合规范的代码示例（Windows）

此不符合规范的代码示例使用 `GetFileType()` 函数试图防止打开特殊文件：

```
#include <windows.h>

void func(const TCHAR *file_name) {
    HANDLE hFile = CreateFile(
        file_name,
        GENERIC_READ | GENERIC_WRITE, 0,
        NULL, OPEN_EXISTING,
        FILE_ATTRIBUTE_NORMAL, NULL
    );

    if (hFile == INVALID_HANDLE_VALUE) {
        /* Handle error */
    } else if (GetFileType(hFile) != FILE_TYPE_DISK) {
        /* Handle error */
        CloseHandle(hFile);
    } else {
        /* Operate on the file */
        CloseHandle(hFile);
    }
}
```

虽然诱人，但在这种情况下 Win32 `GetFileType()` 函数是危险的。如果给定的文件名标识当前正在阻塞读取请求的命名管道，则对 `GetFileType()` 的调用将阻塞直到读取请求完成。这为针对应用程序的拒绝服务攻击提供了有效的攻击向量。此外，打开文件句柄的行为可能会导致副作用，例如打开串行设备时将线路状态设置为默认电压。

## 10.2.4 符合规范的解决方案（Windows）

Microsoft 记录了一组表示设备并具有专门供设备使用的设备命名空间的保留标识符 [MSDN]。在此符合规范的解决方案中，可以使用 `isReservedName()` 函数来确定指定路径是否引用设备。必须小心避免在先使用 `isReservedName()` 函数测试路径名，然后再对该路径名进行操作时出现 TOCTOU 竞争条件。

```
#include <ctype.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

static bool isReservedName(const char *path) {
  /* This list of reserved names comes from MSDN */
  static const char *reserved[] = {
    "nul", "con", "prn", "aux", "com1", "com2", "com3",
    "com4", "com5", "com6", "com7", "com8", "com9",
    "lpt1", "lpt2", "lpt3", "lpt4", "lpt5", "lpt6",
    "lpt7", "lpt8", "lpt9"
  };
  bool ret = false;

  /*
   * First, check to see if this is a device namespace, which
   * always starts with \\\.\, because device namespaces are not
   * valid file paths.
   */
  if (!path || 0 == strncmp(path, "\\\\.\\", 4)) {
    return true;
  }

  /* Compare against the list of ancient reserved names */
  for (size_t i = 0; !ret &&
       i < sizeof(reserved) / sizeof(*reserved); ++i) {
    /*
     * Because Windows uses a case-insensitive file system, operate
     * on a lowercase version of the given filename. Note: This ignores
     * globalization issues and assumes ASCII characters.
     */
    if (0 == _strnicmp(path, reserved[i])) {
      ret = true;
    }
  }
  return ret;
}
```

## 10.2.5 风险评估

允许仅适用于常规文件的操作在设备上执行，可能会导致拒绝服务攻击或更严重的漏洞利用，具体取决于平台。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO32-C | 中等 | 不太可能 | 中等 | P4 | L3 |

## 10.2.6 相关指南

| CERT C 安全编码标准 | FIO05-C. 使用多个文件属性标识文件 |
|---|---|
| | FIO15-C. 确保文件操作在安全目录中执行 |
| | POS01-C. 处理文件时检查链接的存在 |
| | POS35-C. 在检查符号链接存在时避免竞争条件 |
| CERT Oracle Java 安全编码标准 | FIO00-J. 不要在共享目录中操作文件 |
| MITRE CWE | CWE-67, Windows 设备名称处理不当 |

## 10.2.7 参考文献

| [Garfinkel 1996] | 第 5.6 节，“设备文件” |
|---|---|
| [Howard 2002] | 第 11 章，“规范表示问题” |
| [IEEE Std 1003.1:2013] | XSH，系统接口，open |
| [MSDN] | |

## 10.3 FIO34-C. 区分从文件读取的字符与 EOF 或 WEOF

EOF 宏表示一个负值，用于指示在从文件读取数据时文件已耗尽且不再有剩余数据。EOF 是带内错误指示器的一个示例。带内错误指示器使用起来存在问题，且 ERR02-C. 避免带内错误指示器 不鼓励创建新的带内错误指示器。

字节 I/O 函数 fgetc()、getc() 和 getchar() 都从流中读取一个字符并将其作为 int 返回。（参见 STR00-C. 使用适当类型表示字符。）如果流位于文件末尾，则会设置流的文件结束指示器，函数返回 EOF。如果发生读取错误，则会设置流的错误指示器，函数返回 EOF。如果这些函数成功，它们将返回的字符强制转换为 unsigned char。

由于 EOF 为负值，它不应与任何无符号字符值匹配。然而，这仅在 int 类型宽于 char 的实现中成立。在 int 和 char 宽度相同的实现中，字符读取函数可以读取并返回一个与 EOF 具有相同位模式的有效字符。例如，如果攻击者将看起来像 EOF 的值插入文件或数据流中以更改程序行为，就可能发生这种情况。

C 标准仅要求 int 类型能够表示最大值 +32767，且 char 类型不大于 int。虽然这种情况不常见，但可能导致整数常量表达式 EOF 与有效字符无法区分；即，(int) (unsigned char) 65535 == -1。因此，未能使用 feof() 和 ferror() 检测文件结束和文件错误，可能会在 sizeof(int) == sizeof(char) 的罕见实现上错误地识别 EOF 字符。

读取宽字符时，此问题更为常见。fgetwc()、getwc() 和 getwchar() 函数返回 wint_t 类型的值。该值可以表示读取的下一个宽字符，也可以表示 WEOF，它指示宽字符流的文件结束。在大多数实现中，wchar_t 类型的宽度与 wint_t 相同，这些函数可以返回与 WEOF 无法区分的字符。

在 UTF-16 字符集中，0xFFFF 保证不是字符，这允许将 WEOF 表示为值 -1。同样，所有 UTF-32 字符在视为有符号 32 位整数时都是正数。所有广泛使用的字符集都设计有至少一个不表示字符的值。因此，要使此问题出现在宽字符或与 int 宽度相同的普通字符上，需要一个未考虑 C 编程语言而设计的自定义字符集。

C 标准的 feof() 和 ferror() 函数不受字符和整数大小相关问题的影响，应使用它们来验证易受影响的


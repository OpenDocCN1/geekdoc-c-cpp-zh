

然而，填充通常取决于目标架构，因此此对象大小可能不正确，导致元素计数不正确。

```c
#include <stdint.h>
#include <stdio.h>

struct obj {
  char c;
  long long i;
};

void func(FILE *f, struct obj *objs, size_t num_objs) {
  const size_t obj_size = 16;
  if (num_objs > (SIZE_MAX / obj_size) ||
      num_objs != fwrite(objs, obj_size, num_objs, f)) {
    /* Handle error */
  }
}
```

## 7.5.3.2 符合规范的解决方案（一个指针 + 两个整数）

此符合规范的解决方案使用 sizeof 运算符来正确提供对象大小，并使用 num_objs 来提供元素计数：

```c
#include <stdint.h>
#include <stdio.h>

struct obj {
  char c;
  long long i;
};

void func(FILE *f, struct obj *objs, size_t num_objs) {
  const size_t obj_size = sizeof *objs;
  if (num_objs > (SIZE_MAX / obj_size) ||
      num_objs != fwrite(objs, obj_size, num_objs, f)) {
    /* Handle error */
  }
}
```

## 7.5.3.3 不符合规范的代码示例（一个指针 + 两个整数）

在此不符合规范的代码示例中，函数 f() 调用 fread() 将 nitems 个类型为 wchar_t、每个大小为 size 字节的数据读入包含 BUFSIZ 个元素的数组 wbuf。然而，用于计算 nitems 值的表达式未能考虑到这样一个事实：与 char 的大小不同，wchar_t 的大小可能大于 1。因此，fread() 可能会尝试形成超出 wbuf 末尾的指针，并使用它们为数组中不存在的元素赋值。此类尝试属于未定义行为。（参见未定义行为 109。）此未定义行为的可能后果是缓冲区溢出。有关在 Common Weakness Enumeration 数据库中讨论此编程错误，请参见 CWE-121，“基于栈的缓冲区溢出”以及 CWE-805，“使用不正确长度值的缓冲区访问”。

```c
#include <stdio.h>

void f(FILE *file) {
    enum { BUFFER_SIZE = 1024 };
    wchar_t wbuf[BUFFER_SIZE];

    const size_t size = sizeof(*wbuf);
    const size_t nitems = sizeof(wbuf);

    size_t nread = fread(wbuf, size, nitems, file);
    /* ... */
}
```

## 7.5.3.4 符合规范的解决方案（一个指针 + 两个整数）

此符合规范的解决方案正确计算了 fread() 从文件中读取的最大项目数：

```c
#include <stdio.h>

void f(FILE *file) {
    enum { BUFFER_SIZE = 1024 };
    wchar_t wbuf[BUFFER_SIZE];

    const size_t size = sizeof(*wbuf);
    const size_t nitems = sizeof(wbuf) / size;

    size_t nread = fread(wbuf, size, nitems, file);
    /* ... */
}
```

## 7.5.3.5 不符合规范的代码示例（Heartbleed）

CERT 漏洞 720951 描述了 OpenSSL 1.0.1 至 1.0.1f 版本中的一个漏洞，该漏洞广为人知，称为“Heartbleed”。此漏洞允许攻击者窃取在正常情况下会受到安全套接层/传输层安全（SSL/TLS）加密保护的信息。尽管该漏洞非常严重，但 Heartbleed 是常见编程错误以及明显缺乏安全编码原则意识的结果。以下是易受攻击的代码：

```c
int dtls1_process_heartbeat(SSL *s) {
    unsigned char *p = &s->s3->rrec.data[0], *pl;
    unsigned short hbtype;
    unsigned int payload;
    unsigned int padding = 16; /* Use minimum padding */

    /* Read type and payload length first */
    hbtype = *p++;
    n2s(p, payload);
    pl = p;

    /* ... More code ... */

    if (hbtype == TLS1_HB_REQUEST) {
        unsigned char *buffer, *bp;
        int r;

        /*
         * Allocate memory for the response; size is 1 byte
         * message type, plus 2 bytes payload length, plus
         * payload, plus padding.
         */
        buffer = OPENSSL_malloc(1 + 2 + payload + padding);
        bp = buffer;

        /* Enter response type, length, and copy payload */
        *bp++ = TLS1_HB_RESPONSE;
        s2n(payload, bp);
        memcpy(bp, pl, payload);

        /* ... More code ... */
    }
    /* ... More code ... */
}
```

此代码处理来自客户端的“心跳”数据包。如 RFC 6520 所规定，当程序接收到心跳数据包时，必须将数据包的数据回显给客户端。除了数据之外，数据包还包含一个长度字段，该字段通常指示数据包数据中的字节数，但没有任何东西可以防止恶意数据包谎报其数据长度。

p 指针连同 payload 和 pl 包含来自数据包的数据。该代码分配一个足以容纳 payload 字节（带有一些开销）的缓冲区，然后将从 pl 开始的 payload 字节复制到此缓冲区并将其发送到客户端。此代码中显著缺失的是任何检查，以验证从心跳数据包中提取的 payload 整数变量是否与数据包数据的大小相符。由于客户端可以指定任意的 payload 值，攻击者可能导致服务器读取并返回数据包数据末尾之外的内存内容，这违反了 INT04-C。强制对来自受污染源的整数值施加限制。随后的 memcpy() 调用可以复制数据包数据末尾和数据包本身之外的内存内容，可能将敏感数据暴露给攻击者。此 memcpy() 调用违反了 cbe9277d45b4。ARR38-C 的一个版本也出现在 ISO/IEC TS 17961:2013，“由库函数形成无效指针 [libptr]”中。此规则将要求符合规范的分析器诊断 Heartbleed 漏洞。

## 7.5.3.6 符合规范的解决方案（Heartbleed）

OpenSSL 1.0.1g 版本包含以下补丁，该补丁保证 payload 在有效范围内。该范围由输入记录的大小限制。

```c
int dtls1_process_heartbeat(SSL *s) {
  unsigned char *p = &s->s3->rrec.data[0], *pl;
  unsigned short hbtype;
  unsigned int payload;
  unsigned int padding = 16; /* Use minimum padding */

  /* ... More code ... */

  /* Read type and payload length first */
  if (1 + 2 + 16 > s->s3->rrec.length)
    return 0; /* Silently discard */
  hbtype = *p++;
  n2s(p, payload);
  if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0; /* Silently discard per RFC 6520 */
  pl = p;

  /* ... More code ... */

  if (hbtype == TLS1_HB_REQUEST) {
    unsigned char *buffer, *bp;
    int r;

    /*
     * Allocate memory for the response; size is 1 byte
     * message type, plus 2 bytes payload length, plus
     * payload, plus padding.
     */
    buffer = OPENSSL_malloc(1 + 2 + payload + padding);
    bp = buffer;

    /* Enter response type, length, and copy payload */
    *bp++ = TLS1_HB_RESPONSE;
    s2n(payload, bp);
    memcpy(bp, pl, payload);
    /* ... More code ... */
  }
}
```

## 7.5.4 风险评估

取决于调用的库函数，攻击者可能能够使用堆或栈溢出漏洞来运行任意代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ARR38-C | 高 | 可能 | 中等 | P18 | L1 |

## 7.5.5 相关指南

| C 安全编码标准 | API00-C. 函数应验证其参数 ARR01-C. 获取数组大小时不要对指针应用 sizeof 运算符 INT30-C. 确保无符号整数操作不会回绕 |
|---|---|
| ISO/IEC TS 17961:2013 | 由库函数形成无效指针 [libptr] |
| ISO/IEC TR 24772:2013 | 缓冲区边界违规（缓冲区溢出）[HCB] 未经检查的数组复制 [XYW] |
| MITRE CWE | CWE-119，内存缓冲区边界内操作限制不当 CWE-121，基于栈的缓冲区溢出 CWE-123，写什么到哪里条件 CWE-125，越界读取 CWE-805，使用不正确长度值的缓冲区访问 |

## 7.5.6 参考文献

| [Cassidy 2014] | 存在主义类型危机：OpenSSL Heartbleed 漏洞诊断 |
|---|---|
| [IETF: RFC 6520] | |
| [ISO/IEC TS 17961:2013] | |
| [VU#720951] | |


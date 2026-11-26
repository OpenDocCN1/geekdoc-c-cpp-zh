

输入的字符数超过了目标缓冲区的长度。

替换 gets() 函数的第二种方案是在严格符合 C99 标准的应用程序中使用 getchar() 函数。getchar() 函数返回 stdin 指向的输入流中的下一个字符。如果流位于文件末尾，则设置流的 EOF 指示符，并且 getchar() 返回 EOF。如果发生读取错误，则设置流的错误指示符，并且 getchar() 返回 EOF。示例 2.10 中的程序片段使用 getchar() 函数从 stdin 读取一行文本。

### 示例 2.10. 使用 getchar() 从 stdin 读取

单击此处查看代码图像

```
01 char buf[BUFSIZ];
02 int ch;
03 int index = 0;
04 int chars_read = 0;
05
06 while (((ch = getchar()) != '\n')
07     && !feof(stdin)
08     && !ferror(stdin))
09 {
10     if (index < BUFSIZ-1) {
11         buf[index++] = (unsigned char)ch;
12     }
13
14     chars_read++;
15 } /* end while */
16 buf[index] = '\0'; /* null-terminate */
17 if (feof(stdin)) {
18     /* handle EOF */
19 }
20 if (ferror(stdin)) {
21     /* handle error */
22 }
23 if (chars_read > index) {
24     /* handle truncation */
25 }
```

如果循环结束时 feof(stdin) != 0，则循环已读取到文件末尾而未遇到换行符。如果循环结束时 ferror(stdin) != 0，则在循环遇到换行符之前发生了读取错误。如果循环结束时 chars_read > index，则输入字符串已被截断。CERT C 安全编码标准 [Seacord 2008] 中的 "FIO34-C. 使用 int 捕获字符 IO 函数的返回值" 也适用于此解决方案。

使用 getchar() 函数读取一行仍然可能导致缓冲区溢出，如果对缓冲区的写入没有正确限制。

一次读取一个字符在控制行为方面提供了更大的灵活性，且无需额外的性能开销。while 循环的以下测试通常就足够了：

```
while (( ch = getchar()) != '\n' && ch != EOF )
```

请参阅 CERT C 安全编码标准 [Seacord 2008] 中的 "FIO35-C. 当 sizeof(int) == sizeof(char) 时，使用 feof() 和 ferror() 检测文件末尾和文件错误"，以了解必须改用 feof() 和 ferror() 的情况。

## C11 附录 K 边界检查接口：gets_s()

C11 的 gets_s() 函数是 gets() 函数的兼容但更安全的版本。gets_s() 函数比 fgets() 更接近 gets() 函数的替代品，因为它仅从 stdin 指向的流中读取且不保留换行符。gets_s() 函数接受一个额外的参数 rsize_t，用于指定要输入的最大字符数。如果该参数等于零或大于 RSIZE_MAX，或者目标字符数组的指针为 NULL，则会发生错误条件。如果发生错误条件，则不执行任何输入且字符数组不被修改。否则，gets_s() 函数最多读取比指定数量少一个字符，并且在数组中读取的最后一个字符后立即写入一个空字符。示例 2.11 中显示的程序片段使用 gets_s() 函数从 stdin 读取一行文本。

### 示例 2.11. 使用 gets_s() 从 stdin 读取

单击此处查看代码图像

```
1 char buf[BUFSIZ];
2
3 if (gets_s(buf, sizeof(buf)) == NULL) {
4 /* handle error */
5 }
```

如果成功，`gets_s()` 函数返回指向字符数组的指针。如果函数参数无效、遇到文件末尾且未向数组中读取任何字符，或操作期间发生读取错误，则返回空指针。

`gets_s()` 函数仅在读取完整行（即读取换行符）时才成功。如果无法读取完整行，则函数返回 NULL，将缓冲区设置为空字符串，并将输入流清除到下一个换行符。

如果指定的输入字符数超过目标缓冲区的长度，`gets_s()` 函数仍然可能导致缓冲区溢出。

如前所述，`fgets()` 函数允许编写良好的程序安全地处理太长而无法存储在结果数组中的输入行。通常，这要求 `fgets()` 的调用者注意结果数组中是否存在换行符。对可能过长的输入行使用 `gets_s()` 需要重写其运行时约束处理程序（并在完成时将其重置为默认值）。考虑使用 `fgets()`（以及基于换行符的任何所需处理）来代替 `gets_s()`。

## 动态分配函数

ISO/IEC TR 24731-2 描述了源自 POSIX 的 `getline()` 函数。`getline()` 函数的行为与 `fgets()` 类似，但提供了几个额外功能。首先，如果输入行太长，该函数不会截断输入，而是使用 `realloc()` 调整缓冲区大小。其次，如果成功，它返回读取的字符数，这有助于确定输入在换行符之前是否包含任何空字符。`getline()` 函数仅适用于使用 `malloc()` 分配的缓冲区。如果传递空指针，`getline()` 会分配足够大的缓冲区来容纳输入。因此，用户必须稍后显式 `free()` 缓冲区。`getline()` 函数等效于 `getdelim()` 函数（也在 ISO/IEC TR 24731-2 中定义），其分隔符字符等于换行符。示例 2.12 中显示的程序片段使用 `getline()` 函数从 `stdin` 读取一行文本。

### 示例 2.12. 使用 getline() 从 stdin 读取

单击此处查看代码图像

```
01 int ch;
02 char *p;
03 size_t buffer_size = 10;
04 char *buffer = malloc(buffer_size);
05 size_t size;
06
07 if ((size = getline(&buffer, &buffer_size, stdin)) == -1) {
08 /* handle error */
09 } else {
10 p = strchr(buffer, '\n');
11 if (p) {
12 *p = '\0';
13 } else {
14 /* newline not found, flush stdin to end of line */
15 while ((ch = getchar()) != '\n')
16 if (feof(stdin))
17 fflush(stdin)
18 }
19 }
20
21 }
22 /* ... work with buffer ... */
23
24 free(buffer);
```

`getline()` 函数返回写入缓冲区的字符数，包括在文件末尾之前遇到的换行符。如果发生读取错误，则设置流的错误指示符，并且 `getline()` 返回 -1。因此，该函数的设计违反了 *CERT C 安全编码标准* [Seacord 2008] 中的 "ERR02-C. 避免带内错误指示"，这从使用专门用于提供带内错误指示的 `ssize_t` 类型中可见一斑。

请注意，此代码也不检查 `malloc()` 是否成功。但是，如果 `malloc()` 失败，它将返回 `NULL`，该值会被传递给 `getline()`，而 `getline()` 会随即分配自己的缓冲区。

表 2.4 总结了本节中描述的 `gets()` 的一些替代函数。所有这些函数都可以安全使用。

| | 标准/TR | 保留换行符 | 动态分配内存 |
|---|---|---|---|
| fgets() | C99 | 是 | 否 |
| getline() | TR 24731-2 | 是 | 是 |
| gets_s() | C11 | 否 | 否 |

## strcpy() 和 strcat()

`strcpy()` 和 `strcat()` 函数是缓冲区溢出的常见来源，因为它们不允许调用者指定目标数组的大小，并且许多预防策略都推荐这些函数的更安全变体。

### C99

并非所有 `strcpy()` 的使用都有缺陷。例如，通常可以动态分配所需空间，如示例 2.13 所示。

### 示例 2.13. 动态分配所需空间

单击此处查看代码图像

```
dest = (char *)malloc(strlen(source) + 1);
if (dest)
    strcpy(dest, source);
else
    /* handle error */
...
```

为了使此代码安全，源字符串必须经过完全验证 [Wheeler 2004]，例如，以确保字符串不过长。在某些情况下，很明显不存在写入数组边界之外的潜在可能性。因此，替换或以其他方式保护每个 `strcpy()` 调用可能不具成本效益。在其他情况下，用更安全的替代函数调用替换 `strcpy()` 函数可能仍然可取，以消除编译器或分析工具生成的诊断消息。

C 标准 `strncpy()` 函数经常被推荐作为 `strcpy()` 函数的替代品。不幸的是，`strncpy()` 容易出现空终止错误和其他问题，因此不被视为 `strcpy()` 的安全替代品。

### OpenBSD

`strlcpy()` 和 `strlcat()` 函数首次出现在 OpenBSD 2.4 中。这些函数以比相应的 C 标准函数更不容易出错的方式复制和连接字符串。这些函数的原型如下：

单击此处查看代码图像

```
size_t strlcpy(char *dst, const char *src, size_t size);
size_t strlcat(char *dst, const char *src, size_t size);
```

`strlcpy()` 函数将以空字符结尾的字符串从 `src` 复制到 `dst`（最多 `size` 个字符）。`strlcat()` 函数将以空字符结尾的字符串 `src` 追加到 `dst` 的末尾（但目标中最多包含 `size` 个字符）。

为了帮助防止写入数组边界之外，`strlcpy()` 和 `strlcat()` 函数将目标字符串的完整大小作为 size 参数接受。

两个函数都保证对于所有非零长度缓冲区，目标字符串均以空字符结尾。

`strlcpy()` 和 `strlcat()` 函数返回它们尝试创建的字符串的总长度。对于 `strlcpy()`，这只是




int isupper(int c)
大写字母

int isxdigit(int c)
十六进制数字

int tolower(int c)
将 c 转换为小写

int toupper(int c)
将 c 转换为大写

## <stdio>

### FILE *fopen(char *filename, char *mode)
打开指定文件并返回文件流，如果尝试失败则返回 NULL。mode 的合法值包括：

| 模式 | 说明 |
|------|------|
| "r" | 以只读方式打开文本文件。 |
| "w" | 以写入方式打开文本文件，若存在则丢弃之前的内容 |
| "a" | 追加；打开或创建文件以在文件末尾进行写入 |
| "r+" | 以读写方式打开文本文件（更新） |
| "w+" | 创建文件以供更新，若存在则丢弃之前的内容 |
| "a+" | 追加；打开或创建文本文件以供更新，在文件末尾写入 |

添加 "b" 以使用二进制模式。

### FILE *freopen(char *filename, char *mode, FILE *stream)
以指定模式打开文件并将流与其关联。返回 stream，如果发生错误则返回 NULL。通常与 stdin、stdout 或 stderr 关联。

### int fflush(FILE *stream)
对于输出流文件，它会将任何缓冲的未写入数据写出；对于输入流，效果未定义。

### int fclose(FILE *stream)
刷新流中的任何未写入数据，丢弃任何未写入的缓冲输入并关闭流。如果发生任何错误则返回 EOF，否则返回零。

### int remove(char *filename)
删除（移除）指定文件。如果尝试失败则返回非零值。

### int rename(char *oldname, char *newname)
更改文件名。如果尝试失败则返回非零值。

### FILE *tmpfile(void)
创建模式为 "wb+" 的临时文件，该文件在关闭或程序终止时会自动删除。

### int fprintf(FILE *stream, char *format, ...)
在 format 的控制下将输出转换并写入 stream。返回值为写入的字符数，如果发生错误则为负值。

### int printf(char *format, ...)
等效于 fprintf(stdout, ...)。

### int sprintf(char *s, char *format, ...)
与 printf 相同，只是输出写入字符串 s。

### int fscanf(FILE *stream, char *format, ...)
在 format 的控制下从 stream 转换并读取数据。返回读取的项目数，在文件末尾或出错时返回 EOF。

### int scanf(char *format, ...)
等效于 fscanf(stdin, ...)。

### int sscanf(char *s, char *format, ...)
与 scanf() 相同，只是输入从字符串 s 读取。

### int fgetc(FILE *stream)
以整数形式返回 stream 的下一个字符，如果文件结束或发生错误则返回 EOF。

### char *fgets(char *s, int n, FILE *stream)
最多将接下来的 n-1 个字符读入字符串 s，遇到换行符时停止。如果文件结束或发生错误则返回 s 或 NULL。

### int fputc(int c, FILE *stream)
将字符 c（转换为 unsigned char）写入 stream。返回写入的字符，如果发生错误则返回 EOF。

### int fputs(char *s, FILE *stream)
写入字符串 s（后跟 \n）。出错时返回 EOF，否则返回非负值。

### int getchar(void)
等效于 fgetc(stdin)。

### char *gets(char *s)
将下一行输入读入字符串 s，并将终止符 \n 替换为 \0。如果文件结束或发生错误则返回 s 或 NULL。

### int putchar(int c)
等效于 fputc(c, stdout)。

### int puts(char *s)
将字符串 s 和一个 \n 写入 stdout。如果出错则返回 EOF，否则返回非负值。

### int ungetc(int c, FILE *stream)
将 c 推回 stream，它将作为下一个读取的字符返回。返回推回的字符，如果发生错误则返回 EOF。

### size_t fread(void *ptr, size_t size, size_t nobj, FILE *stream)
从 stream 读取最多 nobj 个大小为 size 的对象到数组 ptr。返回读取的对象数。必须使用 feof() 和 ferror() 来确定状态。

### size_t fwrite(void *ptr, size_t size, size_t nobj, FILE *stream)
从数组 ptr 写入 nobj 个大小为 size 的对象到 stream。返回写入的对象数，出错时小于 nobj。

### int fseek(FILE *stream, long offset, int origin)
设置 stream 的文件位置；随后的读取或写入将从新位置开始访问数据。参数 origin 可以是 SEEK_SET（开头）、SEEK_CUR（当前位置）或 SEEK_END（文件末尾）。出错时返回非零值。

### long ftell(FILE *stream)
返回 stream 的当前文件位置，出错时返回 -1L。

### void rewind(FILE *stream)
等效于 fseek(stream, 0L, SEEK_SET)。

### void clearerr(FILE *stream)
清除 stream 的文件结束和错误指示器。

### int feof(FILE *stream)
如果 stream 的文件结束指示器被设置，则返回非零值。

### int ferror(FILE *stream)
如果 stream 的错误指示器被设置，则返回非零值。

## <stdlib>

### double atof(char *str)
将字符串参数 str 转换为 double。

### int atoi(char *str)
将字符串参数 str 转换为整数。

### long atol(char *str)
将字符串参数 str 转换为 long。

### int rand(void)
返回 0 到 RAND_MAX 范围内的伪随机整数，RAND_MAX 至少为 32767。

### void srand(unsigned int s)
使用 s 作为新伪随机数序列的种子。初始种子为 1。

### void *calloc(size_t nobjs, size_t s)
返回指向 nobjs 个对象（每个大小为 s）的数组空间的指针，如果请求无法满足则返回 NULL。

### void *malloc(size_t s)
返回指向大小为 s 的对象空间的指针，如果请求无法满足则返回 NULL。该空间未初始化。

### void *realloc(void *p, size_t s)
将指针 p 指向的对象大小更改为 s。返回指向新空间的指针，如果请求无法满足则返回 NULL。

### void free(void *p)
释放 p 指向的空间。如果 p 为 NULL 则不执行任何操作。参数 p 必须是之前由 calloc()、malloc() 或 realloc() 分配的空间的指针。

### void abort(void)
导致程序异常终止。

### void exit(int status)
导致程序正常终止。参数 status 返回给操作环境。

### int system(char *str)
将字符串 str 传递给操作系统执行。返回值取决于实现。

### char *getenv(char *name)
返回与 name 关联的环境字符串，如果不存在该字符串则返回 NULL。

### void qsort(void *base, size_t n, size_t s, int (*cmp)(void *, void *))
将大小为 s 的对象数组 base[0] ... base[n-1] 按升序排序。它使用比较函数 cmp。

### int abs(int n)
返回整数参数 n 的绝对值。

006.6633 R441

Retzlaff, Donald Alan，
C 语言程序设计
导论 /
中央非小说类
07/16

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_171_0.png)

## C 语言程序设计导论

Donald Retzlaff

Kendall Hunt 出版公司



[ISO/IEC/IEEE 9945:2009]:
当以 O_RDONLY 或 O_WRONLY 打开 FIFO 时：
如果设置了 O_NONBLOCK，以只读方式打开的 open() 将不延迟地返回。以只写方式打开的 open() 如果当前没有进程将文件打开为读取，则返回错误。
如果 O_NONBLOCK 未设置，以只读方式打开的 open() 将阻塞调用线程，直到有线程将文件打开为写入。以只写方式打开的 open() 将阻塞调用线程，直到有线程将文件打开为读取。
当打开支持非阻塞打开的块特殊文件或字符特殊文件时：
如果设置了 O_NONBLOCK，open() 函数将在不阻塞等待设备就绪或可用的情况下返回。设备的后续行为取决于特定设备。
如果 O_NONBLOCK 未设置，open() 函数将阻塞调用线程，直到设备就绪或可用后再返回。
否则，O_NONBLOCK 的行为未指定。

文件打开后，程序员可以使用 POSIX lstat() 和 fstat() 函数获取关于命名文件的信息，并使用 S_ISREG() 宏判断文件是否为普通文件。
由于 O_NONBLOCK 对后续 read() 或 write() 调用的行为未指定，因此建议在确定所涉文件不是特殊设备后禁用该标志，如示例 8.9 所示。

### 示例 8.9. 防止对设备文件进行操作

单击此处查看代码图像

```
#ifdef O_NOFOLLOW
#define OPEN_FLAGS O_NOFOLLOW | O_NONBLOCK
#else
#define OPEN_FLAGS O_NONBLOCK
#endif
/* ... */

struct stat orig_st;
struct stat open_st;
int fd;
int flags;
char *file_name;

if ((lstat(file_name, &orig_st) != 0)
|| (!S_ISREG(orig_st.st_mode))) {
/* handle error */
}

fd = open(file_name, OPEN_FLAGS | O_WRONLY);
if (fd == -1) {
/* handle error */
}

if (fstat(fd, &open_st) != 0) {
/* handle error */
}

if ((orig_st.st_mode != open_st.st_mode) ||
(orig_st.st_ino != open_st.st_ino) ||
(orig_st.st_dev != open_st.st_dev)) {
/* file was tampered with */

/* Optional: drop the O_NONBLOCK now that
* we are sure this is a regular file
*/
if ((flags = fcntl(fd, F_GETFL)) == -1) {
/* handle error */
}

if (fcntl(fd, F_SETFL, flags & ~O_NONBLOCK) != 0) {
/* handle error */
}

/* operate on file */
```

最初的 stat() 和 O_NONBLOCK 都是必需的。舍弃 stat() 而仅依赖 O_NONBLOCK 是不够的，因为

- 1. POSIX 规定，带有 O_NONBLOCK 的 open() 不会为“支持非阻塞打开”的设备阻塞。这留下了可能存在不支持非阻塞打开的设备的可能性，即使使用 O_NONBLOCK 调用，open() 也会阻塞。

- 2. 仅打开某些设备可能会导致某些事情发生。

- 3. Solaris 在 /dev/fd 目录中有设备文件，打开时会复制一个打开的文件描述符（如同 dup() 所做）。例如，open("/dev/fd/3", O_WRONLY) 等效于 dup(3)。对新 fd 执行 fstat() 报告的是复制的 fd 上打开的文件的文件类型，而不是 /dev/fd/3 文件的文件类型。假设应用程序在 fd 3 上打开了数据库，然后打开并写入输出文件。如果未执行初始 stat() 并且应用程序被诱导使用 /dev/fd/3（或任何具有相同主设备号和次设备号的设备文件）作为输出文件的名称，则 fstat() 将报告该文件是普通文件，输出将被写入数据库，从而损坏它。

对于 Windows 系统，可以使用 GetFileType() 函数判断文件是否为磁盘文件，如示例 8.10 所示。

### 示例 8.10. 在 Windows 中使用 GetFileType()

![](img/306ff08bf9633cc820247ee762b7c9da_272_0.png)

```
01 HANDLE hFile = CreateFile(
02     pFullPathName, 0, 0, NULL, OPEN_EXISTING, 0, NULL
03 );
04 if (hFile == INVALID_HANDLE_VALUE) {
05     /* handle error */
06 }
07 else {
08     if (GetFileType(hFile) != FILE_TYPE_DISK) {
09         /* handle error */
10     }
11     /* operate on file */
12 }
```

### 文件属性

除了文件名之外，文件通常还可以通过其他属性来识别，例如，通过比较文件所有权或创建时间。关于已创建并关闭的文件的信息可以存储，然后在重新打开文件时用于验证文件的身份。比较文件的多个属性可以增加重新打开的文件与先前操作过的文件是同一文件的可能性。

可以使用 POSIX stat() 函数获取关于文件的信息。在以下示例中，对 stat() 的调用后，st 结构包含关于文件“good.txt”的信息：

![](img/306ff08bf9633cc820247ee762b7c9da_272_1.png)

```
1 struct stat st;
2 if (stat("good.txt", &st) == -1) {
3     /* handle error */
4 }
```

fstat() 函数的工作方式与 stat() 类似，但接受一个文件描述符。可以使用 fstat() 收集关于已打开文件的信息。lstat() 函数的工作方式与 stat() 类似，但如果文件是符号链接，lstat() 报告链接本身，而 stat() 报告链接目标文件。stat()、fstat() 和 lstat() 函数在成功时均返回 0，发生错误时返回 -1。

stat() 返回的结构至少包括以下成员：

| dev_t | st_dev; | 包含文件的设备 ID |
| --- | --- | --- |
| ino_t | st_ino; | I 节点编号 |
| mode_t | st_mode; | 保护模式 |
| nlink_t | st_nlink; | 硬链接数量 |
| uid_t | st_uid; | 所有者用户 ID |
| gid_t | st_gid; | 所有者组 ID |
| dev_t | st_rdev; | 设备 ID（如果是特殊文件） |
| off_t | st_size; | 总大小，以字节为单位 |
| blksize_t | st_blksize; | 文件系统 I/O 的块大小 |
| blkcnt_t | st_blocks; | 已分配的块数量 |
| time_t | st_atime; | 上次访问时间 |
| time_t | st_mtime; | 上次修改时间 |
| time_t | st_ctime; | 上次状态更改时间 |

结构成员 st_mode、st_ino、st_dev、st_uid、st_gid、st_atime、st_mtime 在 POSIX 兼容系统的所有文件类型上都应具有有意义的值。st_ino 字段包含文件序列号。st_dev 字段标识包含文件的设备。合起来，st_ino 和 st_dev 唯一标识文件。但是，st_dev 值在重启或系统崩溃后不一定保持一致，因此如果在尝试重新打开文件之前可能发生系统崩溃或重启，则可能无法使用此字段进行文件标识。

如示例 8.11 所示，fstat() 函数还可以用于将 st_uid 和 st_gid 与通过 getuid() 和 getgid() 函数获得的真实用户信息进行比较。

### 示例 8.11. 限制对真实用户拥有的文件的访问

单击此处查看代码图像

```
01 struct stat st;
02 char *file_name;
03
04 /* initialize file_name */
05
06 int fd = open(file_name, O_RDONLY);
07 if (fd == -1)
08     /* handle error */
09 }
10
11 if ((fstat(fd, &st) == -1) ||
12     (st.st_uid != getuid()) ||
13     (st.st_gid != getgid())) {
14     /* file does not belong to user */
15 }
16
17 /*... read from file ...*/
18
19 close(fd);
20 fd = -1;
```

通过将文件所有者的用户 ID 和组 ID 与进程的真实用户 ID 和组 ID 进行匹配，该程序限制对程序真实用户拥有的文件的访问。此解决方案可以验证文件所有者是程序期望的那个，从而减少攻击者将配置文件替换为恶意文件等机会。

有关此问题和其他解决方案的更多信息，请参阅《CERT C 安全编码标准》[Seacord 2008]。“FIO05-C. 使用多个文件属性标识文件。”

如果应用程序将其文件保存在安全目录中，其中只有文件所有者（以及可能的系统管理员）可以访问，则文件标识问题不那么严重。

## 8.5. 竞争条件

竞争条件可能源于受信任或不受信任的控制流。受信任的控制流包括紧密耦合的线程

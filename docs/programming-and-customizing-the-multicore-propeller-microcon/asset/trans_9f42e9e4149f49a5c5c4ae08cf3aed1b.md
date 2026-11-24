

| 字节 1 | | 字节 2-5 | | 字节 6 |
|---|---|---|---|---|
| 命令 ID (8 位) | MSB | 32 位地址 (大端格式) | LSB | CRC (8 位) |
| | | | | 初始设置后不使用 CRC。 |

### 图 9-9 SPI 模式下 SD 卡命令格式。

它们长六个字节，由以下部分组成：

- 字节 1：8 位命令 ID
- 字节 2、3、4、5：32 位地址
- 字节 6：8 位 CRC 校验和

32 位地址必须采用 _大端字节序_ 格式——即从高字节到低字节。这与 Intel 格式（小端字节序）相反。因此，如果要以大端字节序发送 $FF_AA_00_11，则先发送 $FF，接着是 $AA、$00，最后是 $11 以完成地址。当然，对于特定命令，地址字可能并不重要；如果不重要，请始终将其设为 $00_00_00_00。最后，_CRC 校验字节_（CRC 代表循环冗余检验）是发送方（即你）根据字节 1 到 5 必须计算出的一个字节。SD 卡在接收到字节 1 到 5 后，会将你发送的 CRC 与其自行计算的 CRC 进行比较；如果两者不相同，SD 卡将返回错误。另外，当 SD 卡接收到命令时，它会随响应一起发回一个 CRC。如果你愿意，可以自行检查该 CRC。在向 SD 卡发送六字节命令后，它始终会返回一个一字节响应。这些响应代码在不同情况下含义不同，但通常用于捕获错误。图 9-10 显示了响应代码的位编码。

## CRC 计算

当 SD 卡处于 SPI 模式时，不需要 CRC 字节；因此，CRC 字节可以是任意值。但是，在 SD 卡进入 SPI 模式之前，它确实要求 CRC 正确。如果你有兴趣了解 CRC 字节的计算方法，请参阅此链接：

http://en.wikipedia.org/wiki/Cyclic_redundancy_check

**注意：** SD 和 MMC 卡使用 CRC-7 方法。

接下来的问题是，SD 卡支持哪些命令？表 9-3 列出了 SD SPI 模式的完整命令集。

## SD 卡响应格式

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| 0 | | | | | | | |

- 位 0：空闲状态
- 位 1：擦除复位
- 位 2：非法命令
- 位 3：命令 CRC 错误
- 位 4：擦除序列错误
- 位 5：地址错误
- 位 6：参数错误

### 图 9-10 响应代码二进制位编码格式。

请注意 CMD0。这条命令非常重要，实际上是我们需要向 SD 卡发送的第一条命令。这条命令指示 SD 卡切换到 SPI 模式。因此，我们将先发送这条命令，之后 SD 卡应返回响应字节 $01 以表示成功。这就引出了表 9-4，其中简要列出了必须支持的 SD SPI 命令及其相应的响应字节。

## 记录到 SD 卡

通过使用 SD SPI 命令，处理器可以一次一个扇区地从 SD 卡读取和写入数据。下一步是实现软件以从这些扇区读取文件系统。本书不会介绍文件系统；不过，如需进一步阅读，请参阅以下内容：

- Chapter_09/Docs/MS_fat_white_paper.doc
- http://en.wikipedia.org/wiki/File_Allocation_Table

与其为 SD 卡支持创建自己的对象，不如使用 Radical Eye Software 开发的 FSRW Spin 对象。同样，它可以在 Parallax 对象交换网站上找到，也可以在此处找到：

- Chapter_09/Source/CODE/fsrw.spin
- Chapter_09/Source/CODE/sdspi.spin

FSRW SD 卡对象提供了一系列用于挂载、打开、读取和写入文件的公共方法，这些方法在表 9-5 中有说明。

### 表 9-3 SD SPI 模式命令列表

| 命令 ID | 缩写 | SDMEM 模式 | SDIO 模式 | 注释 |
|---|---|---|---|---|
| CMD0 | GO_IDLE_STATE | 必需 | 必需 | 用于从 SD 模式切换到 SPI 模式 |
| CMD1 | SEND_OP_COND | 必需 | | |
| CMD5 | IO_SEND_OP_COND | 必需 | | |
| CMD9 | SEND_CSD | 必需 | | SDIO 不支持 CSD |
| CMD10 | SEND_CID | 必需 | | SDIO 不支持 CID |
| CMD12 | STOP_TRANSMISSION | 必需 | | |
| CMD13 | SEND_STATUS | 必需 | | 仅包含 SDMEM 信息 |
| CMD16 | SET_BLOCKLEN | 必需 | | |
| CMD17 | READ_SINGLE_BLOCK | 必需 | | |
| CMD18 | READ_MULTIPLE_BLOCK | 必需 | | |
| CMD24 | WRITE_BLOCK | 必需 | | |
| CMD25 | WRITE_MULTIPLE_BLOCK | 必需 | | |
| CMD27 | PROGRAM_CSD | 必需 | | SDIO 不支持 CSD |
| CMD28 | SET_WRITE_PROT | 可选 | | |
| CMD29 | CLR_WRITE_PROT | 可选 | | |
| CMD30 | SEND_WRITE_PROT | 可选 | | |
| CMD32 | ERASE_WR_BLK_START | 必需 | | |
| CMD33 | ERASE_WR_BLK_END | 必需 | | |
| CMD38 | ERASE | 必需 | | |
| CMD42 | LOCK_UNLOCK | 可选 | | |
| CMD52 | IO_RW_DIRECT | 必需 | | |
| CMD53 | IO_RW_EXTENDED | 必需 | | 块模式为可选 |
| CMD55 | APP_CMD | 必需 | | |
| CMD56 | GEN_CMD | 必需 | | |
| CMD58 | READ_OCR | 必需 | | |
| CMD59 | CRC_ON_OFF | 必需 | 必需 | |
| ACMD13 | SD_STATUS | 必需 | | |
| ACMD22 | SEND_NUM_WR_BLOCKS | 必需 | | |
| ACMD23 | SET_WR_BLK_ERASE_COUNT | 必需 | | |
| ACMD41 | SD_APP_OP_COND | 必需 | | |
| ACMD42 | SET_CLR_CARD_DETECT | 必需 | | |
| ACMD51 | SEND_SCR | 必需 | | SCR 仅包含 SDMEM 信息 |

注意：命令代码 ID 从 $40（64）开始。例如，CMD0 = $40 + 0 = $40，CMD17 = $40 + 17 = $51。

### 表 9-4 实现 SD 卡驱动程序所需的 SD SPI 命令子集

| 命令 | 助记符 | 参数 | 响应 (2) | 描述 |
|---|---|---|---|---|
| 0 ($40) | GO_IDLE_STATE | 无 | $01 | 重置 SD 卡并将其置于 SPI 模式 |
| 1 ($41) | EXIT_IDLE_STATE | 无 | $01 | 退出复位模式 |
| 17 ($51) | READ_SINGLE_BLOCK(3) | 地址 | $00 | 在字节地址处读取一个块 |
| 24 ($58) | WRITE_BLOCK(4) | 地址 | $00 | 在字节地址处写入一个块 |
| 55 ($77) | APP_CMD(1) | 无 | $00 | 应用程序命令前缀 |
| 41 ($69) | SEND_APP_OP_COND(1) | 无 | $00 | 应用程序命令 |

注释 1：最后两条命令并非强制性，但有助于区分卡是 SD 还是 MMC。只有 SD 卡可以响应这些命令。
注释 2：响应字节的编码请参阅图 9-10。
注释 3：读取块时，在初始响应代码 $00 之后将接收到数据标记 $FE。随后的字节将是扇区数据。
注释 4：发送写入命令后，SD 卡期望随后跟随数据标记 $FE，表示主机已准备好发送字节。

### 表 9-5 FSRW SD 卡对象提供的可用方法

| 公共方法名称 | 描述 |
|---|---|
| mount(basepin) | 将连接到基础引脚的 SD 卡重置为 SPI 模式，并尝试读取 FAT16 文件系统 |
| open(s, mode) | 打开名为 s 的文件以进行读取、写入或追加操作 |
| pclose | 关闭并刷新先前打开的文件的标头和写入缓冲区 |
| pread(ubuf, count) | 从先前打开的文件读取数据，并将 count 个字节存储到 ubuf 中 |
| pwrite(ubuf, count) | 将 count 个字节从 ubuf 写入先前打开的文件 |
| pputc(c) | 向先前打开的文件输出单个字节 c |
| pgetc | 从先前打开的文件读取并返回单个字节 |
| pflush | 将任何未写入的标头元数据和写入缓冲区刷新到先前打开的文件 |
| opendir | 关闭先前打开的文件，并为对 nextfile 的调用准备读取缓冲区 |
| nextfile(fbuf) | 在根目录文件夹中查找下一个文件，并将其名称以 8.3 字符串格式复制到 fbuf 中 |
| SDStr(ptr) | 将以 NULL 结尾的字符串 ptr 输出到先前打开的文件 |
| SDdec(value) | 将 32 位长整型值输出到先前打开的文件 |
| SDhex(value,digits) | 将 32 位长整型值以 digits 个十六进制字符的数量输出到先前打开的文件 |
| SDbin(value,digits) | 将 32 位长整型值以 digits 个二进制字符的数量输出到先前打开的文件 |


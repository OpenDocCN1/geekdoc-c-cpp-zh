

## 互斥信号量管理

### (第 8 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_604_0.png)

### 函数原型

```
INT8U OSMutexAccept(OS_EVENT *pevent, INT8U *err);
OS_EVENT *OSMutexCreate(INT8U prio, INT8U *err);
OS_EVENT *OSMutexDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
void OSMutexPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
INT8U OSMutexPost(OS_EVENT *pevent);
INT8U OSMutexQuery(OS_EVENT *pevent, OS_MUTEX_DATA *pdata);
```

### OSMutexDel() opt 参数

- `OS_DEL_NO_PEND` // Delete only if no task pending
- `OS_DEL_ALWAYS` // Always delete

### OSMutexQuery() 数据结构

```
typedef struct {
    INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; // Wait List
    INT8U OSEventGrp;
    INT8U OSValue; // Mutex value
                   // (0=used, 1=available)
    INT8U OSOwnerPrio; // Mutex owner's task priority
    INT8U OSMutexPIP; // Priority Inheritance Priority or
                      // 0xFF if no owner
} OS_MUTEX_DATA;
```

## 事件标志管理

### (第 9 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_605_0.png)

### 函数原型

```
OS_FLAGS OSFlagAccept(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT8U       *err);
```

```
OS_FLAG_GRP *OSFlagCreate(OS_FLAGS flags,
                             INT8U    *err);
```

```
OS_FLAG_GRP *OSFlagDel(OS_FLAG_GRP *pgrp,
                          INT8U       opt,
                          INT8U       *err);
```

```
OS_FLAGS OSFlagPend(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT16U      timeout,
                         INT8U       *err);
```

```
OS_FLAGS OSFlagPost(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       operation,
                         INT8U       *err);
```

```
OS_FLAGS OSFlagQuery(OS_FLAG_GRP *pgrp,
                          INT8U       *err);
```

### OSFlagDel() opt 参数

| OS_DEL_NO_PEND | // Delete only if no task pending |
| OS_DEL_ALWAYS | // Always delete |

## 消息邮箱管理

### (第 10 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_606_0.png)

### 函数原型

```
void *OSMboxAccept(OS_EVENT *pevent);

OS_EVENT *OSMboxCreate(void *msg);

OS_EVENT *OSMboxDel(OS_EVENT *pevent, INT8U opt, INT8U *err);

void *OSMboxPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);

INT8U OSMboxPost(OS_EVENT *pevent, void *msg);

INT8U OSMboxPostOpt(OS_EVENT *pevent, void *msg, INT8U opt);

INT8U OSMboxQuery(OS_EVENT *pevent, OS_MBOX_DATA *pdata);
```

### OSMboxDel() opt 参数

- `OS_DEL_NO_PEND` // Delete only if no task pending
- `OS_DEL_ALWAYS` // Always delete

### OSMboxPostOpt() opt 参数

- `OS_POST_OPT_NONE` // POST to a single waiting task // (Identical to OSMboxPost())
- `OS_POST_OPT_BROADCAST` // POST to ALL waiting on mailbox

### OSMboxQuery() 数据结构

```
typedef struct {
    void    *OSMsg;             // Pointer to message in mailbox
    INT8U   OSEventTbl[OS_EVENT_TBL_SIZE]; // Waiting List
    INT8U   OSEventGrp;
} OS_MBOX_DATA;
```

## 消息队列管理

### (第 11 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_608_0.png)

### 函数原型

```
void *OSQAccept(OS_EVENT *pevent);
OS_EVENT *OSQCreate(void **start, INT16U size);
OS_EVENT *OSQDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
INT8U OSQFlush(OS_EVENT *pevent);
void *OSQPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
INT8U OSQPost(OS_EVENT *pevent, void *msg);
INT8U OSQPostFront(OS_EVENT *pevent, void *msg);
INT8U OSQPostOpt(OS_EVENT *pevent, void *msg, INT8U opt);
INT8U OSQQuery(OS_EVENT *pevent, OS_Q_DATA *pdata);
```

### OSQDel() opt 参数

| 参数 | 描述 |
| :--- | :--- |
| OS_DEL_NO_PEND | // Delete only if no task pending |
| OS_DEL_ALWAYS | // Always delete |
| OS_POST_OPT_FRONT | // Simulate OSQPostFront() |

### OSQPostOpt() opt 参数

- `OS_POST_OPT_NONE` // POST to a single waiting task
  // (Identical to OSMboxPost())
- `OS_POST_OPT_BROADCAST` // POST to ALL waiting on mailbox

### OSQQuery() 数据结构

```
typedef struct {
    void *OSMsg; // Pointer to next message
    INT16U OSNMsgs; // # messages in queue
    INT16U OSQSize; // Size of message queue
    INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; // Waiting List
    INT8U OSEventGrp;
} OS_Q_DATA;
```

## 内存管理

### (第 12 章)

### 函数原型

```
OS_MEM *OSMemCreate(void *addr,
    INT32U nblks,
    INT32U blksize,
    INT8U *err);

void *OSMemGet(OS_MEM *pmem, INT8U *err);

INT8U OSMemPut(OS_MEM *pmem, void *pblk);

INT8U OSMemQuery(OS_MEM *pmem, OS_MEM_DATA *pdata);
```

### OSMemQuery() 数据结构

```
typedef struct {
    void *OSAddr; // Ptr to start of memory partition
    void *OSFreeList; // Ptr to start free list of memory blocks
    INT32U OSBlkSize; // Size (in bytes) of each memory block
    INT32U OSNBlks; // # blocks in the Partition
    INT32U OSNFree; // # free blocks
    INT32U OSNUsed; // # blocks used
} OS_MEM_DATA;
```

| 优先级 | 任务名称 | 堆栈大小（字节） | 描述 | 互斥 PIP？ |
|:---|:---|:---|:---|:---|
| 0 | | | | |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |
| 15 | | | | |
| 16 | | | | |
| 17 | | | | |
| 18 | | | | |
| 19 | | | | |
| 20 | | | | |
| 21 | | | | |
| 22 | | | | |
| 23 | | | | |
| 24 | | | | |
| 25 | | | | |
| 26 | | | | |
| 27 | | | | |
| 28 | | | | |
| 29 | | | | |
| 30 | | | | |
| 31 | | | | |
| 32 | | | | |
| 33 | | | | |
| 34 | | | | |
| 35 | | | | |
| 36 | | | | |
| 37 | | | | |
| 38 | | | | |
| 39 | | | | |
| 40 | | | | |
| 41 | | | | |
| 42 | | | | |
| 43 | | | | |
| 44 | | | | |
| 45 | | | | |
| 46 | | | | |
| 47 | | | | |
| 48 | | | | |
| 49 | | | | |
| 50 | | | | |
| 51 | | | | |
| 52 | | | | |
| 53 | | | | |
| 54 | | | | |
| 55 | | | | |
| 56 | | | | |
| 57 | | | | |
| 58 | | | | |
| 59 | | | | |
| 60 | | | | |
| 61 | | | | |
| 62 | | | | |
| 63 | µC/OS-II 空闲任务 | | | N/A |

## TO 实用程序

TO 是一个 DOS 实用程序，允许您在不输入
CD path
或
CD ..\path
的情况下进入目录。

TO 可能是我使用最多的 DOS 实用程序，因为它允许我非常快速地在目录之间移动。在 DOS 提示符下，只需输入 TO 后跟您与目录关联的名称，然后按 Enter 键
TO name

其中 name 是您与路径关联的名称。名称和路径放置在名为 TO.TBL 的 ASCII 文件中，该文件位于当前驱动器的根目录中。TO 扫描 TO.TBL 以查找您在命令行中指定的名称。如果名称存在于 TO.TBL 中，则目录更改为与该名称指定的路径。如果在 TO.TBL 中未找到该名称，则显示消息 Invalid NAME.。

DOS 可执行文件位于 \SOFTWARE\TO\EXE\TO.EXE，名称和路径的示例位于 \SOFTWARE\TO\EXE\TO.TBL，源代码位于 \SOFTWARE\TO\SOURCE\TO.C。

TO.TBL 及其格式的示例如清单 D.1 所示。请注意，名称必须用逗号与路径分隔。

### 清单 D.1 TO.TBL 示例

```
A, ..\SOURCE
C, ..\SOURCE
D, ..\DOC
L, ..\LST
O, ..\OBJ
P, ..\PROD
W, ..\WORK
```

### 清单 D.1 TO.TBL 示例（续）

```
EX1L,   \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST   (1)
EX2L,   \SOFTWARE\uCOS-II\EX2_x86L\BC45\TEST
EX3L,   \SOFTWARE\uCOS-II\EX3_x86L\BC45\TEST
Ix86L,  \SOFTWARE\uCOS-II\Ix86L\BC45
TO,     \SOFTWARE\TO\SOURCE
uCOS-II,\SOFTWARE\uCOS-II\SOURCE
```

您可以通过在命令行上输入与名称关联的路径来向 TO.TBL 添加条目，如下所示

```
TO name path
```

TO 将此新条目追加到 TO.TBL 的末尾，从而避免使用文本编辑器添加新条目。如果您输入

```
TO EX1L
```

TO 将目录更改为 \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST [LD.1(1)]。

TO.TBL 可以根据需要尽可能长，但每个名称必须唯一。请注意，两个名称可以关联到同一目录。如果您使用文本编辑器向 TO.TBL 添加条目，所有条目都必须以大写输入。在 DOS 提示符下调用 TO 时，程序在搜索表之前会将您指定的名称转换为大写。TO 从第一个条目到最后一个条目线性搜索 TO.TBL。为了更快的响应，您可能希望将最常用的目录放在文件开头，尽管在当今快速计算机上此操作可能不是必需的。


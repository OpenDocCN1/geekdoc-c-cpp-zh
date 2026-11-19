

```
__text:805FB054 PUSH {R7, LR} ; Push registers
__text:805FB056 MOV R7, SP ; Rd = Op2
__text:805FB058 SUB SP, SP, #4 ; Rd = Op1 - Op2
__text:805FB05A MOV R2, R1 ; Rd = Op2
__text:805FB05C MOVS R1, #0 ; Rd = Op2
__text:805FB05E STR R1, [SP,#0xC+var_4] ; Store to Mem
__text:805FB060 MOVS R1, #0x37 ; Rd = Op2
__text:805FB062 LDR.W R12, =(sub_805FA5D4+1) ;
__text:805FB066 BLX R12 ; sub_805FA5D4
__text:805FB068 ADD SP, SP, #4 ; Rd = Op1 + Op2
__text:805FB06A POP {R7, PC} ; Pop registers
__text:805FB06A ; End of function sub_805FB054
```

该函数在传递常量 0x37 时仅调用一次 `sub_805FA5D4`。该值是 SBPL *规则* 向量中的一个索引，对应于操作 network-bind。值 0x37（对应于 network-bind）在嵌入于 `libsandbox` 的 `sbpl.scm` 脚本中定义。`sub_805FA5D4` 正在将 network-bind 操作与当前进程的配置文件进行检查。（很快，你将了解此检查实际是如何执行的。）检查操作与配置文件的代码与配置文件的格式紧密相关，因此下一小节将讨论配置文件字节码格式的详细信息。

## 配置文件字节码的工作原理

在讨论 SBPL 时，你了解了 *规则* 向量以及决策树如何用于对配置文件逻辑进行编码。此决策树被展平，并与字符串和正则表达式一起存储，以构成传递给内核的配置文件字节码，用于自定义（即非内置）沙箱。内置配置文件以预编译形式存在于 `sandboxd` 守护进程中。当使用内置配置文件对进程进行沙箱化时，内核会向 `sandboxd` 发送一条 Mach 消息以请求字节码。请回顾，自定义配置文件由 `libsandbox` 在用于初始化沙箱的系统调用之前进行编译。

当内核以字节码形式接收配置文件时，它会解析头部以提取某些过滤器中使用的正则表达式。解析正则表达式并将其存储以便轻松访问后，此正则表达式缓存和字节码会存储在为沙箱扩展保留的 TrustedBSD 进程标签中。当通过 TrustedBSD 框架进入操作检查回调时，沙箱首先检查当前进程是否关联了配置文件。如果进程有配置文件，则会检索字节码并评估多个 SBPL 操作。

强制执行模块在决策树中从与正在检查的操作对应的节点开始此评估。遍历树时，每个转换都基于与节点关联的过滤器来选择。延续之前的 bind 示例，偏移量 0x37 处的决策节点将是起始节点。对于套接字操作，有一个匹配端口号范围的过滤器可用。将检查此过滤器操作，并根据过滤器是否满足采取相应的转换（两种可能性均提供下一个节点）。决策树中的任何节点都可能是终端节点；进入时，不应用任何过滤器，并做出允许或拒绝的决定。

现在你已了解内核如何处理评估，可以继续跟踪 bind 调用。持续的示例以对 sub_805FA5D4 的调用结束。该函数从进程标签加载沙箱，然后调用 sb_evaluate。在我们使用的 kernelcache 版本中，sb_evaluate 位于 0x805FB0EC。该函数遍历决策树并执行如前所述的操作评估。此函数庞大且复杂，但如果你真的想了解配置文件是如何被解释的，这是一个很好的起点。这也是一个用作锚点以找出哪些内核操作映射到哪些 SBPL 操作的好函数。该映射不是一对一的。

拼图的最后一块是用于向内核传递配置文件的二进制格式。这可以从为自定义配置文件创建字节码的用户空间部分（从 libsandbox 编译）或处理配置文件的内核代码中推导出来。在内核侧，此解析在伪表达式解析代码和 sb_evaluate 代码之间拆分。我们包含了格式的伪 C 描述。配置文件在逻辑上被安排为决策树；在给定操作下对配置文件进行评估（“此进程能否读取路径 X 处的文件？”）。op_table 为每个操作提供起始节点。给定当前节点和尝试的操作，评估将根据当前节点的类型继续进行。如果节点是结果节点，则评估已产生结果（允许或拒绝）。否则，节点是决策节点，可将多个谓词过滤器应用于该操作。如果过滤器接受或匹配尝试的操作，则当前节点设置为 match_next 值标识的节点。否则，当前节点设置为 nomatch_next 值标识的节点。这些节点形成一棵二叉决策树：

```
struct node;
struct sb_profile {
    union {
        struct {
            uint16_t re_table_offset;
            uint16_t re_table_count;
            uint16_t op_table[SB_OP_TABLE_COUNT];
        } body;
        struct node nodes[1];
    } u;
}
```

```
});
// Two different types of nodes in the decision tree. The result node is a
// terminal node; it produces a decision to allow or deny the operation. The
// decision node applies a filter to the attempted operations ("Does the path
// match '/var/awesome/*'") and will transition to one of two nodes depending
// on the result of the filter operation.

struct result;
#define NODE_TAG_DECISION 0
#define NODE_TAG_RESULT 1

// Each filter type uses the argument value differently. For example, the path
// literal argument is a file offset (8 byte block offset from the start of the
// file). At that offset, there is a uint32_t length, a uint8_t padding byte, and
// an ASCII path of length bytes. The path regex filter argument is an index into
// the regex table. The filters correspond directly to those described in the
// Scheme SBPL script embedded in libsandbox. More details are available in the
// sbdis.py python code included in the source package.

struct decision;
#define DECISION_TYPE_PATH_LITERAL 1
#define DECISION_TYPE_PATH_REGEX 0x81
#define DECISION_TYPE_MOUNT_RELATIVE 2
#define DECISION_TYPE_XATTR 3
#define DECISION_TYPE_FILE_MODE 4
#define DECISION_TYPE_IPC_POSIX 5
#define DECISION_TYPE_GLOBAL_NAME 6
#define DECISION_TYPE_LOCAL 8
#define DECISION_TYPE_REMOTE 9
#define DECISION_TYPE_CONTROL 10
#define DECISION_TYPE_TARGET 14
#define DECISION_TYPE_IOKIT 15
#define DECISION_TYPE_EXTENSION 18

struct node {
    uint8_t tag;
    union {
        struct result terminal;
        struct decision filter;
        uint8_t raw[7];
    } u;
};

struct result {
    uint8_t padding;
    uint16_t allow_or_deny;
};

struct decision {
    uint8_t type;
    uint16_t arg;
    uint16_t match_next;
    uint16_t nomatch_next;
};
```

随附的软件包中包含从 sandboxd 提取已编译沙箱的工具。还包含用于提取所有已编译正则表达式、将正则表达式 blob 反编译为近似正则表达式语法的工具，以及从完整二进制沙箱配置文件中提取可读配置文件的工具。此工具生成的输出示例包含在此：此配置文件是 racoon IPsec 守护进程配置文件：

```
((deny file-read*)
(("file", "deny (with report)"))
("file-chroot",
"file-issue-extension*",
"file-issue-extension-read",
"file-issue-extension-write",
"file-mknod",
"file-revoke",
"file-search"),
(("allow", "path == */private/var/log/racoon.log*"),
("allow", "path == */Library/Keychains/System.keychain*"),
("allow", "path == */private/var/db/mds/system/mdsDirectory.db*"),
("allow", "path == */private/var/db/mds/system/mds.lock*"),
("allow", "path == */private/var/db/mds/system/mdsDirectory.db-*"),
("allow", "path == */var/log/racoon.log*"),
("deny (with report)"))
((file-ioctl*),
(("allow", "path == */private/var/run/racoon*"),
("allow", "path == */private/var/preferences/SystemConfiguration/com.apple.ipsec.plist*"),
("allow", "path == */private/etc/racoon*"),
("allow", "path == */dev/aes0*"),
("allow", "path == */dev/dtracehelper*"),
("allow", "path == */dev/shal*"),
("allow", "path == */private/etc/master.passwd*"),
("allow", "path == */private/var/log/racoon.log*"),
("allow", "path == */Library/Keychains/System.keychain*"),
("allow", "path == */private/var/db/mds/system/mdsDirectory.db*"),
("allow", "path == */private/var/db/mds/system/mds.lock*"),
("allow", "path == */private/var/db/mds/system/mdsDirectory.db-*"),
("allow", "path == */var/log/racoon.log*"),
("deny (with report)"))
((file-write*,
("allow", "path == */private/var/run/racoon*"),
("allow", "path == */private/var/preferences/SystemConfiguration/com.apple.ipsec.plist*"),
("allow", "path == */private/etc/racoon*"),
("allow", "path == */Library/Managed Preferences*"),
```


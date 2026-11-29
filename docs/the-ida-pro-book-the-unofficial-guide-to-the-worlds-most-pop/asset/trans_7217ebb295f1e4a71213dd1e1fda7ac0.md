
第二次打补丁后，当前值和原始值都可以访问，但无法获取第二个值（该值是用第一次补丁设置的）。

## 用户界面函数

与 IDA 用户界面的交互由名为 `callui` 的单个*调度器*函数处理。对各种用户界面服务的请求是通过将用户界面请求（枚举的 `ui_notification_t` 常量之一）以及该请求所需的任何附加参数传递给 `callui` 来发出的。每种请求类型所需的参数在 `kernwin.hpp` 中指定。幸运的是，`kernwin.hpp` 中还定义了许多便捷函数，它们隐藏了直接使用 `callui` 的许多细节。这里介绍几个常用的便捷函数：

-   `msg(char *format, ...)` 将格式化消息打印到消息窗口。该函数类似于 C 语言的 `printf` 函数，并接受 `printf` 风格的格式字符串。
-   `warning(char *format, ...)` 在对话框中显示格式化消息。
-   `char *askstr(int hist, char *default, char *format, ...)` 显示一个输入对话框，要求用户输入字符串值。`hist` 参数决定对话框中下拉历史列表应如何填充，应设置为 `kernwin.hpp` 中定义的 `HIST_xxx` 常量之一。格式字符串和任何附加参数用于构成提示字符串。
-   `char *askfile_c(int dosave, char *default, char *prompt, ...)` 显示文件保存（`dosave = 1`）或文件打开（`dosave = 0`）对话框，初始显示由 *default* 指定的目录和文件掩码（例如 `C:\windows\*.exe`）。返回所选文件的名称，如果对话框被取消则返回 `NULL`。
-   `askyn_c(int default, char *prompt, ...)` 向用户提出一个是或否的问题，并突出显示一个 *default* 答案（1 = 是，0 = 否，-1 = 取消）。返回表示所选答案的整数。
-   `AskUsingForm_c(const char *form, ...)` *form* 参数是对话框及其关联输入元素的 `ASCII` 字符串规范。当 SDK 的其他便捷函数都无法满足你的需求时，可以使用此函数构建自定义用户界面元素。*form* 字符串的格式在 `kernwin.hpp` 中有详细说明。
-   `get_screen_ea()` 返回当前光标位置的虚拟地址。
-   `jumpto(ea_t addr)` 将反汇编窗口跳转到指定地址。

使用 API 可用的用户界面功能比 IDC 脚本可用的更多，包括创建自定义的单列和多列列表选择对话框的能力。对这些功能感兴趣的用户应查阅 `kernwin.hpp`，特别是 `choose` 和 `choose2` 函数。

## 操作数据库名称

以下函数可用于处理数据库中的命名位置。

-   `get_name(ea_t from, ea_t addr, char *namebuf, size_t maxsize)` 返回与 addr 关联的名称。如果该位置没有名称，则返回空字符串。当 from 是包含 addr 的函数中的任意地址时，此函数提供对局部名称的访问。名称会被复制到提供的输出缓冲区中。
-   `set_name(ea_t addr, char *name, int flags)` 将给定名称分配给给定地址。名称以 flags 位掩码中指定的属性创建。可能的标志值在 *name.hpp* 中描述。
-   `get_name_ea(ea_t funcaddr, char *localname)` 在包含 funcaddr 的函数中搜索给定的局部名称。返回该名称的地址；如果给定函数中不存在这样的名称，则返回 BADADDR (-1)。

## 函数操作

用于访问反汇编函数信息的 API 函数声明在 *funcs.hpp* 中。用于访问栈帧信息的函数声明在 *frame.hpp* 中。这里介绍一些更常用的函数：

-   `func_t *get_func(ea_t addr)` 返回指向 func_t 对象的指针，该对象描述包含所指示地址的函数。
-   `size_t get_func_qty()` 返回数据库中存在的函数数量。
-   `func_t *getn_func(size_t n)` 返回指向 func_t 对象的指针，该对象表示数据库中的第 n 个函数，其中 n 介于零（含）和 get_func_qty()（不含）之间。
-   `func_t *get_next_func(ea_t addr)` 返回指向 func_t 对象的指针，该对象描述指定地址之后的函数。
-   `get_func_name(ea_t addr, char *name, size_t namesize)` 将包含所指示地址的函数名称复制到提供的名称缓冲区中。
-   `struc_t *get_frame(ea_t addr)` 返回指向 struc_t 对象的指针，该对象描述包含所指示地址的函数的栈帧。

## 结构体操作

struc_t 类用于访问函数栈帧以及类型库中定义的结构化数据类型。这里介绍一些用于与结构体及其关联成员交互的基本函数。其中许多函数使用类型 ID（tid_t）数据类型。API 包括将 struct_t 映射到关联 tid_t 的函数，以及反向映射的函数。请注意，struct_t 和 member_t 类都包含一个 tid_t 数据成员，因此如果你已经拥有指向有效 struct_t 或 member_t 对象的指针，获取类型 ID 信息就很简单。

-   `tid_t get_struct_id(char *name)` 根据名称查找结构体的类型 ID。
-   `struct_t *get_struct(tid_t id)` 获取指向 struct_t 的指针，该 struct_t 表示给定类型 ID 指定的结构体。
-   `asize_t get_struct_size(struct_t *s)` 返回给定结构体的大小（以字节为单位）。
-   `member_t *get_member(struct_t *s, asize_t offset)` 返回指向 member_t 对象的指针，该对象描述位于给定结构体中指定偏移处的结构体成员。
-   `member_t *get_member_by_name(struct_t *s, char *name)` 返回指向 member_t 对象的指针，该对象描述由给定名称标识的结构体成员。
-   `tid_t add_struc(uval_t index, char *name, bool is_union=false)` 将具有给定名称的新结构体追加到标准结构体列表中。该结构体还会以给定索引添加到 Structures 窗口中。如果 index 为 BADADDR，则该结构体作为 Structures 窗口中的最后一个结构体添加。
-   `add_struc_member(struct_t *s, char *name, ea_t offset, flags_t flags, typeinfo_t *info, asize_t size)` 将具有给定名称的新成员添加到给定结构体中。该成员要么添加到结构体中指示的偏移处，要么在 offset 为 BADADDR 时追加到结构体末尾。flags 参数描述新成员的数据类型。有效标志使用 bytes.hpp 中定义的 ff_xxx 常量定义。info 参数为复杂数据类型提供附加信息；对于基本数据类型，可以将其设置为 NULL。typeinfo_t 数据类型定义在 nalt.hpp 中。size 参数指定新成员占用的字节数。

## 段操作

segment_t 类存储与数据库中不同段相关的信息（例如 .text 和 .data），如视图 ▶ 打开子视图 ▶ 段 窗口中列出的那样。回想一下，IDA 术语中的段通常被各种可执行文件格式（如 PE 和 ELF）称为节。以下函数提供对 segment_t 对象的基本访问。处理 segment_t 类的其他函数在 segment.hpp 中声明。

-   `segment_t *getseg(ea_t addr)` 返回指向包含给定地址的 segment_t 对象的指针。
-   `segment_t *ida_export get_segm_by_name(char *name)` 返回指向具有给定名称的 segment_t 对象的指针。

```c
add_segm(ea_t para, ea_t start, ea_t end, char *name, char *sclass)
```

在当前数据库中创建一个新段。段的边界由 start（包含）和 end（不包含）地址参数指定，而段的名称由 name 参数指定。段的类粗略描述正在创建的段类型。预定义类包括 CODE 和 DATA。预定义类的完整列表可在 *segment.hpp* 中找到。当使用分段地址（seg:offset）时，para 参数描述节的基地址，此时 start 和 end 被解释为偏移量而不是虚拟地址。当不使用分段地址，或所有段都基于 0 时，此参数应设置为 0。

```c
add_segm_ex(segment_t *s, char *name, char *sclass, int flags)
```

创建新段的替代方法。s 的字段应设置为反映段的地址范围。段根据 name 和 sclass 参数命名和指定类型。flags 参数应设置为 *segment.hpp* 中定义的 ADDSEG_XX 值之一。

`int get_segm_qty()` 返回数据库中存在的节数量。

`segment_t *getnseg(int n)` 返回指向 `segment_t` 对象的指针，该对象填充了数据库中第 n 个程序节的信息。

`int set_segm_name(segment_t *s, char *name, ...)` 更改给定段的名称。名称通过将 *name* 视为格式字符串并纳入格式字符串所需的任何附加参数来形成。

`get_segm_name(ea_t addr, char *name, size_t namesize)` 将包含给定地址的段名称复制到用户提供的名称缓冲区中。请注意，名称可能会被过滤，以将 IDA 认为无效的字符（未在 `ida.cfg` 中指定为 `nameChars` 的字符）替换为占位字符（通常是 `ida.cfg` 中由 `SubChar` 指定的下划线）。

`get_segm_name(segment_t *s, char *name, size_t namesize)` 将给定段可能经过过滤的名称复制到用户提供的名称缓冲区中。

`get_true_segm_name(segment_t *s, char *name, size_t namesize)` 将给定段的确切名称复制到用户提供的名称缓冲区中，而不过滤任何字符。

必须使用 add_segm 函数之一才能实际创建段。仅仅声明并初始化 segment_t 对象并不会实际在数据库中创建段。对于所有包装类（如 func_t 和 struc_t）也是如此。这些类只是提供了一种便捷方式来访问底层数据库实体的属性。必须利用适当的函数来创建、修改或删除实际数据库对象，才能对数据库进行持久更改。

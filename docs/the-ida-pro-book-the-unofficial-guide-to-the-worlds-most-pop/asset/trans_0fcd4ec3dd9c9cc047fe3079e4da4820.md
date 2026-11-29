

```text
401031: 2
401034: 2
401036: 1
40103b: 1
```

对前述示例的稍作修改即可用于收集进程生命周期内执行的指令类型的统计信息。以下示例展示了第一个循环中所需的修改，以收集指令类型数据而非地址数据：

```cpp
for (code = GetDebuggerEvent(WFNE_ANY | WFNE_CONT, -1); code > 0;
     code = GetDebuggerEvent(WFNE_ANY | WFNE_CONT, -1)) {
    addr = GetEventEa();
❶   mnem = GetMnem(addr);
❷   count = GetHashLong(ht, mnem) + 1;
❸   SetHashLong(ht, mnem, count);
}
```

我们选择按助记符对指令进行分组 ❶，而不是尝试对单个操作码进行分类。由于助记符是字符串，我们利用全局数组的哈希表功能来获取与给定助记符关联的当前计数 ❷，并将更新后的计数 ❸ 保存回正确的哈希表项。此修改后脚本的示例输出如下所示：

```text
add:    18
and:     2
call:   46
cmp:    16
dec:     1
imul:    2
jge:     2
jmp:     5
jz:      7
js:      1
jz:      5
lea:     4
mov:    56
pop:    25
push:   59
retn:   19
sar:     2
setnz:   3
test:    3
xor:     7
```

在第 25 章中，我们将重新审视调试器交互功能的使用，作为一种辅助反混淆二进制的工具。

## 使用 IDA 插件自动化调试器操作

在第 16 章中，你了解到 IDA 的 SDK 提供了强大的功能，可用于开发各种可集成到 IDA 中且完全访问 IDA API 的编译扩展。IDA API 提供了 IDC 中所有可用功能的超集，调试扩展也不例外。API 中的调试器扩展在 `<SDKDIR>/dbg.hpp` 中声明，并包含了此前讨论的所有 IDC 函数的 C++ 对应项，以及完整的异步调试器接口功能。

对于异步交互，插件通过挂钩 `HT_DBG` 通知类型来获得调试器通知的访问权限（参见 `loader.hpp`）。调试器通知在 `dbg.hpp` 中找到的 `dbg_notification_t` 枚举中声明。

在调试器 API 中，与调试器交互的命令通常成对定义，其中一个函数用于同步交互（如脚本一样），第二个函数用于异步交互。通用地讲，函数的同步形式命名为 `COMMAND()`，其异步对应物命名为 `request_COMMAND()`。`request_XXX` 版本用于将调试器操作排队以稍后处理。完成排队异步请求后，你必须调用 `run_requests` 函数以启动请求队列的处理。当你的请求被处理时，调试器通知将传递给你可能已通过 `hook_to_notification_point` 注册的回调函数。

使用异步通知，我们可以开发上一节中地址计数脚本的异步版本。第一个任务是确保我们挂钩和取消挂钩调试器通知。我们将在插件的 init 和 term 方法中这样做，如下所示：

```cpp
//A netnode to gather stats into
❶ netnode stats("%s stats", 0, true);

int idaapi init(void) {
    hook_to_notification_point(HT_DBG, dbg_hook, NULL);
    return PLUGIN_KEEP;
}

void idaapi term(void) {
    unhook_from_notification_point(HT_DBG, dbg_hook, NULL);
}
```

注意，我们还选择声明了一个全局 netnode ❶，我们将用它来收集统计数据。接下来，我们考虑插件通过其分配的热键激活时希望做什么。我们的示例插件运行函数如下所示：

```cpp
void idaapi run(int arg) {
    stats.altdel();    //clear any existing stats
❶   request_enable_step_trace();
❷   request_step_until_ret();
❸   run_requests();
}
```

由于我们在这个示例中使用异步技术，我们必须首先提交启用单步跟踪的请求 ❶，然后提交恢复被调试进程执行的请求。为了简单起见，我们将仅针对当前函数收集统计数据，因此我们将发出一个请求以运行直到当前函数返回 ❺。在请求正确排队后，我们通过调用 `run_requests` 来处理当前请求队列 ❽ 来启动整个过程。

剩下的是通过创建我们的 `HT_DBG` 回调函数来处理我们预期收到的通知。一个只处理两个消息的简单回调如下所示：

```c
int idaapi dbg_hook(void *user_data, int notification_code, va_list va) {
    switch (notification_code) {
        case dbg_trace: //notification arguments are detailed in dbg.hpp
            va_arg(va, thid_t);
            ea_t ea = va_arg(va, ea_t);
            //increment the count for this address
            stats.alset(ea, stats.alval(ea) + 1);
            return 0;
        case dbg_step_until_ret:
            //print results
            for (nodeidx_t i = stats.altlst(); i != BADNODE; i = stats.alnxt(i)) {
                msg("%x: %d\n", i, stats.alval(i));
            }
            //delete the netnode and stop tracing
            stats.kill();
            request_disable_step_trace();
            run_requests();
            break;
    }
}
```

`dbg_trace` 通知 ❶ 将在我们关闭跟踪之前执行的每条指令时收到。当收到跟踪通知时，从参数列表中检索跟踪点的地址 ❻，然后用于更新相应的 netnode 数组索引 ❾。`dbg_step_until_ret` 通知 ❸ 在进程命中返回语句以离开我们开始所在的函数时发送一次。这个通知是我们的信号，表示我们应该停止跟踪并打印我们收集的任何统计数据。使用循环 ❼ 在销毁 netnode ❻ 和请求禁用单步跟踪 ❺ 之前遍历 stats netnode 的所有有效索引值。由于这个示例使用异步命令，禁用跟踪的请求被添加到队列中，这意味着我们必须发出 `run_requests` ❽ 以便队列被处理。关于与调试器进行同步交互与异步交互的重要警告是，在主动处理异步通知消息时，永远不要调用函数的异步版本。

使用 SDK 与调试器进行同步交互的方式与脚本化调试器非常相似。与我们在之前章节中看到的许多 SDK 函数一样，调试器相关函数的名称通常与相关脚本函数的名称不匹配，因此你可能需要花费一些时间浏览 `dbg.hpp` 以找到你正在寻找的函数。脚本和 SDK 之间名称的最大差异是 SDK 版本的 `getDebuggerEvent`，在 SDK 中称为 `wait_for_next_event`。脚本函数和 SDK 之间的另一个主要区别是，对应于 CPU 寄存器的变量不会在 SDK 中自动为你声明。为了从 SDK 访问 CPU 寄存器的值，你必须分别使用 `get_reg_val` 和 `set_reg_val` 函数来读取和写入寄存器。

## 摘要

IDA 可能没有最大的调试器市场份额，但其调试器功能强大，并与 IDA 的反汇编端无缝集成。虽然调试器的用户界面像任何调试器一样需要一些初始适应，但它提供了用户在基本调试器中所需的所有基本功能。优点包括脚本和插件功能，以及 IDA 反汇编显示界面及其分析功能的强大能力。统一的反汇编器/调试器组合为执行静态分析、动态分析或两者兼而有之提供了可靠的工具。


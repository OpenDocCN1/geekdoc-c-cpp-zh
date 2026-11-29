
当插件指定 PLUGIN_OK 时，可能需要释放并重新分配资源。作为一般经验法则，当插件的未来调用可能依赖于先前调用期间累积的状态时，PLUGIN.init 应返回 PLUGIN_KEEP。一种变通方法是将任何状态信息使用持久化存储机制（例如 netnodes）存储在打开的 IDA 数据库中。使用这种技术，插件的后续调用可以定位并利用插件先前调用存储的数据。这种方法的优点是不仅能在插件的多次调用之间提供持久化存储，还能在 IDA 会话之间提供持久化存储。

对于每次调用都完全独立于任何先前调用的插件，PLUGIN.init 通常适合返回 PLUGIN_OK，其优点是在任意给定时间保持较少的模块加载在内存中，从而减少 IDA 的内存占用。

### 事件通知

虽然插件经常由用户通过菜单选择（编辑 ▸ 插件）或使用热键直接激活，但 IDA 的事件通知功能提供了激活插件的另一种方式。

当你希望插件在 IDA 内发生特定事件时收到通知，你必须注册一个回调函数，以表示对特定事件类型的兴趣。hook_to_notification_point 函数用于告知 IDA：（1）你对某一类特定事件感兴趣；（2）每当所指示类别中的事件发生时，IDA 应调用你指定的函数。下面是一个使用 hook_to_notification_point 注册对数据库事件兴趣的示例：

```c
//typedef for event hooking callback functions (from loader.hpp)
typedef int idaapi hook_cb_t(void *user_data, int notification_code, va_list va);
//prototype for hook_to_notification_point (from loader.hpp)
bool hook_to_notification_point(hook_type_t hook_type,
                                hook_cb_t *callback,
                                void *user_data);
int idaapi idabook_plugin_init() {
    //Example call to hook_to_notification_point
    hook_to_notification_point(HT_IDB, idabook_database_cb, NULL);
}
```

存在四大类通知：处理器通知（idp.hpp 中的 idp_notify，HT_IDP）、用户界面通知（kernwin.hpp 中的 ui_notification_t，HT_UI）、调试器事件（dbg.hpp 中的 dbg_notification_t，HT_DBG）以及数据库事件（idp.hpp 中的 idp_event_t，HT_IDB）。每个事件类别中都包含许多单独的通知代码，它们表示你将收到通知的特定事件。数据库（HT_IDB）通知的示例包括 idb_event::byte_patched，表示数据库字节已被修补，以及 idb_event::cmt_changed，表示常规注释或可重复注释已被更改。每次事件发生时，IDA 都会调用每个已注册的回调函数，并传递特定的事件通知代码以及该通知代码特有的任何附加参数。为每个通知代码提供的参数在定义每个通知代码的 SDK 头文件中有详细说明。

继续前面的示例，我们可以定义一个回调函数来处理数据库事件，如下所示：

```cpp
int idabook_database_cb(void *user_data, int notification_code, va_list va) {
    ea_t addr;
    ulong original, current;
    switch (notification_code) {
    case idb_event::byte_patched:
        addr = va_arg(va, ea_t);
        current = get_byte(addr);
        original = get_original_byte(addr);
        msg("%x was patched to %x. (Original value was %x)\n", addr, current, original);
        break;
    }
    return 0;
}
```

这个特定示例只识别 byte_patched 通知消息，并打印被修补字节的地址、该字节的新值以及该字节的原始值。通知回调函数使用 C++ 可变参数列表 va_list 来访问可变数量的参数，具体取决于发送给该函数的通知代码。为每个通知代码提供的参数数量和类型在定义每个通知代码的头文件中指定。byte_patched 通知代码在 *loader.hpp* 中定义，其 va_list 接收一个类型为 ea_t 的参数。应使用 C++ va_arg 宏从 va_list 中依次检索参数。在前面的示例中，被修补字节的地址是通过 **va_arg(va, ea_t)** 从 va_list 中检索的。

下面是一个从数据库通知事件中取消挂钩的示例：

```cpp
void idaapi idabook_plugin_term() {
    unhook_from_notification_point(HT_IDB, idabook_database_cb, NULL);
}
```

所有行为良好的插件在插件被卸载时都应取消挂钩任何通知。这是 *PLUGIN.term* 函数的预期用途之一。未能取消挂钩所有活动通知几乎肯定会导致插件卸载后不久 IDA 崩溃。

### 插件执行

到目前为止，我们已经讨论了几种 IDA 调用属于插件的函数的情况。插件加载和卸载操作分别会导致调用 *PLUGIN.init* 和 *PLUGIN.term*。用户通过“编辑 ▸ 插件”菜单或插件关联的热键激活插件会导致调用 `PLUGIN.run`。最后，插件注册的回调函数可能会在 IDA 内发生各种事件时被调用。

无论插件如何被执行，了解几个基本事实都很重要。插件函数是从 IDA 的主事件处理循环中调用的。当插件正在执行时，IDA 无法处理事件，包括排队的分析任务或用户界面更新。因此，你的插件必须尽快执行其任务并将控制权返回给 IDA。否则 IDA 将完全无响应，并且没有办法重新获得控制权。换句话说，一旦你的插件开始执行，就没有简单的方法可以从中跳出。你要么等待插件完成，要么终止 IDA 进程。在后一种情况下，你手头很可能有一个打开的数据库，它可能已损坏，也可能未损坏，并且可能可由 IDA 修复，也可能无法修复。SDK 提供了三个函数，你可以使用它们来绕过这个问题。可以调用 `show_wait_box` 函数来显示一个对话框，该对话框显示消息 *请稍候 . . .* 以及一个“取消”按钮。你可以定期调用 `wasBreak` 函数来测试用户是否按下了“取消”按钮。这种方法的优点是，当调用 `wasBreak` 时，IDA 会趁机更新其用户界面，并且它让你的插件有机会决定是否应停止正在进行的处理。无论如何，你必须调用 `hide_wait_box` 来从显示中移除“等待”对话框。

不要试图在你的插件中别出心裁，让你的 `PLUGIN.run` 函数创建一个新线程来处理插件内的处理。IDA 不是线程安全的。没有到位的锁定机制来同步对 IDA 使用的许多全局变量的访问，也没有任何锁定机制来确保数据库事务的原子性。换句话说，如果你确实创建了一个新线程，并且在该线程内使用 SDK 函数修改数据库，你可能会损坏数据库，因为 IDA 可能正在对数据库进行自己的修改，而这些修改与你的尝试更改冲突。

记住这些限制，对于大多数插件而言，插件执行的大部分工作将在 `PLUGIN.run` 中实现。在我们先前初始化的 `PLUGIN` 对象的基础上，`PLUGIN.run` 的一个最小（且无聊）实现可能如下所示：

```cpp
void idaapi idabook_plugin_run(int arg) {
    msg("idabook plugin activated!\n");
}
```

每个插件都可以使用 C++ 和 IDA API。通过将插件与适当的平台特定库链接，可以获得额外功能。例如，为在 Windows 版本的 IDA 上运行而开发的插件可以使用完整的 Windows API。要执行比向输出窗口打印消息更有趣的操作，你需要

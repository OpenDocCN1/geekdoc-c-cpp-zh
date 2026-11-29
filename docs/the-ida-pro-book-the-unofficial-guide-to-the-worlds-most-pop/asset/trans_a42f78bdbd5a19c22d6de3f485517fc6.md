
以及标志（extfunc_flags），用于指示是否需要打开数据库，或者该函数是否永不返回。
下面的函数用作插件的初始化函数，它通过创建我们正在设计的新 IDC 函数来完成整个过程：

```c
int idaapi init(void) {
  static const char idc_str_args[] = { VT_STR2, 0 };
  set_idc_func_ex("CreateNetnode", idc_create_netnode, idc_str_args, 0);
  return PLUGIN_KEEP;
}
```

该函数创建新的 IDC 函数 CreateNetnode，并将其映射到我们的实现函数 idc_create_netnode (1)。新 IDC 函数的参数被指定为单个 string 类型（VT_STR2）的参数 (2)。
真正实现在 CreateNetnode 行为的函数如下所示：

```c
/*
 * native implementation of CreateNetnode. Returns the id of the new netnode
 * this id can be used with all of the existing IDC Array functions.
 */
static error_t idaapi idc_create_netnode(idc_value_t *argv, idc_value_t *res)
{
  res->vtype = VT_LONG;            //result type is a netnode index (1)
  if ( argv[0].vtype == VT_STR2 ) { //verify we have the proper input type (2)
    netnode n(argv[0].c_str(), 0, true); //create the netnode (3)
    res->num = (nodeidx_t)n;       //set the result value (4)
  }
  else {
    res->num = -1;                 //if the user supplies a bad argument we fail (5)
  }
  return eOk;
}
```

该函数的两个参数分别表示输入参数数组（argv），其中包含传给 CreateNetnode 的所有参数（在本例中应当只有一个），以及一个用于接收我们所实现的 IDC 函数结果的输出参数（res）。SDK 数据类型 idc_value_t 表示单个 IDC 值。该数据类型中的字段指示该值当前所表示的数据类型以及该值的当前内容。函数首先指定 CreateNetnode 返回一个 long（VT_LONG）值 (1)。由于 IDC 变量是无类型的，我们必须在内部指明该变量在任意给定时刻所持有的是哪种类型的值。接下来，函数验证 CreateNetnode 的调用者是否提供了一个 string 类型（VT_STR2）的参数 (2)。如果提供了有效参数，就会用给定的名称创建一个 netnode (3)。生成的 netnode 索引号将作为 CreateNetnode 函数的结果返回给调用者 (4)。在本例中，结果类型是整数值，因此结果被存入 res->num 字段。如果结果类型是字符串，我们就需要调用 res->set_string 来设置结果的字符串值。如果用户未能提供字符串参数，函数就会失败并返回无效的 netnode 索引 -1 (5)。

我们使用下面的函数和 PLUGIN 结构来完成这个插件：

```c
void idaapi term(void) { } //nothing to do on termination
void idaapi run(int arg) { } //nothing to do and no way to activate
```

```c
plugin_t PLUGIN = {
  IDP_INTERFACE_VERSION,
  //This plugin loads at IDA startup, does not get listed on the Edit>Plugins menu
  //and modifies the database
  PLUGIN_FIX | PLUGIN_HIDE | PLUGIN_MOD, // plugin flags
  init, // initialize
  term, // terminate this pointer may be NULL.
  run, // invoke plugin
  "", // long comment about the plugin
  "", // multiline help about the plugin
  "", // the preferred short name of the plugin
  "" // the preferred hotkey to run the plugin
};
```

这个插件的诀窍在于，它在 IDA 启动时加载（PLUGIN_FIX），并且由于没有被添加到 Edit ▶ Plugins 菜单中，因此对用户保持隐藏（PLUGIN_HIDE）(5)。该插件会为所有数据库保留在内存中，所有初始化工作都在插件的 init 函数中完成。因此，插件在其 run 方法中无事可做。

这个插件安装完成后，IDC 程序员就可以使用 netnode 的名称访问 IDA 数据库中的任何具名 netnode，如下所示：

```c
auto n, val;
n = CreateNetnode("$ imports"); //no $ idc_array prefix will be added
val = GetArrayElement(AR_STR, n, 0); //get element zero
```

有关使用 SDK 与 IDC 交互的更多信息包含在 expr.lpp 头文件中。

## 插件用户界面选项

本书并不假装自己是一本用户界面开发指南。然而，插件需要与 IDA 用户交互以请求或显示信息的情况有很多。除了第 16 章中提到的 API 的 askxxx 函数之外，还有几个更复杂的函数可通过 IDA API 用于用户交互。对于更大胆的插件作者而言，值得记住的是：为 IDA 的 GUI 版本开发的插件还可以完全访问各种 GUI 库（Qt 或 Windows Native）中提供的用户界面函数。通过使用这些函数，几乎可以在插件中使用任何类型的图形界面元素。

除了 SDK 的 asXXXX 接口函数之外，使用 SDK 构建用户界面元素的事情就变得更具挑战性了。原因之一是，SDK 试图提供一个通用的编程接口，以完成向用户显示 GUI 元素并接受用户输入这一相当复杂的任务。

## 使用 SDK 的选择器对话框

我们将讨论的前两个函数名为 choose 和 choose2。这两个函数以及用于控制其行为的各种常量，都在 *kernwin.hpp* 中声明。每个函数的用途都是向用户显示一个数据元素列表，并要求用户从列表中选择一个或多个项目。由于 choose 函数要求你指定用于生成选择器窗口中每行文本的格式化函数，因此它们几乎能够显示任何类型的数据。这两个函数的区别在于，choose 显示单列列表，而 choose2 能够显示多列列表。在下面的示例中，我们演示了这些函数最简单的形式，它们依赖于许多默认参数。如果你想探究 choose 和 choose2 的全部能力，请查阅 *kernwin.hpp*。

要向用户显示单列信息，choose 函数最简单的形式在省略默认参数后可归结为如下形式：

```c
ulong choose(void *obj,
            int width,
            ulong (idapi *sizer)(void *obj),
            char * (idapi *getline)(void *obj, ulong n, char *buf),
            const char *title);
```

这里，*obj* 参数是指向要显示的数据块的指针，*width* 是在选择器窗口中要使用的期望列宽。*sizer* 参数是一个指针，指向一个能够解析 *obj* 所指向的数据并返回显示该数据所需行数的函数。*getline* 参数是一个指针，指向一个能从 *obj* 中选出单个项目并生成其字符字符串表示的函数。请注意，*obj* 指针可以指向任何类型的数据，只要 *sizer* 函数能够解析该数据以确定显示数据所需的行数，并且只要 *getline* 函数能够使用整数索引定位特定的数据项并生成该数据项的字符字符串表示。*title* 参数指定生成的 chooser 对话框中使用的标题字符串。*choose* 函数返回用户所选项目的索引号（1...n），如果用户取消了对话框则返回零。清单 17-2 中的代码虽然并不十分激动人心，但它摘自一个演示 choose 函数用法的插件。

```c
#include <kernwin.hpp>

// The sample data to be displayed
int data[] = { 0xdeadbeef, 0xcafebabe, 0xfeedface, 0};

// this example expects obj to point to a zero
// terminated array of non-zero integers.
ulong idaapi idabook_sizer(void *obj) {
    int *p = (int*)obj;
    int count = 0;
    while (*(p++)) count++;
    return count;
}

/* obj In this example obj is expected to point to an array of integers
 * n indicates which line (1..n) of the display is being formatted.
 * if n is zero, the header line is being requested.
 * buf is a pointer to the output buffer for the formatted data. IDA will
 *   call this with a buffer of size MAXSTR (1024).
 */
char * idaapi idabook_getline(void *obj, ulong n, char *buf) {
    int *p = (int*)obj;
    if (n == 0) { // This is the header case
        qstrncpy(buf, "Value", strlen("Value") + 1);
    } else { // This is the data case
        qsnprintf(buf, 32, "%X0X8.X", p[n - 1]);
    }
    return buf;
}

void idaapi run(int arg) {
    int choice = choose(data, 16, idabook_sizer, idabook_getline,
                        "IDAbook Choose");
    msg("The user's choice was %d\n", choice);
}
```

## 清单 17-2：choose 函数的使用示例

从清单 17-2 中激活该插件，会得到图 17-4 所示的选择器对话框。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_360_0.png)

## 图 17-4：选择器对话框示例


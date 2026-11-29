

`xrefblk_t` 的成员函数用于初始化该结构并执行迭代，而数据成员用于访问有关最后检索到的交叉引用的信息。`first_from` 和 `first_to` 函数所需的 flags 值决定应返回哪种类型的交叉引用。`flags` 参数的合法值包括以下内容（来自 `xref.hpp`）：

```c
#define XREF_ALL      0x00        // return all references
#define XREF_FAR      0x01        // don't return ordinary flow xrefs
#define XREF_DATA     0x02        // return data references only
```

请注意，没有任何标志值会将返回的引用限制为仅代码引用。如果你对代码交叉引用感兴趣，则必须将 `xrefblk_t` 的 type 字段与特定的交叉引用类型（例如 `fl_CN`）进行比较，或者测试 `iscode` 字段以确定最后返回的交叉引用是否为代码交叉引用。

下面修改后的 `list_callers` 函数版本演示了 `xrefblk_t` 迭代结构的使用。

```c
void list_callers(char *bad_func) {
    char name_buf[MAXNAMELEN];
    ea_t func = get_name_ea(BADADDR, bad_func);
    if (func == BADADDR) {
        warning("Sorry, %s not found in database", bad_func);
    }
    else {
        xrefblk_t xr;
        for (bool ok = xr.first_to(func, XREF_ALL); ok; ok = xr.next_to()) {
            if (xr.type != fl_CN && xr.type != fl_CF) continue;
            char *name = get_func_name(xr.from, name_buf, sizeof(name_buf));
            if (name) {
                msg("%s is called from 0x%x in %s\n", bad_func, xr.from, name);
            }
            else {
                msg("%s is called from 0x%x\n", bad_func, xr.from);
            }
        }
    }
}
```

通过使用 `xrefblk_t`，我们现在有机会检查迭代器返回的每个交叉引用的类型，并决定它是否对我们有趣。在此示例中，我们只是忽略任何与函数调用无关的交叉引用。我们没有使用 `xrefblk_t` 的 `iscode` 成员，因为除了调用交叉引用之外，`iscode` 对于跳转和普通流交叉引用也为真。因此，仅 `iscode` 并不能保证当前交叉引用与函数调用有关。

## 摘要

本章所述的函数和数据结构只是触及了 IDA API 的表层。对于所描述的每个功能类别，都存在更多执行更专门任务的 API 函数，并且它们对数据库各种元素的控制比使用 IDC 所能实现的要精细得多。在接下来的章节中，我们将介绍构建插件模块、加载器模块和处理器模块的细节，并将继续扩展我们对 SDK 功能的介绍。

# 17

# IDA 插件架构

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_340_0.png)

在接下来的几章中，我们将介绍使用 IDA SDK 可以构建的模块类型。我们还将讨论新功能（自 IDA 5.7 起），这些功能允许使用 IDA 的一种脚本语言来开发相同类型的模块。无论你是否打算创建自己的插件，对插件的基本了解都会大大提升你使用 IDA 的体验。可以说，为 IDA 开发的第三方软件大多以插件的形式分发。在本章中，我们将通过讨论 IDA 插件的目的，以及构建、安装和配置它们的方法，开始探索 IDA 模块。

插件最好被描述为 IDA 脚本的编译后等价物，尽管它们更强大。插件通常与热键和/或菜单项关联，并且通常只有在打开数据库后才可访问。单个插件可能是通用的，适用于各种各样的二进制文件类型和处理器架构，或者它们可能非常专用，设计为仅与特定文件格式或处理器类型一起使用。在所有情况下，由于是编译模块，插件可以完全访问 IDA API，并且通常可以执行比仅使用脚本所能完成的复杂得多的任务。

### 编写插件

所有 IDA 模块（包括插件）都实现为适合插件预期运行平台的共享库组件。在 IDA 的模块化架构下，模块不需要导出任何函数。相反，每种模块类型必须导出特定类的变量。对于插件而言，这个类称为 `plugin_t`，定义在 SDK 的 *loader.hpp* 文件中。

> **不断演进的 IDA API**
>
> 自 SDK 4.9 以来，Hex-Rays 一直努力在 IDA 各版本之间尽量减少对现有 API 函数的更改。这一政策的一个结果是，来自较旧版本 IDA 的二进制插件通常可以直接复制到较新的 IDA 安装中并继续正常工作。尽管如此，IDA 的 API 随着每个新版本的发布而增长，引入了新函数和新选项，以利用 IDA 不断扩展的功能列表。随着 SDK 的演进，Hex-Rays 选择弃用偶尔出现的 API 函数。当某个函数（或任何其他符号）被弃用时，Hex-Rays 会将其移入一个由对 `NO_OBSOLETE_FUNCS` 宏的*测试*所界定的代码块中。如果你希望确保你的插件（或其他模块）没有使用任何已弃用的函数，你应该在包含任何 SDK 头文件之前定义 `NO_OBSOLETE_FUNCS`。

为了理解如何创建插件，你必须首先理解 *plugin_t* 类及其组成数据字段（该类没有成员函数）。*plugin_t* 类的布局如下所示，注释取自 *loader.hpp*：

```c
class plugin_t {
public:
    int version; // Should be equal to IDP_INTERFACE_VERSION
    int flags; // Features of the plugin
    int (idapi*) init(); // Initialize plugin
    void (idapi*) term(); // Terminate plugin. This function will be
    // called when the plugin is unloaded. May be NULL.
    void (idapi*) run(int arg); // Invoke plugin
    char *comment; // Long comment about the plugin
    char *help; // Multiline help about the plugin
    char *wanted_name; // The preferred short name of the plugin
    char *wanted_hotkey; // The preferred hotkey to run the plugin
};
```

每个插件都必须导出一个名为 `PLUGIN` 的 `plugin_t` 对象。导出你的 `PLUGIN` 对象由 *loader.hpp* 处理，这使你负责声明和初始化实际对象。由于成功创建插件依赖于正确初始化此对象，我们在此描述每个成员的用途。请注意，即使你更倾向于利用 IDA 新的脚本化插件功能，你仍然需要熟悉这些字段中的每一个，因为它们在脚本化插件中也会被使用。

- **version**
  此成员指示用于构建插件的 API 的版本号。它通常设置为常量 `IDP_INTERFACE_VERSION`，该常量声明在 `idp.hpp` 中。自 API 在 SDK 4.9 版本中标准化以来，该常量的值一直没有改变。此字段的原始意图是防止使用较早版本 SDK 创建的插件被加载到使用较新版本 SDK 构建的 IDA 版本中。

- **flags**
  此字段包含各种标志，指示 IDA 在不同情况下应如何处理插件。这些标志使用 `loader.hpp` 中定义的 `PLUGIN_XXX` 常量的按位组合来设置。对于许多插件，将此字段赋值为零就足够了。请参阅 `loader.hpp` 了解每个标志位的含义。

- **init**
  这是 `plugin_t` 类中包含的三个函数指针中的第一个。此特定成员是指向插件初始化函数的指针。该函数不接受参数并返回一个 `int`。IDA 调用此函数，为你的插件提供被加载的机会。插件的初始化在“插件初始化”一节中讨论，见第 320 页。

- **term**
  此成员是另一个函数指针。当你的插件被卸载时，IDA 会调用关联的函数。该函数不接受参数且不返回值。此函数的目的是在 IDA 卸载插件之前执行插件所需的任何清理任务（释放内存、关闭句柄、保存状态等）。如果你的插件在被卸载时没有要执行的操作，此字段可以设置为 `NULL`。

- **run**
  此成员指向每当用户激活（通过热键、菜单项或脚本调用）你的插件时应调用的函数。此函数是任何插件的核心，因为用户与插件关联的行为就是在这里定义的。这是与脚本化行为最相似的函数。该函数接收一个整型参数（稍后将在“插件执行”一节中讨论，见第 322 页）并且不返回任何内容。

- **comment**
  此成员是指向充当插件注释的字符字符串的指针。IDA 不会直接使用它，因此可以安全地将其设置为 `NULL`。


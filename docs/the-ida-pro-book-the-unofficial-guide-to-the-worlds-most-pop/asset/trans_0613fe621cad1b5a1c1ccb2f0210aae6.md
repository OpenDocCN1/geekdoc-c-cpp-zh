
```class ExampleClass {
  ExampleClass(x, y) {   //constructor
    this.a = x;          //all ExampleClass objects have data member a
    this.b = y;          //all ExampleClass objects have data member b
  }
  ~ExampleClass() {     //destructor
  }
  foo(x) {
    this.a = this.a + x;
  }
  //...  other member functions as desired
};
```

```static main() {
  ExampleClass ex;
  auto ex = ExampleClass(1, 2);  //reference variables are initialized by assigning
                                  //the result of calling the class constructor
  ex.foo(10);    //dot notation is used to access members
  ex.z = "string";  //object ex now has a member z, BUT the class does not
```

有关 IDC 类及其语法的更多信息，请参阅 IDA 内置帮助文件中的相应章节。

## IDC 程序

对于任何需要超过几条 IDC 语句的脚本应用，你可能想要创建一个独立的 IDC 程序文件。除此之外，将脚本保存为程序可以让你获得一定程度的持久性和可移植性。

IDC 程序文件要求你使用用户自定义函数。至少，你必须定义一个名为 main 且不接受参数的函数。在大多数情况下，你还会希望包含文件 idc.idc，以便引入其中包含的有用宏定义。以下清单详细说明了一个最小 IDC 程序文件的组成部分：

```
#include <idc.idc>    // useful include directive
//declare additional functions as required
static main() {
  //do something fun here
}
```

IDC 识别以下 C 风格预处理指令：

- `#include <file>`
  - 将指定文件包含到当前文件中。
- `#define <name> [optional value]`
  - 创建一个名为 name 的宏，并可选择为其赋予指定值。IDC 预定义了许多宏，可用于测试脚本执行环境的各个方面。这些宏包括 _NT_、_LINUX_、_MAC_、_GUL_ 和 _TXT_ 等。有关这些符号和其他符号的更多信息，请参阅 IDA 帮助文件中的 _预定义符号_ 部分。
- **#ifdef** _name_
  - 测试指定名称的宏是否存在，并在该宏存在时选择性地处理其后的任何语句。
- **#else**
  - 可选地与 **#ifdef** 结合使用，以在指定名称的宏不存在时提供另一组要处理的语句。
- **#endif**
  - 这是 **#ifdef** 或 **#ifdef/#else** 块所必需的终止符。
- **#undef** _name_
  - 删除指定名称的宏。

### IDC 中的错误处理

没有人会称赞 IDC 的错误报告能力。运行 IDC 脚本时，你可能会遇到两类错误：解析错误和运行时错误。

*解析错误* 是那些阻止程序被执行的错误，包括语法错误、引用未定义变量以及向函数提供错误数量的参数等。在解析阶段，IDC 只报告它遇到的第一个解析错误。在某些情况下，错误消息会正确指出错误的位置和类型（*helloworld.idc*：20：缺少分号），而在其他情况下，错误消息不提供真正的帮助（*靠近 <END> 的语法错误*）。解析期间只报告遇到的第一个错误。因此，在一个有 15 个语法错误的脚本中，你可能需要运行脚本 15 次才能被告知每个错误。

*运行时错误* 通常比解析错误遇到的频率低。遇到时，运行时错误会导致脚本立即终止。运行时错误的一个例子是尝试调用一个未定义的函数，而该函数在脚本最初解析时由于某种原因未被检测到。另一个问题出现在执行时间过长的脚本上。一旦脚本启动，如果它无意中陷入无限循环，或者执行时间比你愿意等待的时间更长，就没有简单的方法终止脚本。一旦脚本执行超过两到三秒，IDA 会显示图 15-4 所示的对话框。

这个对话框是你终止无法正常终止的脚本的唯一手段。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_283_0.png)

图 15-4：脚本取消对话框

调试是 IDC 的另一个弱点。除了大量使用输出语句外，没有办法调试 IDC 脚本。随着 IDA 5.6 引入异常处理（try/catch），确实可以构建更健壮的脚本，使其能够按你的选择优雅地终止或继续。

### IDC 中的持久数据存储

也许你是那种好奇的人，不相信我们会充分介绍 IDA 的脚本功能，于是跑去看 IDA 帮助系统对这个主题有什么说法。如果是这样，欢迎回来；如果不是，我们感谢你一直坚持读到这里。无论如何，在这个过程中你可能已经获得了某种说法，声称 IDC 实际上支持数组，如果是这样，你必定在质疑这本书的质量。我们恳请你给我们一个机会来澄清这个潜在的困惑。

如前所述，IDC 不支持传统意义上的数组，即声明一大块存储空间，然后使用下标表示法访问该块中的各个项目。然而，IDA 关于脚本的文档确实提到了所谓的全局持久数组。IDC 全局数组最好被理解为持久命名的对象。这些对象恰好是稀疏数组。6 全局数组存储在 IDA 数据库中，并在脚本调用和 IDA 会话之间保持持久。数据通过将索引和要存储在数组指定索引处的数据值指定来存储在全局数组中。数组中的每个元素可以同时保存一个整数值和一个字符串值。IDC 的全局数组不提供存储浮点值的方法。

**注意** *对于过于好奇的人，IDA 用于存储持久数组的内部机制称为 netnode。虽然接下来描述的数组操作函数提供了对 netnode 的抽象接口，但使用 IDA SDK 可以访问更底层的 netnode 数据，IDA SDK 与 netnode 一起在第 16 章中讨论。*

与全局数组的所有交互都通过使用专门用于数组操作的 IDC 函数来完成。这些函数的说明如下：

`long CreateArray(string name)`

此函数创建一个具有指定名称的持久对象。返回值是整数句柄，后续访问数组时都需要它。如果指定名称的对象已存在，返回值为 -1。

`long GetArrayId(string name)`

数组创建后，后续对数组的访问必须通过整数句柄进行，该句柄可以通过查找数组名称获得。此函数的返回值是整数句柄，用于后续与数组的所有交互。如果指定名称的数组不存在，返回值为 -1。

6. 稀疏数组不一定为整个数组预分配空间，也不限于特定的最大索引。相反，当元素添加到数组时，数组元素的空间会按需分配。

**long SetArrayLong(long id, long idx, long value)**

将整数值存储到由 id 引用的数组中由 idx 指定的位置。成功时返回值为 1，失败时返回值为 0。如果数组 id 无效，操作将失败。

**long SetArrayString(long id, long idx, string str)**

将字符串值存储到由 id 引用的数组中由 idx 指定的位置。成功时返回值为 1，失败时返回值为 0。如果数组 id 无效，操作将失败。

**string or long GetArrayElement(long tag, long id, long idx)**

虽然根据要存储的数据类型，向数组存储数据有多个不同的函数，但从数组检索数据只有一个函数。此函数从指定数组（id）的指定索引（idx）检索整数值或字符串值。检索整数还是字符串由 tag 参数的值决定，该参数必须是常量 AR_LONG（检索整数）或 AR_STR（检索字符串）之一。

**long DelArrayElement(long tag, long id, long idx)**

从指定数组中删除指定数组位置的内容。tag 的值决定删除与指定索引关联的整数值还是字符串值。

**void DeleteArray(long id)**

删除由 id 引用的数组及其所有关联内容。数组一旦创建，即使脚本终止后仍会继续存在，直到调用 DeleteArray 将其从创建它的数据库中移除。

**long RenameArray(long id, string newname)**

将由 id 引用的数组重命名为 newname。成功返回 1，操作失败返回 0。

全局数组的可能用途包括模拟全局变量、模拟复杂数据类型，以及提供跨脚本调用的持久存储。脚本的全局变量通过在脚本开始时创建全局数组并将全局值存储在该数组中来模拟。这些全局值可以通过将数组句柄传递给需要访问这些值的函数来共享，也可以通过要求任何需要访问的函数对所需数组执行名称查找来共享。

存储在 IDC 全局数组中的值在脚本所执行数据库的生命周期内持续存在。你可以通过检查 CreateArray 函数的返回值来测试数组是否存在。如果存储在数组中的值仅适用于脚本的特定一次调用，则应在脚本终止前删除该数组。删除数组可确保没有全局值从脚本的一次执行延续到同一脚本的后续执行。

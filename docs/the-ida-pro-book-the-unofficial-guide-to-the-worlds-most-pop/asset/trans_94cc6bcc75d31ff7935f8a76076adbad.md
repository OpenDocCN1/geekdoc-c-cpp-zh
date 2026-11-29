

为了了解如何使用 IDA SDK 中可用的函数来完成你想要的任务。以清单 16-6 中的代码为例，我们可以编写出如下函数：

```c
void idaapi extended_plugin_run(int arg) {
  func_t *func = get_func(get_screen_ea());   //get function at cursor location
  msg("Local variable size is %d\n", func->frsize);
  msg("Saved regs size is %d\n", func->frregs); //get pointer to stack frame
  struct_t *frame = get_frame(func);
  if (frame) {
    size_t ret_addr = func->frsize + func->frregs;    //offset to return address
    for (size_t m = 0; m < frame->memqty; m++) {    //loop through members
      char fname[1024];
      get_member_name(frame->members[m].id, fname, sizeof(fname));
      if (frame->members[m].soff < func->frsize) {
        msg("Local variable ");
        msg("%s is at frame offset %x\n", fname, frame->members[m].soff);
      }
      else if (frame->members[m].soff > ret_addr) {
        msg("Parameter ");
        msg("%s is at frame offset %x\n", fname, frame->members[m].soff);
      }
      if (frame->members[m].soff == ret_addr) {
        msg("%s is the saved return address\n", fname);
      }
    }
  }
}
```

使用这个函数，我们现在就拥有了一个插件的核心，该插件每次被激活时都会转储当前所选函数的栈帧信息。

## 构建你的插件

在 Windows 上，插件是有效的 DLL 文件（恰好使用 .php 或 .pg4 扩展名），而在 Linux 和 Mac 上，插件是有效的共享对象文件（分别使用 .plX.php4 或 .pmX.pm64 扩展名）。构建插件可能是一件棘手的事情，因为你必须把所有构建设置都弄对，否则构建过程几乎肯定会失败。SDK 包含若干示例插件，每个都带有自己的 makefile。这些 makefile 在创建时都是以 Borland 的 Windows 构建工具为出发点的。当你希望使用不同的工具链或在不同的平台上构建时，这会带来一些挑战。SDK 中附带的 `install_xxx.txt` 文件讨论了使用 `SDKDIR/bin/idamake.pl` 配合 GNU make 和 gcc 来构建插件。`idamake.pl` 的目的是从 Borland 风格的 makefile 生成 GNU make 风格的 makefile，然后调用 GNU make 来构建插件。

我们构建插件的首选是使用简化版 makefile 配合 GNU 工具（在 Windows 上通过 MinGW）。清单 17-1 中的简化 makefile 可以很容易地改用于你自己的插件项目：

```makefile
#Set this variable to point to your SDK directory
IDA_SDK=../..
PLATFORM=$(shell uname | cut -f 1 -d _)
ifeq "$(PLATFORM)" "MINGW32"
IDA=$(HOME)/ida
endif

#Set this variable to the desired name of your compiled plugin
PROC=idabook_plugin
ifeq "$(PLATFORM)" "MINGW32"
PLATFORM_CFLAGS=-D_NT_ -D__IDP_ -DWIN32 -Os -fno-rtti
PLATFORM_LDFLAGS=-shared -s
LIBDIR=$(shell find ../../ -type d | grep -E "(lib|lib)/gcc.w32")
ifeq ($(strip $(LIBDIR)),)
LIBDIR=../../lib/x86_win_gcc_32
endif
IDALIB=$(LIBDIR)/ida.a
PLUGIN_EXT=.ply
else ifeq "$(PLATFORM)" "Linux"
PLATFORM_CFLAGS=-D_LINUX
PLATFORM_LDFLAGS=-shared -s
IDALIB=-llda
IDADIR=$$(IDA)
PLUGIN_EXT=.plx
else ifeq "$(PLATFORM)" "Darwin"
PLATFORM_CFLAGS=-D_MAC
PLATFORM_LDFLAGS=-dynamiclib
IDALIB=-llda
IDADIR=$$(IDA)/idaq.app/Contents/MacOs
PLUGIN_EXT=.pmc
endif
#Platform specific compiler flags
CFLAGS=-Wextra -Os $(PLATFORM_CFLAGS)
#Platform specific ld flags
LDFLAGS=$(PLATFORM_LDFLAGS)
#Specify any additional libraries that you may need
EXTRALIBS=

# Destination directory for compiled plugins
OUTDIR=$(IDA_SDK)bin/plugins/

#list out the object files in your project here
OBJS=idabook_plugin.o

BINARY=$(OUTDIR)$(PROC)$(PLUGIN_EXT)

all: $(OUTDIR) $(BINARY)

clean:
        -@rm *.o
        -@rm $(BINARY)

$(OUTDIR):
        -@mkdir -p $(OUTDIR)

CC=g++
INC=-I$(IDA_SDK)include/

%.o: %.cpp
        $(CC) -c $(CFLAGS) $(INC) $< -o $@

LD=g++

$(BINARY): $(OBJS)
        $(LD) $(LDFLAGS) -o $@ $(OBJS) $(IDADIR) $(IDALIB) $(EXTRALIBS)

#change idabook_plugin below to the name of your plugin, make sure to add any
#additional files that your plugin is dependent on
idabook_plugin.o: idabook_plugin.cpp
```

*清单 17-1：IDA 插件的示例 makefile*

前面的 makefile 使用 uname 命令来确定它运行所在的平台，并相应地配置一些构建标志。可以通过把相关目标文件的名称追加到 $OBJS 变量以及 makefile 的末尾，来向插件项目添加额外的源文件。如果你的插件需要额外的库，你应该在 $EXTRALIBS 中指定库名。$IDA_SDK 变量用于指定 <SDKDIR> 的位置，$IDA_SDK 可以指定为绝对路径或相对路径。在本例中，$IDA_SDK 被指定为相对路径，表示 <SDKDIR> 位于插件目录上方两级目录处。这与把插件项目放在 <SDKDIR>/plugins 之内（本例中为 <SDKDIR>/plugins/idabook_plugin）的做法是一致的。如果你选择把插件的项目目录放在相对于 <SDKDIR> 的其他位置，你必须确保 $IDA_SDK 能正确指向 <SDKDIR>。最后，前面的示例被配置为把成功编译的插件存放在 <SDKDIR>/bin/plugins 中。重要的是要理解，成功编译一个插件并不一定会安装该插件。我们将在下一节介绍插件的安装。

在 *install_visual.txt* 中讨论了使用 Microsoft 的 Visual C++ Express 来构建 IDA 模块。要使用 Visual Studio 2008 从头创建一个项目，请执行以下步骤：

-   1. 选择 **文件 ▸ 新建 ▸ 项目**，打开图 17-1 所示的新建项目对话框。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_352_0.png)

*图 17-1：Visual Studio 新建项目创建对话框*

-   2. 将项目类型指定为 **Visual C++/Win32**，选择 **Win32 项目** 模板，并为你的项目提供名称和位置。我们通常会在 `<SDKDIR>\plugins` 目录内创建新的插件项目，以便把所有插件归置在一起。当你单击 **确定** 时，会出现 Win32 应用程序向导。单击 **下一步** 进入应用程序设置步骤，然后将应用程序类型设置为 **DLL**，将附加选项设置为 **空项目**，再单击 **完成**，如图 17-2 所示。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_352_1.png)

*图 17-2：Visual Studio Win32 应用程序向导*

-   3. 一旦项目的基本框架创建完成，你必须再配置一些额外的设置。在 Visual Studio 2008 中，通过 项目 ▶ 属性 访问项目属性，这会弹出图 17-3 所示的对话框。只有在向项目中添加了源文件之后（无论是添加并编辑一个新文件，还是添加一个已有文件），C/C++ 配置选项才可用。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_353_0.png)

*图 17-3：Visual Studio 项目属性对话框*

需要修改的设置散布在对话框左侧的“配置属性”部分中。图 17-3 展示了在整个项目中设置属性的方式。对于在对话框左半部分选中的每个属性类别，对话框右半部分会显示一个可配置属性的列表。注意，属性类别是以层次结构方式组织的。属性通过文件选择控件、单行编辑控件、多行编辑控件或下拉列表选择控件进行编辑。表 17-1 详细列出了创建插件项目时必须编辑的属性。

注意，Visual Studio 允许你为项目的 Debug 和 Release 版本指定单独的配置选项（见图 17-3 左上角）。如果你打算构建插件的 Debug 和 Release 两个版本，务必确保你已在两种配置中都修改了属性。或者，你可以通过从“配置”下拉列表（位于属性对话框左上角）中选择“所有配置”来节省一些时间，这样你的属性更改将应用于所有构建配置。


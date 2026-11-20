

向窗口类添加附加信息和元素。我们还可以通过使用按位或运算符（|）组合两个或多个窗口样式。所有窗口类样式均以 CS_ 开头，并且定义在头文件 windows.h 中。以下是 style 属性使用的不同窗口类样式列表：

| 样式值 | 描述 |
| :--- | :--- |
| CS_BYTEALIGNCLIENT | 它在水平方向上按字节边界对齐窗口客户区。 |
| CS_BYTEALIGNWINDOW | 它在水平方向上按字节边界对齐窗口。 |
| CS_CLASSDC | 它将一个设备上下文与同一类的所有窗口关联。 |
| CS_DBLCLKS | 它向窗口发送双击消息。 |
| CS_GLOBALCLASS | 它指定窗口类是应用程序全局类。 |
| CS_HREDRAW | 当客户区的水平大小发生变化时，它会重绘窗口。 |
| CS_NOCLOSE | 它禁用窗口菜单上的关闭选项。 |
| CS_OWNDC | 它为类中的每个窗口分配一个唯一的设备上下文。 |
| CS_PARENTDC | 它将子窗口的裁剪矩形设置为与父窗口相同，以便子窗口可以在父窗口上绘图。 |
| CS_SAVEBITS | 它将被该类另一个窗口包围的屏幕图像部分保存为位图。 |
| CS_VREDRAW | 当客户区的垂直大小发生变化时，它会重绘窗口。 |

### lpfnWndProc

它是指向窗口过程的指针。结构的此属性或成员获取应用程序用于消息处理的窗口过程的名称。此属性承担窗口的所有任务。

### cbClsExtra

此属性指定在窗口类结构之后要分配的额外字节数。它也可以设置为 NULL 或 0。

### cbWndExtra

此属性指定在窗口实例之后要分配的额外字节数。它也可以设置为 NULL 或 0。

### hInstance

它是包含类窗口过程的实例句柄。它不能设置为 NULL。

### hIcon

它是类图标的句柄。当窗口最小化时，将使用此图标。如果将此成员设置为 NULL，则系统为窗口提供默认图标。

### hCursor

它是类光标的句柄。此属性为应用程序窗口定义光标。如果将此属性设置为 NULL，则应用程序会为应用程序窗口设置默认光标。

### hbrBackground

它是窗口类背景画刷的句柄。此属性可以是物理画刷的句柄，也可以是颜色值。颜色值必须从以下标准颜色列表中选择。每个颜色值均以 COLOR_ 开头。如果要为此属性或结构成员提供颜色值，则首先必须将颜色值转换为 HBRUSH 类型：

| COLOR_ACTIVEBORDER | COLOR_ACTIVECAPTION |
| :--- | :--- |
| COLOR_APPWORKSPACE | COLOR_BACKGROUND |
| COLOR_BTNFACE | COLOR_BTNSHADOW |
| COLOR_BTNTEXT | COLOR_GRAYTEXT |
| COLOR_CAPTIONTEXT | COLOR_HIGHLIGHT |
| COLOR_HIGHLIGHTTEXT | COLOR_INACTIVEBORDER |
| COLOR_INACTIVECAPTION | COLOR_MENU |
| COLOR_MENUTEXT | COLOR_SCROLLBAR |
| COLOR_WINDOW | COLOR_WINDOWFRAME |
| COLOR_WINDOWTEXT | |

### lpszMenuName

它是指向以空字符结尾的字符串的指针，用于指定类菜单的名称。如果不想使用菜单，则将此属性的值设置为 0 或 NULL。

### lpszClassName

它是指向以空字符结尾的字符串的指针。此属性指定窗口类名称。类名称可以是使用 RegisterClass() 函数或 RegisterClassEx() 函数注册的任何名称。

### hIconSm

它是与窗口类关联的小图标的句柄。如果不想使用小图标，也可以将此属性设置为 NULL。

### The RegisterClass() 函数

此函数用于在初始化后注册窗口类。当我们声明窗口类并初始化窗口类的所有所需内容或属性时，则使用 RegisterClass() 函数注册该窗口类以供以后使用。此函数仅用于注册窗口类 WNDCLASS 结构。当我们想要通过 CreateWindow( ) 函数创建应用程序窗口时，则在注册后使用 WNDCLASS 结构来创建和初始化应用程序窗口。以下是其一般声明：

```
ATOM RegisterClass (CONST WNDCLASS *lpWndClass);
```

此函数接受一个参数 *lpWndClass。该参数是指向 WNDCLASS 结构的指针。当此函数成功执行并注册了窗口类时，它将返回一个类 ATOM，用于唯一标识正在注册的类；否则，它返回零。

### The RegisterClassEx() 函数

此函数用于在初始化后注册窗口类。当我们声明窗口类并初始化窗口类的所有所需内容或属性时，则使用 RegisterClassEx() 函数注册该类以供以后使用。此函数仅用于注册窗口类 WNDCLASSEX 结构。当我们想要通过 CreateWindow( ) 函数创建应用程序窗口时，则在注册后使用 WNDCLASSEX 结构来创建和初始化应用程序窗口。以下是其一般声明：

```
ATOM RegisterClassEx (CONST WNDCLASSEX *lpwcx);
```

此函数接受一个参数 *lpwcx。该参数是指向 WNDCLASSEX 结构的指针。当此函数成功执行并注册了窗口类时，它将返回一个类 ATOM，用于唯一标识正在注册的类；否则，它返回零。

### The LoadString() 函数

此函数用于从与指定模块关联的可执行文件加载字符串资源，并将字符串复制到缓冲区中。当 LoadString() 函数将字符串复制到缓冲区时，它会通过向字符串添加 NULL 字符来终止该字符串。以下是其一般声明：

```
int LoadString(HINSTANCE hInstance,
UINT uId,
LPCTSTR lpBuffer,
int nBufferMax);
```

此函数接受四个参数，例如 hInstance、uId、lpBuffer 和 nBufferMax。第一个参数 hInstance 是包含字符串资源的可执行文件所在模块的实例句柄。第二个参数 uId 指定要加载的字符串的整数标识符。第三个参数 lpBuffer 是指向接收字符串的缓冲区的指针。当 LoadString() 函数加载字符串值时，它会将字符串复制到此参数中。最后一个参数 nBufferMax 指定缓冲区的大小（以字节为单位）。当 LoadString() 函数成功执行时，它将返回复制到缓冲区中的字节数（ANSI 版本）或字符数（Unicode 版本），不包括终止 NULL 字符；否则，它返回零。

### The LoadIcon() 函数

此函数用于从与应用程序实例相关的可执行 (.EXE) 文件加载指定的图标资源。以下是其一般声明：

```
HICON LoadIcon(HINSTANCE hInstance,
LPCTSTR lpIconName);
```

此函数接受两个参数，例如 hInstance 和 lpIconName。第一个参数 hInstance 是包含要加载的图标的可执行文件所在模块的实例句柄。当我们想要加载标准图标时，必须将此参数设置为 NULL。第二个参数 lpIconName 是指向以空字符结尾的字符串的指针，该字符串包含要加载的图标资源的名称。lpIconName 参数采用以下预定义图标常量之一：

| 图标 | 描述 |
| :--- | :--- |
| IDI_APPLICATION | 它是默认应用程序图标。 |
| IDI_ERROR | 它是手形图标。 |
| IDI_HAND | 它与 IDI_ERROR 图标相同。 |
| IDI_INFORMATION | 它是星号图标。 |
| IDI_ASTERISK | 它与 IDI_INFORMATION 图标相同。 |
| IDI_QUESTION | 它是问号图标。 |
| IDI_WARNING | 它是感叹号图标。 |
| IDI_EXCLAMATION | 它与 IDI_WARNING 图标相同。 |
| IDI_WINLOGO | 它是 Windows 徽标图标。 |

### 返回值

当 LoadIcon() 函数成功执行时，它将返回指向已加载图标的句柄；否则，它返回 NULL 值。

### The LoadCursor 函数

此函数用于从与应用程序实例相关的可执行 (.EXE) 文件加载指定的光标资源。以下是其一般声明：

```
HCURSOR LoadCursor (HINSTANCE hInstance,
LPCTSTR lpCursorName);
```

此函数接受两个参数，例如 hInstance 和 lpCursorName。第一个参数 hInstance 是包含要加载的光标的可执行文件所在模块的实例句柄。第二个参数 lpCursorName 是指向以空字符结尾的字符串的指针，该字符串包含要加载的光标资源的名称。lpCursorName 参数采用以下预定义光标常量之一：

| 光标 | 描述 |
| :--- | :--- |
| IDC_APPSTARTING | 它是标准箭头和小型沙漏。 |
| IDC_ARROW | 它是标准箭头。 |
| IDC_CROSS | 它是准星。 |


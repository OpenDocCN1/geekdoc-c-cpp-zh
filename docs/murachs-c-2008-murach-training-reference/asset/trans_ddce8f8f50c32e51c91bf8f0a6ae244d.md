

## 使用 < 进行输入重定向

## Input.txt 文件的内容

- 100
- 112
- 32

## 控制台显示的输出

![](img/d01353d46586237b3644ce924377c2d1_556_0.png)

## 使用 >、>> 和 | 进行输出重定向

## 将输出重定向到 Output.txt 文件的 DOS 命令

![](img/d01353d46586237b3644ce924377c2d1_556_1.png)

## Output.txt 文件的内容

Fahrenheit: 100.00, Celsius: 37.78
Fahrenheit: 212.00, Celsius: 100.00
Fahrenheit: 32.00, Celsius: 0.00

## 将输出追加到 Output.txt 文件的 DOS 命令

![](img/d01353d46586237b3644ce924377c2d1_556_2.png)

## Output.txt 文件的内容

Fahrenheit: 100.00, Celsius: 37.78
Fahrenheit: 212.00, Celsius: 100.00
Fahrenheit: 32.00, Celsius: 0.00
Fahrenheit: 100.00, Celsius: 37.78
Fahrenheit: 212.00, Celsius: 100.00
Fahrenheit: 32.00, Celsius: 0.00

## 将输出通过管道传输到另一个程序的 DOS 命令

![](img/d01353d46586237b3644ce924377c2d1_556_3.png)

## 描述

- 可以使用文件重定向从文件向应用程序提供输入，将应用程序的输出存储到文件中，或将一个应用程序的输出用作另一个应用程序的输入。

## 如何开发使用旧版 C 和原生 C++ 代码的 C++ 2008 项目

在过去的几个主题中，你学习了如何使用 Visual Studio 命令提示符来创建和使用旧版 C、原生 C++ 和 C++ 2008 应用程序。但你也可以在本书中见过的 Windows 窗体项目中，将旧版 C 和原生 C++ 代码与 C++ 2008 代码一起使用。你还可以在 Visual Studio 控制台项目以及同时使用窗体和控制台的项目中使用旧版 C 和原生 C++ 代码。

## 如何创建控制台应用程序

使用 Visual Studio 时，可以创建托管和非托管控制台应用程序。由于非托管代码比托管代码速度更快，通常用于需要进行大量计算的应用程序。另一方面，当应用程序更需要可靠性时，通常使用托管代码。

图 19-10 显示了如何创建托管和非托管控制台应用程序。要创建非托管应用程序，通常从无文件的项目开始。然后，可以将现有源文件添加到项目，或添加新的源文件或头文件，然后复制粘贴现有代码或添加新代码。

如果创建托管控制台应用程序，新项目将包含标准源文件和头文件。然后，可以将现有代码复制粘贴到主源文件或添加的新头文件中。也可以向新文件或现有文件添加新代码。

## 如何创建 Windows 窗体应用程序

创建 Windows 窗体应用程序时，使用你在本书中学到的技术。然后，与托管控制台应用程序一样，可以将现有代码复制粘贴到主源文件或添加的新头文件中，并向新文件或现有文件添加新代码。还可以向默认窗体的头文件，或向添加的任何窗体的头文件或源文件添加代码。

## Win32 应用程序向导

![](img/d01353d46586237b3644ce924377c2d1_558_0.png)

### 如何创建非托管控制台应用程序

- 显示“新建项目”对话框，选择 Win32 控制台应用程序模板，然后输入项目的名称和位置。按下“确定”按钮后，将显示带有项目设置概览的 Win32 应用程序向导。
- 单击“应用程序设置”链接，选择“空项目”选项，然后单击“完成”按钮以创建无文件的项目。
- 创建项目后，可以将现有 c 或 cpp 文件添加到“源文件”文件夹，可以向项目添加空的 cpp 或 h 文件，然后将现有代码复制粘贴到这些文件中，也可以向项目添加新代码。

### 如何创建托管控制台应用程序

- 显示“新建项目”对话框，选择 CLR 控制台应用程序模板，然后输入项目的名称和位置。按下 Enter 键后，将创建带有标准 cpp 和 h 文件的项目。
- 创建项目后，可以将现有代码复制粘贴到主 cpp 文件，可以向项目添加空的 h 文件，然后将现有代码复制粘贴到这些文件中，也可以向项目添加新代码。

### 描述

- 非托管应用程序通常用于计算密集型操作，因为非托管代码比托管代码速度更快。但是，非托管代码需要程序员控制的内存管理，这可能导致内存泄漏。
- 当需要更可靠的代码时，通常使用托管应用程序。托管代码使用自动内存管理，从而消除内存泄漏。

## 如何创建同时使用控制台和窗体的应用程序

在某些情况下，你可能希望创建一个支持同时使用控制台和窗体的应用程序。例如，假设你想要开发 FahrenheitToCelsius 应用程序的一个版本，该版本允许用户在控制台中输入值，或显示一个接受值的窗体。图 19-11 显示了如何实现这一点。

首先，创建一个 Windows 窗体应用程序，然后设计和编写窗体。虽然此处未显示，但华氏度到摄氏度应用程序的窗体包含一个文本框，用户可以在其中输入华氏度值。此外，它还包含一个用户可以单击以将值转换为摄氏度的按钮。然后，摄氏度值将显示在只读文本框中。你在本书中见过此类应用程序。

要提供控制台 I/O，首先需要将项目的 SubSystem 属性更改为 Console，如本图顶部所示。要显示“属性页”对话框，可以在“解决方案资源管理器”中选择项目，然后从“项目”菜单中选择“属性”。然后，要显示 SubSystem 属性，展开“配置属性”节点和“链接器”节点，然后选择“系统”组。

接下来，需要修改为应用程序生成的源代码，使其支持控制台 I/O。在这种情况下，如果用户在控制台中输入程序名后跟“/console”，则应用程序将接受来自控制台的输入。如果用户在控制台中仅输入程序名，或从 Visual Studio 内部或使用 Windows 资源管理器启动应用程序，则控制台窗口将与应用程序分离并显示窗体。

为实现此功能，main 方法首先测试传递给该方法的 args 参数的长度是否等于零。如果是，则表示未向该方法传递任何参数。在这种情况下，将执行 FreeConsole 函数以分离控制台窗口并显示窗体。

如果向 main 方法传递了参数，则该方法继续检索参数并测试它是否等于“/console”。如果是，则使用 do 循环从控制台检索输入值，将值转换为摄氏度，并在控制台显示输出。这将持续进行，直到用户输入 Ctrl+Z 以结束应用程序。

## 如何设置允许控制台 I/O 的项目属性

![](img/d01353d46586237b3644ce924377c2d1_560_0.png)

## 同时使用窗体和控制台 I/O 的应用程序的代码

```
// FahrenheitToCelsius.cpp : main project file.

#include "stdafx.h"
#include "Form1.h"
#include "Windows.h" // Provides the FreeConsole function
using namespace FahrenheitToCelsius;

[STAThreadAttribute]
int main(array<System::String ^> ^args)
{
    if (args->Length == 0)
    {
        FreeConsole();
        Application::EnableVisualStyles();
        Application::SetCompatibleTextRenderingDefault(false);
        Application::Run(gcnew Form1());
        return 0;
    }

    String^ commandParameter = args[0];
    if (commandParameter == "/console")
    {
        String^ inputLine; double celsius;
        double fahrenheit;
        do
        {
            inputLine = System::Console::ReadLine();
            if (inputLine != nullptr)
            {
                fahrenheit = Convert::ToDouble(inputLine);
                celsius = 5 * (fahrenheit - 32) / 9;
                Console::WriteLine("Fahrenheit: {0:f2}, Celsius: {1:f2}",
                fahrenheit, celsius);
            }
        }
        while (inputLine != nullptr);
    }
    return 0;
}
```

## 描述

- 要创建支持窗体和控制台 I/O 的应用程序，请创建 Windows 窗体应用程序，然后将项目的 SubSystem 属性设置为 Console。


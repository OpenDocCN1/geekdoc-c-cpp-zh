
![](img/29c1e26d256d271a32813b5132218e81_150_0.png)

Figure 3.36. The Components, Environment, Books wizard. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

updated during the software development process at any time. When a new project is started, the RTE window opens automatically after you have selected a device. The menu Project|Manage|Run-Time Environment opens the wizard.

We have provided a very detailed discussion about the Manage Run-Time Environment wizard when we created our sample project MyProject using New µVision Project; refer to that part for this tool. For your convenience, an example of using this tool to manage our sample project is redisplayed in Figure 3.37.

The Reload Software Packs can be used to refresh Software Pack information in the Pack Installer window.

![](img/29c1e26d256d271a32813b5132218e81_150_1.png)

Figure 3.37. The Manage Run-Time Environment wizard for our sample project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

The Pack Installer is a utility program and it allows users to install, update, and remove Software Packs and can be launched from within µVision or standalone, outside of µVision. The Pack Installer window offers the following functionality:

- Installs, updates, or removes Software Packs and thus, Software Components.
- Lists installed Software Packs and checks for updates on the Internet. A brief release history might be displayed before updating a Software Pack.
- Lists example projects available from installed Software Packs.
- Offers filters to narrow the list of Software Packs or example projects.
- Displays the progress of the executed function in the status bar at the bottom of the window.

When a new project is created and saved, the Pack Installer wizard is opened automatically. You can also open this wizard by going to Project|Manage|Pack Installer.

The Select Device for Target Project allows users to select the target device (MCU) for the current project. Depending on the evaluation board and MCU used in your project, you can find and select desired MCU/CPU for your project via this tool. We have provided a very detailed discussion about this wizard when we created our sample project MyProject using New µVision Project menu item (Figure 3.22); refer to that part for this tool and its applications.

The Options for Target Project is a very important tool to support the project development process with multiple functions. We will pay more attention to this tool and provide more detailed discussions about it.

This tool contains 10 functions or options, each function is presented with a tab, as shown in Figure 3.38.

- 1. The Device option allows users to select the desired device (MCU) for the current project. This is similar to the function of the Select Device for Target Project wizard. When a device is selected, all related settings, including the compiler, memory map, and flash algorithms, are configured for the device. If the MCU that you are using is not listed in the list, you can still select Cortex-M4 under the ARM® section and manually set the configuration options. An example of Device option selection wizard for our sample project MyProject we built above is shown in Figure 3.38.

- 2. The Target option enables users to define the memory map of the device, such as the address ranges of the ROM and the RAM used in the EVB, options to use the Floating Point Unit (FPU) on the Cortex-M4 MCU if installed on your device, options to utilize the RTX Kernel, and a real-time operating system (RTOS) that comes with CMSIS-RTOS. The memory map setup is generally created automatically when you selected the desired device (MCU). An example of Target option selection wizard for our sample project MyProject we built above is shown in Figure 3.39. It can be found from Figure 3.39 that no operating system (RTOS) is used for this target project. The memory ROM and RAM are configured from addresses 0x0 and 0x20000000 with a size of 0x400000 (256 KB) and 0x8000 (32 KB), respectively.

- 3. The Output option allows users to select a different location to save the project output file, either an executable image file or a library file. Object and listing files are created in subfolders of the project folder by default. However, the output can be redirected to other folders. Thus, each project target can have its own output folder. To do this, you can use the Select Folder for Objects wizard to set the output directory to a folder you

![](img/29c1e26d256d271a32813b5132218e81_152_0.png)

Figure 3.38. Functions provided by the Options for Target Project wizard. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

created in your desired folder. Furthermore, object and listing files from previous build processes can be preserved. An example of using the Output option wizard for our sample project MyProject is shown in Figure 3.40.

- 4. The Listing option, similar to the Output option, also allows users to select a different folder to store the output listing files by using the Select Folder for Listing

![](img/29c1e26d256d271a32813b5132218e81_152_1.png)

Figure 3.39. The Target option for the sample project MyProject. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_153_0.png)

Figure 3.40. The Output option for the sample project MyProject. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

wizard. This option also allows users to enable or disable assembly listing files. The C Compiler listing file is turned off by default. You can turn this option on during the debug process to monitor the generating sequence of the assembly instructions. An example of using the Listing option wizard for our sample project MyProject is shown in Figure 3.41.

![](img/29c1e26d256d271a32813b5132218e81_153_1.png)

Figure 3.41. The Listing option for the sample project MyProject. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

- 5. The User option enables users to use some external tools during the process of an application. This option allows users to execute external programs in three ways:

  - • Before compiling a C or C++ file (checking for MISRA compliance).
  - • Before building an application (invoking a data management utility).
  - • After building an application (invoking data converters or debuggers).

You need to enter the desired external tools or commands into one of three boxes, which is related to one of three ways shown above.

- • The C/C++ option allows users to define optimization options (including path) and misc controls for the C/C++ Compiler. By default, some file directories are automatically included in the project compiler string list. You can check No Auto Includes checkbox if you did not want to these files to be included automatically.
- • The Asm option, or Assembler option, enables users to define preprocessing directives (including paths) and additional assembler command switches.
- • The Linker option allows users to use Memory Layout from the Target wizard. When enabled, µVision creates a linker scatter file from the memory information supplied in the Target wizard. When disabled, the X/O Base, R/O Base, R/W Base, and Scatter File can be set manually. The scatter file defines the memory layout and allows assigning modules to specific memory areas.
- • The Debug option defines options that apply when a debugging session is started. The screen is split into options for the Simulator and for the target device. This means that the Debug option provides two selections for the user: either using an Instruction Simulator or using an actual hardware device with a debug adapter. This option also provides the following functions:

  - • The type of debug adaptor
  - • The type of debug driver
  - • Breakpoint setup
  - • Watch windows and performance analyzer
  - • Memory display
  - • System Viewer & Toolbox

An example of using the Debug option wizard for our sample project MyProject is shown in Figure 3.42. One point to be noted is that the debug driver selection tool, which is located at the Use part at the upper-right corner in this wizard, is very important. Since we are using the Stellaris ICDI as our driver, you need to select this driver from the Use list. Otherwise you may encounter some link and download error if the default driver, ULINK Pro Cortex Debugger, is selected and used.

- • The Utilities option enables users to select the target debug adaptor for flash programming. µVision5 supports several Flash programming utilities, for example:

  - • Adapters of the Keil® ULINK USB-JTAG family that also offers debugging and tracing capabilities.
  - • Third-party adapters that can be selected from the configuration dialog.
  - • External, command-line-driven utilities that are provided by chip vendors.

Using this Utilities wizard, applications can be downloaded to flash ROM:

  - • Manually—through the menu Flash|Download
  - • Automatically—by enabling the checkbox Utilities|Update Target before Debugging.

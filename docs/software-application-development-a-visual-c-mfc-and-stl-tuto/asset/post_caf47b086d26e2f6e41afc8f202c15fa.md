
## Appendix D: Debugging: An Introduction

### D.1 INTRODUCTION

Debugging is the process of interactively examining the flow of control and the changing state of a program during execution to gain insight into the cause and effect behavior of logical and computational expressions, with an aim to rectify erroneous actions or unintended side effects. Usually, when a program does not work as intended, the developer may have an idea as to what is wrong, but may not know where to start examining the code. Sometimes print statements or message boxes (AfxMessageBox()) are used to provide some sort of information about the program state, but these are cumbersome to use and may not provide the amount of information required to solve a problem effectively going to the specific line of code that is of concern. The efficient use of a debugging tool, e.g., that provided with the Microsoft Visual C++® 6.0 Visual Studio™ 6.0 Development System (integrated development environment [IDE]) [1], allows the developer to quickly and easily find the cause of an error and spend valuable time solving a problem rather than waste time feeling helpless and not know where to begin. The current appendix firstly briefly introduces the features of the debugger provided with the Microsoft Visual C++® 6.0 IDE [1] and then shows how the debugger is used in the context of an easy-to-understand dialog-based application built specifically to examine program state, flow of control, errors, and memory leaks.

### D.2 MICROSOFT VISUAL C++® 6.0 IDE DEBUGGER

The Microsoft Visual C++ 6.0 IDE has the following visible menu entries when editing a project: File, Edit, View, Insert, Project, Build, Tools, Window, and Help. However, debugging features may be found distributed over various menus and include (1) Breakpoints under the Edit menu; (2) Debug Windows under the View menu, with subfields Watch, Call Stack, Memory, Variables, Registers, and Disassembly; and (3) Start Debug under the Build menu, with subfields Go, Step Into, Run to Cursor, and Attach to Process. The Build menu actually disappears after debugging is initiated (Build/Start Debug/Go) and is replaced by the Debug menu with the following entries: Go, Restart, Stop Debugging, Break, Apply Code Changes, Step Into, Step Over, Step Out, Run to Cursor, Step Into Specific Function, Exceptions, Threads, Modules, Show Next Statement, and Quick Watch. Explanations for all these features may be found by selecting the Index entry under the Help menu of the IDE and then searching the listed topics of the MSDN Library Visual Studio 6.0 [2] by keyword. Brief explanations of these features are provided for convenience in Table D.1 and follow closely the definitions provided in the library resource [2].

The developer may start the debugger by selecting Build/Start Debug, followed by Go (F5), and then upon selecting the Debug menu, the underlying entries may be observed as shown in Figure D.1. Alternatively, selecting Tools/Customize, followed by selection of the Debug toolbar in the Toolbars list box, presents the Debug toolbar shown to the right of the Build Minibar in Figure D.1. (The DebugBox application, the subject of Figure D.1, will actually be set up in the next section and used to explore the various debugging features).

### TABLE D.1 Brief Definitions of Menu Entry-Invoked Debugging-Related Actions

| Menu Entry and Key Combination | Explanation |
| --- | --- |
| Edit/Breakpoints (Alt + F9) | Displays the Breakpoints dialog to set Location, Data, and Message-related information |
| View/Debug Windows/Watch (Alt + 3) | Displays the Watch window used to view variable values or expressions |
| View/Debug Windows/Call Stack (Alt + 7) | Displays the Call Stack window showing a list of active procedures or stack frames for the executing thread |
| View/Debug Windows/Memory (Alt + 6) | Displays the Memory window to view memory contents at or to specify an expression for a memory location |
| View/Debug Windows/Variables (Alt + 4) | Displays the variable properties in the current context using three tabbed panes: Auto, Locals, and This |
| View/Debug Windows/Registers (Alt + 5) | Displays the contents of the CPU registers, flags, and floating-point stack |
| View/Debug Windows/Disassembly (Alt + 8) | Displays disassembled code with source-code annotations and symbols in the Disassembly window |
| Build/Start Debug/Go (F5) | Executes code from the current statement until a breakpoint, pause for user input, or the end of the program |
| Build/Start Debug/Step Into (F11) | Single-steps through program instructions entering invoked functions |
| Build/Start Debug/Run to Cursor (Ctrl + F10) | Executes the program up to the line containing the insertion point, sets up a temporary breakpoint |
| Build/Start Debug/Attach to Process ... | Attaches the debugger to an active running process that is running outside of Visual Studio |
| Debug/Go (F5) | Executes code from the current statement until a breakpoint, pause for user input, or the end of the program |
| Debug/Restart (Ctrl + Shift + F5) | Terminates a debugging session, rebuilds and then reruns the application from the start |
| Debug/Stop Debugging (Shift + F5) | Terminates a debugging session and returns to a normal editing session |
| Debug/Break | Temporarily stops execution of all processes in a debugging session |
| Debug/Apply Code Changes (Alt + F10) | Applies code changes while the program is being debugged using the Edit and Continue feature |
| Debug/Step Into (F11) | Single-steps through program instructions entering invoked functions |
| Debug/Step Over (F10) | Single-steps through program instructions executing a function call without stepping through it |
| Debug/Step Out (Shift + F11) | Executes the remaining lines of a function in which the execution point lies |
| Debug/Run to Cursor (Ctrl + F10) | Executes the program up to the line containing the insertion point, equivalent to a temporary breakpoint |
| Debug/Step Into Specific Function | Single-steps through program instructions and enters the specified function call |
| Debug/Exceptions ... | Displays the Exceptions dialog to specify how the debugger is to handle program exceptions |
| Debug/Threads ... | Displays the Threads dialog to suspend, resume, or set focus to program threads |
| Debug/Modules ... | Displays the Modules dialog to view the module, its address, path, and loading order |
| Debug/Show Next Statement (Alt + Num*) | Shows the next statement in the program code or in the Disassembly window if code is unavailable |
| Debug/Quick Watch ... (Shift + F9) | Displays the Quick Watch window in which expressions and variable values are examined |

![](img/6111abe16905abce988c6281cdf49178_1134_0.png)

FIGURE D.1 The Debug menu entries visible after starting the debugger and the Debug toolbar shown to the right of the Build Minibar.

### D.3 APPLICATION TO EXPLORE THE DEBUGGER

To experiment with the aforementioned available debugging features, a simple dialog-based application will now be built with an interface allowing the user to intentionally select buttons that invoke functions that create typical scenarios to be explored with the debugger. For example, the user will modify class member data, intentionally overwrite the end of an array to generate a crash, and not free memory using the `delete` operator that was originally allocated using the `new` operator. The steps involved to create the dialog-based application are listed, where specific details follow:

- 1. Create a dialog-based application with MFC support.
- 2. Attach variables to the dialog controls.
- 3. Attach functionality to the dialog buttons.

### D.3.1 CREATE A DIALOG-BASED APPLICATION WITH MFC SUPPORT

The dialog-based application to be built will present a simple dialog window with various buttons on it which upon selection invoke event-handler functions. Hence, create an MFC AppWizard (exe) project with the name DebugEx. On step one of the AppWizard, select "Dialog based" as the type of application to be created. Deselect support for ActiveX controls on step two since they are not required for the current application. Leave the default settings on step three, and select Finish on step four to complete the application shell.

The developer will notice that upon right-clicking the top border of the dialog and selecting properties, the ID of the dialog window is IDD_DEBUGEX_DIALOG and the caption DebugEx: these may be left unchanged. Add controls to the dialog with the properties shown in Table D.2 and organize their layout as shown in Figure D.2.

### D.3.2 ATTACH VARIABLES TO THE DIALOG CONTROLS

There are three static text fields beneath the buttons on the DebugEx dialog that will be used to display class member data to the user that reflects the state of the application. Hence, invoke the

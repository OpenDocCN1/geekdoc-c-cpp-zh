
![](img/29c1e26d256d271a32813b5132218e81_131_0.png)

Figure 3.13. Rebuild the hello project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

## 3.4.4 The Functions of the Keil® MDK-ARM® µVision® 5 GUI

In this section, we will have a detailed discussion about this MDK-ARM µVision®5 GUI.

The µVision5 is an updated window-based software development platform that combines a robust and modern editor with a project manager and make facility tool. It integrates all the tools needed to develop embedded applications including a C/C++ compiler, macro assembler, linker/locator, and a HEX file generator. The µVision5 helps expedite the development process of embedded applications by providing the following:

- Full-featured source code editor.
- Device Database® for configuring the development tool.

![](img/29c1e26d256d271a32813b5132218e81_131_1.png)

Figure 3.14. The building result of the hello project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_132_0.png)

Figure 3.15. The debugging result of the hello world project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

- Project Manager for creating and maintaining your projects.
- Integrated Make Utility functionality for assembling, compiling, and linking your embedded applications.
- Dialogs for all development environment settings.
- True integrated source-level and assembler-level Debugger with high-speed CPU and peripheral Simulator.
- Advanced GDI interface for software debugging on target hardware and for connecting to a Keil® ULINK™ Debug Adapter.
- Flash programming utility for downloading the application program into Flash ROM.
- Links to manuals, on-line help, device datasheets, and user guides.

The µVision5 IDE and Debugger are the central part of the Keil® development toolchain and have numerous features that help the programmer to develop embedded applications quickly and successfully. The Keil® tools are easy to use and are guaranteed to help you achieve your design goals in a timely manner.

The µVision5 offers a Build Mode for creating applications and a Debug Mode for debugging applications. Applications can be debugged with the integrated µVision5 Simulator or directly on hardware, for example with adapters of the Keil® ULINK™ USB-JTAG family. Developers can also use other AGDI adapters or external third-party tools for analyzing applications.

![](img/29c1e26d256d271a32813b5132218e81_133_0.png)

Figure 3.16. The opened MDK-ARM IDE. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

The µVision5 GUI provides Menus for selecting commands and Toolbars with command buttons. The Status Bar, at the bottom of the window, displays information and messages about the current µVision5 command. Windows can be relocated and even docked to another physical screen. The window layout is saved for each project automatically and restored the next time the project is used. You can restore the default layout using the menu Window\Reset View to Defaults.

Now open the MDK µVision5 IDE by double clicking on the icon Keil µVision5 from the desktop. The opened IDE is shown in Figure 3.16. Some important tools in the Toolbar have been highlighted. We will discuss all important menu items one by one in the next section.

## 3.4.4.1 The File Menu

Under the File menu, there are 12 menu items or submenus, but only two items, Device Database and License Management are new and important to us.

### File:

- Device Database
- License Management

The Device Database lists all available devices offered by different vendors and provides download access to the related Software Packs. You can also confirm or check the installed device by using this menu item. For example, in our case, we are using a Tiva™ TM4C123GH6PM MCU. To check this device, click on Device Database item from the File menu. The Device Database wizard is displayed, as shown in Figure 3.17.

The vendor's name, Texas Instruments (TI), is displayed in the device textbox since the device (Tiva™ TM4C123GH6PM MCU) we are using is made by Texas Instruments. Expand the folders, Texas Instruments, Tiva C Series, and finally TM4C123x Series. Then you can find your target device, TM4C123GH6PM, in the list. Click on this device and you can find all related information, as shown in Figure 3.18, about this device.

The License Management is used to manage the license version for the MDK you are using. The following license types are available in the current MDK µVision5:

- Single-User License (Node-Locked) grants the right to use the product by one developer on two computers at the same time.
- Floating-User License or FlexLM License grants the right to use the product on several computers by a number of developers at the same time.

If you select the License Management item from the File menu, the License Management wizard will be displayed, as shown in Figure 3.19. By clicking on the Single-User License tab, you can find the detailed information for the single user. However, when clicking on the Floating License and FlexLM License tabs, the similar information will be displayed, but some controls would be disabled. This means that those controls are not available to the single-user.

## 3.4.4.2 The Edit Menu

There are 18 menu items or submenus under the Edit menu, but only three items, Outlining, Advanced and Configuration, are new and important to us.

![](img/29c1e26d256d271a32813b5132218e81_135_0.png)

Figure 3.18. The detailed information for the device TM4C123GH6PM. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_135_1.png)

Figure 3.19. The License Management wizard. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_136_0.png)

Figure 3.20. An example of the Configuration submenu. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

### Edit:

- Outlining
- Advanced
- Configuration

The Outlining is a MDK-ARM Plug-in for Eclipse and it lists the structural elements of a C/C++ file that is currently open in the editor. Developers can sort the list, set filters, and group elements for viewing. With this menu, you can Show or Hide All Outlining for your source codes. Also you can expand and collapse all Definitions, Current Block, or Current Procedure by selecting the related item in this menu.

The Advanced is used to assist the editing and formatting of the source codes. These assistants include converting the codes to upper or lower cases, or to comments, increasing or decreasing the line indentation for the selected code line, cutting or deleting the selected lines. When this item is selected, it opens a submenu with extended editor features. The commands are also accessible through the context menu.

The Configuration is another editor assistant and it is used to set up and configure the general settings for the MDK Editor. An example of a Configuration wizard is shown in Figure 3.20.

These configuration tools include:

- Encoding mode
- Color and fonts for the specified editor
- User keywords
- Shortcut keys
- Text completion
- Other settings

The user can define and select desired format and style from this menu for the MDK Editor to get specific codes editing and displaying format.

The View menu provides 10 items to enable users to select the desired windows and tools on the Toolbar. These windows and tools include:

- Status Bar
- Toolbars
- Project Window
- Books Window
- Functions Window
- Templates Window
- Source Browser Window
- Build Output Window
- Error List Window
- Find In File Window

There are two submenu items under the Toolbars, File Toolbar and Build Toolbar. The former provides all tools used to manage user's files development, and the latter provides all support tools to build the user's projects. You can open or close any of these tools or windows by clicking the selected item from this menu.

## 3.4.4.3 The Project Menu

The Project is a very important menu in the MDK-ARM µVision5 IDE. It includes commands to create, open, save, and close project files, Export the project to a previous version, µVision4, Manage project components, or set Options for the target, group, and file, or Build the project. Multiple projects can be managed through the menu Project|Manage|Multi-Project Workspace. 16 commands are included in this Project menu:

### Project:

- New µVision Project
- New Multi-Project Workspace
- Open Project
- Save Project in µVision4 Format
- Close Project
- Export
- Manage
- Select Device for Target Project
- Options for File
- Clean Target

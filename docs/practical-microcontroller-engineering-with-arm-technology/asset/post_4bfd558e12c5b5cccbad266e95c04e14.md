
////////////////////////////////////////////////
// Blink the on-board LED in TM4C123G.
////////////////////////////////////////////////
#include <stdint.h>
#include "MyProject.h"
int main(void)
{
    volatile uint32_t ui32Loop;
    // Enable the GPIO port that is used for the on-board LED.
    SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOF;
    // Do a dummy read to insert a few cycles after enabling the peripheral.
    ui32Loop = SYSCTL_RCGC2_R;
    // Enable the GPIO pin for the LED (PF3). Set the direction as output, and
    // Enable the GPIO pin for digital function.
    GPIO_PORTF_DIR_R |= 0x08;
    GPIO_PORTF_DEN_R |= 0x08;
    // Loop forever.
    while(1)
    {
        // Turn on the LED.
        GPIO_PORTF_DATA_R |= 0x08;
        // Delay for a bit.
        for(ui32Loop = 0; ui32Loop < 200000; ui32Loop++)
        {
        }
        // Turn off the LED.
        GPIO_PORTF_DATA_R &= ~(0x08);
        // Delay for a bit.
        for(ui32Loop = 0; ui32Loop < 200000; ui32Loop++)
        {
        }
    }
}

Figure 3.27. The source codes in the MyProject.c file.

- 11. Now let's build our project by going to Project|Rebuild all target files menu item. The building process begins and the detailed building steps are shown in the Build Output window in the bottom, as shown in Figure 3.32.

- 12. Now if you expand our project source file, MyProject.c, and the system specified startup file, system_TM4C123.c (Startup) from the Project pane in the left, you can find all four code files as we mentioned in Section 3.4.2 (Figure 3.8), which are:
  - a. Startup code file, startup_TM4C123.s (Assembly file provided by the MDK)
  - b. System source file, system_TM4C123.c (C file provided by the CMSIS:CORE)
  - c. System header file, system_TM4C123.h (Header file provided by the CMSIS:CORE), which is located under System source file, system_TM4C123.c
  - d. Device specific definition file, TM4C123GH6PM.h (Header file provided by the Texas Instruments for Tiva™ C Series TM4C123GH6PM), which is also located under System source file, system_TM4C123.c

![](img/29c1e26d256d271a32813b5132218e81_144_0.png)

Figure 3.28. The finished codes for the source file MyProject.c. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_144_1.png)

Figure 3.29. Add a header file MyProject.h into the project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

```c
// MyProject.h
// Header file for the project MyProject.c
// System Control registers (SYSCTL)
#define SYSCTL_RCGC2_R (*((volatile uint32_t *)0x400FE108))
#define SYSCTL_RCGC2_GPIOF 0x00000020 // Port F Clock Gating Control
// GPIO registers (PORTF)
#define GPIO_PORTF_DIR_R (*((volatile uint32_t *)0x40025400))
#define GPIO_PORTF_DEN_R (*((volatile uint32_t *)0x4002551C))
#define GPIO_PORTF_DATA_R (*((volatile uint32_t *)0x400253FC))
```

Figure 3.30. The project header file MyProject.h.

This means that some code files will not be available until the project has been built successfully.

- 13. Now let's load our project into the flash memory in the Tiva™ C Series LaunchPad EVB, TM4C123G. This download process needs a debug adaptor and related driver. Before you can do this, you need to double check the debug driver used for the debugger provided by the MDK. The MDK provides the ULINK2 debug adaptor and related driver. However, a similar debug adapter has been built in the Tiva™ C Series LaunchPad™ board. TM4C123G. Also a related debug driver called ICDI has also been installed in our host computer in Section 3.3. Therefore, we can use this debug driver to save our cost. Otherwise, you have to spend costs to ULINK2 debug adapter.

![](img/29c1e26d256d271a32813b5132218e81_145_0.png)

Figure 3.31. The finished header file MyProject.h. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_146_0.png)

Figure 3.32. The project building process. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

- 14. Perform the following operations to finish this debug driver checking:
  - Go to Project|Options for Target 'Target 1' item to open this wizard.
  - Click on the Debug tab to open its settings.
  - On the upper right of this wizard, click on the dropdown arrow for the Use combobox, and select Stellaris ICDI from the list.

Your finished wizard should match one that is shown in Figure 3.33. Click on the OK button to close this wizard.

- 15. Select the Download item from the Flash menu, or click the Download button (icon). The process takes a few seconds. A progress bar will show at the bottom of the IDE window as the device is programmed. When it is finished, the Build window will show that the device was erased, programmed, and Verified OK, as shown in Figure 3.34. Our project application, MyProject.axf, which is an image file, is now programmed and downloaded into the flash memory on the Evaluation Board.

- 16. We can now start to debug our project by going to Debug|Start/Stop Debug Session menu item. Click on the OK button for the popup memory limitation message for the evaluation version to begin this debug process. Your finished debug process for our project is shown in Figure 3.35.

![](img/29c1e26d256d271a32813b5132218e81_147_0.png)

Figure 3.33. The finished debugger checking wizard. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_147_1.png)

Figure 3.34. The download process for our project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

![](img/29c1e26d256d271a32813b5132218e81_148_0.png)

Figure 3.35. The debug process for our project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

- 17. To run our project, go to Debug/Run menu item to run it. The user LED in the TM4C123G EVB will be flashed periodically. Click on the Stop item from the Debug menu to stop our project.

- 18. Click on the Erase item from the Flash menu to erase our project from the flash memory in the TM4C123G EVB.

Now let's continue to discuss the following menu items under the Project menu, the New Multi-Project Workspace and Open Project.

## Project:

- New Multi-Project Workspace
- Open Project

The New Multi-Project Workspace menu item is used to create multiple projects in the µVision project environment Multiple Projects is a simple-to-use feature for managing more than one project in a single µVision project environment. Often, system designs are targeting different devices. In such cases, it is comfortable to manage the system design using one project environment. Create a µVision5 project for each device and include them into a multiple project.

Multiple project files have the extension .UVMPW. You can use Project|Open Project menu item to open a single project or a multiple projects file.

The rest menu items under the Project menu are:

## Project:

- Save Project in µVision4 Format
- Close Project
- Export
- Manage
- Select Device for Target Project
- Options for Target Project
- Clean Targets
- Build Target
- Rebuild All Target Files
- Translate
- Stop Build

Save Project in µVision4 Format is used to save the project created in µVision5 or later to the µVision format. The condition is: When no RTE is used, you can save projects in µVision4 format (extension *.uvproj). Software Components must be removed using Project|Manage|Run-Time Environment before you do this saving operation.

Close Project is to close the current project.

Export is used to export the active project, or the current multi-project, to the µVision3 format. Options specific to later µVision versions, such as µVision5, are not converted. The original project file will still exist untouched.

Under the Manage menu item, five submenu items are existed:

## Manage

- Components, Environment, Books
- Multi-Project Workspace
- Run-Time Environment
- Reload Software Packs
- Pack Installer

Components, Environment, Books can be used to configure Targets, Groups, and Files. Set file extensions and tool paths, and select development tools. Configure your books and manuals. Figure 3.36 shows an example of using this item to manage target, group, and files in the sample project, MyProject, we built above in this section. You can add additional files from any location in your host computer by using the Add Files button.

Multi-Project Workspace is used to add, delete, or rearrange the µVision Project Files in a Multi-Project file.

The Run-Time Environment (RTE) wizard allows you to manage Software Components of a project. Software Components can be added, deleted, disabled, or

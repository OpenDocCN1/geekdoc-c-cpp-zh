Since this project is very simple, we only use a header file and an application file with the names of “BLSDModel.h” and “BLSDModel.c”. The prefix BL means that a binary static library is used in the sample project. Another project that uses a C static library is named CLSDModel is also developed and stored in the Chapter 4 folder for the user’s reference. In this part, we only take care of the project BLSDModel.

Perform the following steps to build our sample project BLSDModel.

# 4.5.7.3.3.1 Create a New µVersion5 Project BLSDModel Perform the following operations to create this new project BLSDModel:

+   1. Open the Windows Explorer window to create a new folder named BLSDModel under the C:\ARM Class Projects\Chapter 4 folder.
+   2. Open the Keil® MDK µVision5 and go to Project|New µVision Project menu item to create a new µVision Project. On the opened wizard, browse to our new folder BLSDModel that is created in step 1 above. Enter BLSDModel into the File name box and click on the Save button to create this project.
+   3. On the next wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123X Series, and select the target device TM4C123GH6PM from the list by clicking on it. Click on the OK to close this wizard.
+   4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, and check the CORE and Startup checkboxes in the .sel. column, and click on the OK button since we need these two components to build our project.

# 4.5.7.3.3.2 Create the User’s Header Files Perform the following operations to create this new header file BLSDModel.h:

+   1. In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select the Add New Item to Group ‘Source Group 1’.
+   2. Select the Header File (.h) and enter BLSDModel into the Name: box, and click on the Add button to add this file into the project.
+   3. Enter the codes shown in Figure 4.35 into this header file, and click on the File|Save menu item to save this file. The function for each code line is:
+      • The code lines 4 and 5 are used to include two system header files, <stdint.h> and <stdbool.h>. These two header files defined most standard integer data types and Boolean data types used in C/C++ programs. Two files are located at the default folder of installing the Keil® ARM®.MDK µVision5 IDE, exactly in the folder C:\Keil_v5\ARM\ARMCC\include.

```
//======================================================================
// BLSDModel.h (Header file for the project BLSDModel.c)
//======================================================================

#include <stdint.h>    // for uint32, uint16, ....
#include <stdbool.h>   // for bool

#define SYSCTL_RCGC2_GPIOF  0x00000020 // Port F Clock Gating Control
```

Figure 4.35. The header file BLSDModel.h.
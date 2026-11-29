
\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Ex presents a project with a web server. This project combines µC/OS-III, µC/TCP-IP, µC/DHCPc, and µC/HTTPs to provide a web interface to the YRDKRX62N evaluation board’s temperature sensor and LEDs. This project is described in Chapter 8, “Web Server Example” on page 777.

\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Lib is the directory where all the libraries can be found. This directory also contains the header files used to configure these libraries. These libraries are compiled for the RX62N to run the examples provided with this book, and possibly run examples created or modified by the reader. These libraries are:

- uC-CPU.a is a linkable object file containing code for the µC/CPU module. µC/CPU contains CPU specific typedefs, #defines, macros and functions. See Appendix B, “µC/CPU Port to the RX62N” on page 859 for additional details.

- uC-DHCPC-V2.a is a linkable object file containing code for the µC/DHCPc module which is used by the TCP/IP stack to obtain the IP address from a router or, a Windows based PC using AutoIP or Link-Local address assignment.

- uC-HTTPS.a is a linkable object file containing code for the µC/HTTPs module which is used by the Web Server example.

- uC-LIB.a is a linkable object file containing code for the µC/LIB module which is used by the µC/TCP-IP stack.

- uCOS-III.a is a linkable object file containing code for µC/OS-III.

- uC-TCPIP-V2.a is a linkable object file containing code for the µC/TCP-IP stack which is used to run µC/Probe.

## 3-7 CONNECTING THE YRDKRX62N TO A PC

There are three ways to connect the YRDKRX62N to the PC. It is assumed the PC runs Microsoft Windows XP, Windows Vista, or Windows 7.

- 1 Using an RS-232C connection for µC/Probe
- 2 Using an Ethernet cable connected directly to the PC
- 3 Using an Ethernet cable connected through a router

### 3-7-1 CONNECTING THE YRDKRX62N (RS-232C)

Figure 3-2 shows a simple block diagram of how to connect the YRDKRX62N to a PC using an RS-232C cable in order to use µC/Probe with this type of interface.

![](img/ef2060a572efd7e3a5e73acf821080ba_712_0.png)

Figure 3-2 YRDKRX62N setup with RS-232C for µC/Probe

### 3-7-2 CONNECTING THE YRDKRX62N (ETHERNET – AUTO IP)

Figure 3-3 shows a simple block diagram of how to connect the YRDKRX62N to a PC using an Ethernet cable for µC/Probe without requiring a router.

![](img/ef2060a572efd7e3a5e73acf821080ba_713_0.png)

Figure 3-3 YRDKRX62N setup with Ethernet for µC/Probe (no router)

### 3-7-3 CONNECTING THE YRDKRX62N (ETHERNET & ROUTER)

Figure 3-4 shows a simple block diagram of how to connect the YRDKRX62N to a PC using an Ethernet cable for µC/Probe, but using a router to obtain an IP address.

![](img/ef2060a572efd7e3a5e73acf821080ba_714_0.png)

Figure 3-4 YRDKRX62N setup with Ethernet for µC/Probe (using a router to obtain an IP address)

## Running µC/OS-III and µC/Probe on the YRDKRX62N

This chapter demonstrates how easy it is to put together a µC/OS-III-based application using the Renesas HEW. The Renesas Demonstration Kit YRDKRX62N is shown in Figure 4-1 and it is the basis of the example.

![](img/ef2060a572efd7e3a5e73acf821080ba_716_0.png)

Figure 4-1 Renesas YRDKRX62N

This first project presents a simple project that demonstrates how to properly initialize and start a µC/OS-III based application. This example allows all the necessary pieces to be put together for the more advanced examples. It is assumed the setup shown in Chapter 3, on page 713, where the PC interface with the YRDKRX62N using an Ethernet connection through a router.

Before proceeding, the High-performance Embedded Workshop (HEW) must be properly installed. Use a USB cable to connect the YRDKRX62N demonstration board J-Link Debugger to a USB port on the PC. The debugger connector is labeled J-Link USB on the demonstration board. The debugger also provides power to the board, therefore while debugging, there is no need to connect a power supply.

As HEW starts, a “Welcome!” dialog box is displayed. Select “Browse to another project workspace”, and in the Open Workspace dialog box, navigate to open the GNU RX.hws file from the following path:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU RX\GNU RX.hws
```

The dialog box in Figure 4-2 shows the directory where GNU RX.hws is located.

![](img/ef2060a572efd7e3a5e73acf821080ba_717_0.png)

Figure 4-2 Opening the HEW workspace

The workspace has the project uCOS-III-Ex1 saved as the last active project. This Example #1 project has been saved in the DefaultSession configuration. To allow the target to be debugged, the J-Link configuration needs to be selected for the debug session. In the upper right corner of the HEW application window, a pull down box is labeled DefaultSession. Click on the pull down box and select JLink as the debug target. A message box shows up to save the modifications to the current debug session. Click on the “Yes” button to confirm.

## 4-1 CONNECTING TO THE TARGET

HEW tries to connect to the YRDKRX62N on-board J-Link. A series of dialog windows are presented during this connection procedure. The first dialog window is shown in Figure 4-3. The first available emulator is selected as the communication interface to the evaluation board. The emulator serial number, found in the emulator case, can be used to differentiate between more than one evaluation board connected to the PC. Once the correct emulator is selected, click the OK button to accept the settings.

![](img/ef2060a572efd7e3a5e73acf821080ba_718_0.png)

Figure 4-3 Selecting the Emulator Mode

HEW then attempts to connect to the target and displays the dialog box shown in Figure 4-4. There is no interaction with the evaluation board during this step of the process. The dialog box automatically closes when this part of the process completes.

![](img/ef2060a572efd7e3a5e73acf821080ba_719_0.png)

After the connecting dialog box, a configuration properties dialog window appears, as shown in Figure 4-5. This dialog is responsible for setting the input clock frequency. The frequency of the crystal used on the YRDKRX62N is 12 MHz. The value in the input clock field in the dialog window must match the crystal frequency. Once this value is correctly input, click on the OK button to accept the settings.

![](img/ef2060a572efd7e3a5e73acf821080ba_719_1.png)

Finally, the upper left corner of HEW window should look similar to Figure 4-6, the first time the examples workspace is opened. The project labelled µCOS-III-Ex1 is bold compared to the other projects, this indicates the active project in the workspace.

![](img/ef2060a572efd7e3a5e73acf821080ba_720_0.png)

Figure 4-6 µC/OS-III Project Workspace under the HEW

## 4-2 RUNNING THE PROJECT

Before running the project, it must be built. This task can be accomplished by clicking on menu Build\Build, or the shortcut by pressing the "F7" key.

To visualize the files in the project, the projects can be expanded by clicking on the "+" sign next to their labels. The group contents can be expanded in a similar fashion. To expand or collapse all groups and subgroups within a project, a right-click in the project label would show the context-menu "Expand/Collapse" to perform this task. The files in the "uCOS-III-Ex1" project are shown in Figure 4-7.

![](img/ef2060a572efd7e3a5e73acf821080ba_721_0.png)

Figure 4-7 Expanded Example #1 Project

Once the project is built, the executable needs to download into the evaluation board. This step can be set to be done automatically after the build process, or can be manually done by double-clicking on the file “uCOS-III-Ex1.x – 00000000” under “Download modules” (as shown in Figure 4-7). Besides the double-click, a right-click in the file list brings the context-menu with the option “Download”, which performs the same operation. In order to configure this process to be done automatically, the debug settings must be changed. The menu “Debug/Debug Settings...”, opens the debug settings dialog window. In the options tab, the checkbox “Download modules after build” must be checked, as shown in Figure 4-8.

![](img/ef2060a572efd7e3a5e73acf821080ba_722_0.png)

Once the executable file (i.e., uCOS-III-Ex1.x) has been downloaded to the target, the target must be reset in order to run the application. The menu “Debug\Reset Go”, or the toolbar icon shown in Figure 4-9, performs this operation.

![](img/ef2060a572efd7e3a5e73acf821080ba_722_1.png)

This example application blinks the user LEDs in a few different sequences.

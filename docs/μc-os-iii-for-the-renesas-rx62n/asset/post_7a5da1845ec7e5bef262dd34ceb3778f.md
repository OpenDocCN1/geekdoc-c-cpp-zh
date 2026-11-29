
- 3 RX Debugger/Segger J-Link Debugger
- 4 Micrium Files:
- a. Example Files
- b. Port for RX62N
- c. µC/Probe
- 5 Manual Navigator with the following documents loaded: schematics, RX62N & RX621 Group Hardware Manual, RX Software Manual, YRDKRX62N Users Manual

Also, the individual downloads for all of these files are available at:

www.renesas.com/rdkrx62n

## 3-2 DOWNLOADING THE DOCUMENTATION

The latest RX62N hardware and software manuals can be downloaded from Renesas website:

| Description | Document file name |
| :--- | :--- |
| RX62N & RX621 Group Hardware Manual | rei09b0552_rx62nm.pdf |
| RX Software Manual | rei09b0435_rxsm.pdf |
| YRDKRX62N User's Manual | ren10b0009_yrdkrx62n_users_manual.pdf |

Table 3-1 Recommended documents available from Renesas

## 3-3 DOWNLOADING µC/PROBE

µC/Probe is an award-winning Microsoft Windows-based application that allows users to display or change the value (at run time) of virtually any variable or memory location in a connected embedded target. See Appendix C, "µC/Probe" on page 869 for a brief introduction.

µC/Probe is used in all of the examples described in this book and allows to gain run-time visibility of the running application. There are two versions of µC/Probe:

The full version of µC/Probe is included with all µC/OS-III licenses. The full version supports, RS-232C, TCP/IP, USB, J-Link, and other interfaces. The full version allows users to display or change an unlimited number of variables.

The trial version of µC/Probe is not time limited, but allows users to display or change only up to eight application variables. However, the trial version allows users to monitor any µC/OS-III variables because µC/Probe is µC/OS-III aware.

Both versions are available from Micrium's website at:

```
www.Micrium.com/probe
```

Follow the links to download the desired version (or both). It is necessary to register on Micrium's website in order to proceed with the download. Once downloaded, execute the appropriate µC/Probe setup file:

```
Micrium-uC-Probe-Setup-Full.exe
Micrium-uC-Probe-Setup-Trial.exe
```

## 3-4 µC/OS-III, AND µC/TCP-IP LIBRARIES

Micrium and Renesas teamed up to provide the necessary libraries to run the examples provided with this book.

These libraries are downloaded as part of the installation CD available from the Renesas website:

```
www.renesas.com/rdkrx62ninstall
```

### 3-4-1 µC/OS-III

µC/OS-III is provided in linkable library format. The library has been compiled with speed and size optimization but has limitations as listed below. However, µC/OS-III licensees will obtain the full source code for µC/OS-III and thus all these restrictions can easily be lifted.

- The linkable library supports only 16 different priority levels (0 to 15) but allows an unlimited number of tasks at priorities 0 to 14 (15 is reserved for the idle task).

- The library does not support round-robin scheduling.

- The linkable library does not support the µC/OS-III multi-pend feature.

- The library does not perform API (Application Programming Interface) argument checking, does not validate object types (a semaphore is passed to a semaphore API), and does not verify that only valid APIs are called from ISRs (Interrupt Service Routines). Disabling these features has the side benefit of improving µC/OS-III's performance.

- The library does not allow deletion of kernel objects at run-time, does not support the OSTimeDlyResume() API, does not support software timers (OSTmr???()), does not support memory partitions (OSMem???()) and does not support task registers (OSTaskReg???()).

- Finally, the library has been compiled assuming the 'Direct Post' mode.

### 3-4-2 µC/TCP-IP AND µC/DHCPc

µC/TCP-IP and µC/DHCPc are provided in linkable library format mostly to allow µC/Probe (see Appendix C, "µC/Probe" on page 869) to run using an Ethernet connection. The libraries have been compiled with speed and size optimization but also have limitations as listed below. However, µC/TCP-IP licensees will obtain the full source code for µC/TCP-IP and thus all these restrictions can easily be lifted.

- µC/TCP-IP only supports one interface with one configured IP address
- Loopback mode has been disabled
- The ARP cache only contains three entries
- Allow up to ten sockets
- select() API disabled

The µC/DHCPc library provides full functionality and thus allows clients to obtain an IP address from a DHCP server or an IP address when connected directly to a PC (this is called “AutoIP” or Link-Local address assignment).

## 3-5 RENESAS SIGNAL PROCESSING LIBRARY (SPL)

The Renesas Signal Processing Library (SPL) is a set of routines that implement filter functions and signal processing primitives. The SPL has been optimized for performance in RX600 core based processors. This library is available free of charge to users of Renesas RX600 based MCU devices. It is distributed in object form and users are required to agree to a click-through license. The SPL implements some of the most frequently used functions in typical signal processing applications such as speech processing, digital filters, image processing to name a few. The library is accompanied by a user manual and sample workspace.

## 3-6 µC/OS-III PROJECTS FOR THIS BOOK

Once installed, all files available with this book are placed under the \Micrium\Software directory as shown in Figure 3-1.

![](img/ef2060a572efd7e3a5e73acf821080ba_708_0.png)

Figure 3-1 Book Download Directories

The contents of the \EvalBoards subdirectory are discussed in detail in the following section. The other subdirectories contain various Micrium's modules with their respective documentation directory.

### 3-6-1 \EvalBoards DIRECTORY

This is the standard Micrium subdirectory where all evaluation board examples are placed. This directory contains additional subdirectories organizing demo/evaluation boards by manufacturers. In this case, \Renesas is the manufacturer of the YRDKRX62N board, and projects are compiled using the HEW with the GNURX compiler. Therefore, project files are found under:

```
\EvalBoards\Renesas\YRDKRX62N\GNURX
```

\EvalBoards\Renesas\YRDKRX62N\GNURX contains the main HEW IDE workspace using the GNURX compiler, which includes all the projects provided with this book. Specifically, the file GNURX.hws is the workspace to open with the Renesas High-performance Embedded Workshop.

\EvalBoards\Renesas\YRDKRX62N\BSP contains Board Support Package (BSP) files used to support the peripherals found on the YRDKRX62N demo board. A BSP is a collection of functions that encapsulate access to peripherals found on the board. Specifically, functions are available to turn on or off the onboard LEDs, display characters or strings on the LCD and more. This sub-directory contains the following files:

```
bsp.c
bsp.h
bsp_ad7420.c
bsp_ad7420.h
bsp_adx1345.c
bsp_adx1345.h
bsp_gicd.c
bsp_gicd.h
bsp_tick_a.s
bsp_tick_c.c
\DSPLib
rtadspLib.h
SPLib_rx600_s1.a
\Glyph
\TCP/IP-V2
net_bsp.c
net_bsp.h
net_bsp.a.s
net_phy_dp83640.c
net_phy_dp83640.h
\uCOS-III
bsp_os.c
bsp_os.h
```

The GNURX directory contains the example projects sub-directories:

- \uCOS-III-Ex1
- \uCOS-III-Ex2
- \uCOS-III-Ex3
- \uCOS-III-Ex4
- \uCOS-III-Ex5
- \uCOS-III-Lib

These example projects are as follows:

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex1 presents a simple project that demonstrates how to properly initialize and start a µC/OS-III based application. This project is described in Chapter 4, "Running µC/OS-III and µC/Probe on the YRDKRX62N" on page 715.

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex2 demonstrates the accelerometer available in the RX62N. The inclination of the evaluation board is captured by the accelerometer to illuminate one of the LEDs in the LED circle. This project is described in Chapter 5, "PCB Tilt Direction using an Accelerometer" on page 735.

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex3 presents a project that measures some performance metrics on µC/OS-III. This project is described in Chapter 6, "Customizable Performance Measurements" on page 749.

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex4 presents a simulation of a Variable Frequency Drive (VFD) motor control using Pulse Width Modulation (PWM). For the simulation, a single PWM output is used and this output is filtered to produce a sine wave with frequency between 50 and 200 Hz. The generated sine wave is sampled back using an ADC and a Fast Fourier Transform (FFT) is performed on the sampled signal. The measured frequency is then used to alter the rotating frequency of the 12 LEDs mounted on the YRDKRX62N. This project is described in Chapter 7, "Motor Drive Simulation" on page 763.

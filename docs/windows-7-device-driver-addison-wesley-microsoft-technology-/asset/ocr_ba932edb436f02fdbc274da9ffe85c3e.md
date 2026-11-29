# Windows 7 User Mode Drivers Overview and Operation

The Windows Driver Foundation (WDF) contains a framework for the creation of User Mode Drivers. The User Mode Driver Framework (UMDF) is designed to support protocol device classes such as cameras and portable music players. It integrates the installation and management of these devices with standard operating system facilities, such as I/O and Plug and Play and power management.

UMDF is based on the same conceptual driver programming model as the Kernel Mode Driver Framework (KMDF) that is also part of WDF. However, the two frameworks implement the model with different components, device-driver interfaces (DDIs), and data structures. KMDF includes some objects that are available only in kernel mode, and UMDF includes some objects that are available only in user mode.

Like KMDF, UMDF provides intelligent defaults, so that driver developers can focus on their device hardware and avoid writing code to perform many common driver tasks. Instead, that code is built into the framework, thus making vendor-written drivers smaller, ensuring greater code reuse, and providing for global bug fixes by Microsoft.

This chapter describes the architecture and features of UMDF and outlines the requirements for drivers that use UMDF (sometimes called UMDF-based drivers or simply UMDF drivers).
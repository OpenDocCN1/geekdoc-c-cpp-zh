# 8.4.3 The Build

The following procedure shows how to build Featured Toaster. For simplicity, assume that the WDK's root folder is C:\WinDDK\6000.

+   1. Launch the Windows 7 Checked Build Environment console window. It opens in the c:\WinDDK\6000 folder.
+   2. Use cd to move to the project folder. The project folder is at C:\WinDDK\6000\src\kmdf\toaster\func\Featured.
+   3. Build the project by running the following command. This isn't the only way to build the project, but it's a commonly used set of flags.
+      ```
+      build -cez
+      ```

The output files go in the featured\objchk\w7_x86\i386 subfolder.

# 8.5 Installing a KMDF Driver

Drivers must be installed before they can be used—either by the developer to test and debug the driver or by the end user who wants to use the related device. The procedures for installing a driver are distinctly different from those that are used to install applications. This section discusses how to create a WDF installation package and install it on a system.

There is a variety of ways to install drivers on a user's system. One common way is to simply attach the associated hardware to the user's system. The Plug and Play manager detects new hardware and prompts the user to insert a disk that contains the driver package. The system then installs the driver. Users can also install drivers manually with the New Hardware application in Control Panel.

KMDF driver packages contain at least three files in addition to the driver binaries:

+   - The KMDF co-installer dynamic-link library (DLL).
+   - An INF file.
+   - A digitally signed catalog (.cat) file. This file is not necessary for test installations.

Driver packages can optionally contain files such as icons, property sheet providers, supporting DLLs, and so on. This section discusses the relatively simple driver package and test-installation procedure for Featured Toaster.
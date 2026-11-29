drivers. If you are new to drivers, there are two primary reasons for this practice:

+   - Kernel Mode Drivers have essentially unrestricted access to the system. This means that a misbehaving driver can corrupt system memory and possibly the contents of the hard disk. Drivers under development invariably have bugs, and it is better to have any related damage happen to a stripped-down test computer that can be easily reformatted.

+   - Debugging Kernel Mode Drivers normally requires two computers: one to host the driver being debugged and one to host the debugging software. One important reason for this arrangement is that driver bugs often hang or crash the system. Hosting the debugger on a separate system protects it from crashing along with the target computer and allows you to immediately analyze the problem.

This section describes how to install **Featured Toaster** on a test computer. The driver is installed on a **root-enumerated** physical device object, which is the simplest approach. More commonly, drivers are installed on a **bus-enumerated** physical device object. The Toaster sample also includes a bus driver that can be used for this type of installation.

Remember that **Featured Toaster** is a software driver, not a device driver. This means that there is nothing for the Plug and Play manager to detect, so the driver must be installed manually. Because the test driver is unsigned, installing it requires administrator rights and an extra step. For a more streamlined process, install a test certificate on the test computer and use the certificate to sign the package. The steps involved in installing the **Featured Toaster** are as follows:

+   1. Copy the driver binary (**WdfFeatured.sys**) and **INF** file (**WdfFeatured.inf**) to installable media such as a USB drive.

+   2. Copy the **WDF co-installer** to the same media.

+   3. Put the media on the test computer, start the Control Panel **Add Hardware** wizard, and go to page 2.

+   4. Page 2: Click Yes, I Have Already Added the Hardware.

+   5. Page 3: Select Add a New Hardware Device, from the bottom of the list.

+   6. Page 4: Click Install the Hardware That I Manually Select From a List.
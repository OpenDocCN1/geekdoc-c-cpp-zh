Installing Eclipse consists of uncompressing the download into a new folder. When that's done, run the eclipse executable. When it starts for the first time, create a new workspace for your Android development projects.

# Using the Eclipse Plug-In

The ADT plug-in for Eclipse simplifies your Android development by integrating the developer tools, including the emulator and class-to-dex converter, directly into the IDE. While you don't have to use the ADT plug-in, it does make creating, testing, and debugging your applications faster and easier.

The ADT plug-in integrates the following into Eclipse:

+   > An Android Project Wizard that simplifies creating new projects and includes a basic application template
+   > Forms-based manifest, layout, and resource editors to help create, edit, and validate your XML resources
+   > Automated building of Android projects, conversion to Android executables (.dex), packaging to package files (.apk), and installation of packages onto Dalvik virtual machines
+   > The Android Virtual Device manager, which lets you create and manage virtual devices hosting emulators that run a specific release of the Android OS and with set memory constraints
+   > The Android Emulator, including control of the emulator's appearance and network connection settings, and the ability to simulate incoming calls and SMS messages
+   > The Dalvik Debug Monitoring Service (DDMS), which includes port forwarding, stack, heap, and thread viewing, process details, and screen-capture facilities
+   > Access to the device or emulator's file system, enabling you to navigate the folder tree and transfer files
+   > Runtime debugging, so you can set breakpoints and view call stacks
+   > All Android/Dalvik log and console outputs

Figure 2-1 shows the DDMS perspective within Eclipse with the ADT plug-in installed.

# Installing the ADT Plug-In

Install the developer tools plug-in by following these steps:

+   1. Select Help > Install New Software... from within Eclipse.
+   2. In the resulting dialog box enter the following address into the Work With text entry box and press Enter: https://dl-ssl.google.com/android/eclipse/
+   3. Eclipse will now search for the ADT plug-in. When finished it will display the available plug-in, as shown in Figure 2-2. Select it by clicking the checkbox next to the Developer Tools root node, and click Next.
+   4. Eclipse will now download the plug-in. When it's finished, ensure both the Android DDMS and Android Developer Tools plug-ins are selected and click Next.
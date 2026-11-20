# # Installing the JDK

After you download the JDK file, you can install it by running the executable file you downloaded. The procedure varies slightly depending on your operating system, but basically, you just run the JDK installation program file after you download it, as follows:

+   - On a Windows system, open the folder in which you saved the installation program and double-click the installation program's icon.

+   - On a Linux or Solaris system, use console commands to change to the directory to which you downloaded the file and then run the program.

After you start the installation program, it prompts you for any information that it needs to install the JDK properly, such as which features you want to install and what folder you want to install the JDK in. You can safely choose the default answer for each option.

# # Perusing the JDK folders

When the JDK installs itself, it creates several folders on your hard drive. The locations of these folders vary depending on your system, but in all 32-bit versions of Windows, the JDK root folder is in the path Program Files\Java on your boot drive. On 64-bit versions of Windows, the root folder will be either Program Files\Java or Program Files (x86)\Java. The name of the JDK root folder also varies, depending on the Java version you've installed. For version 1.8, the root folder is named jdk1.8.0.

Table 2-1 lists the subfolders created in the JDK root folder. As you work with Java, you'll refer to these folders frequently.

Table 2-1 Subfolders of the JDK Root Folder

| Folder | Description |
| :--- | :--- |
| bin | The compiler and other Java development tools. |
| demo | Demo programs you can study to see how to use various Java features. |
| docs | The Java API documentation. |
| include | This library contains files needed to integrate Java with programs written in other languages. |
| jre | The Runtime Environment files. |
| lib | Library files, including the Java API class library. |
| Sample | Sample code. |
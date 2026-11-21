# # How to create and view the installation files for a Setup program

When you finish configuring an InstallShield project, you build it to generate the files that will be used to install the application. By default, the files that are required for a DVD installation are generated. That includes the setup.exe file that can be executed to install the application. Then, you can burn these files to a DVD.

Before you can do that, though, you need to know where the generated files are stored. To find out, you can click the Open Release Folder button in the InstallShield toolbar (the one with the folder icon on it). In figure 26-12, for example, you can see that the installation files for the Future Value application were stored in the FutureValueSetup\\Express\\DVD-5\\DiskImages\\Disk1 subfolder of the project folder for the FutureValueSetup project.

You can also install an application from a CD using a similar technique. To do that, you need to select the CD_ROM option from the Solution Configurations combo box before you build the InstallShield project.

Another Solution Configurations option you may want to use is SingleImage. If you select this option, only a setup.exe file is generated. Then, you can store that file in a central location such as on a server, and you can run it from any computer to install it on that computer.
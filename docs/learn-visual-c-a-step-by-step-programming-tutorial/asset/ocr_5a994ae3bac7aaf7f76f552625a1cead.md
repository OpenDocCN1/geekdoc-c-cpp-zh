# Setup Wizard

As mentioned earlier, to allow someone else to install and run your Visual C# database application requires more than just a simple transfer of the executable file. Visual C# provides Setup Wizard that simplifies this task of application deployment.

> Note: Setup Wizard must be a part of your Visual Studio installation. To download and install Setup Wizard, use the following link: https://visualstudiogallery.msdn.microsoft.com/f1cc3f3e-c300-40a7-8797-c509fb8933b9

Setup Wizard will build a Setup program that lets the user install the application (and other needed files) on their computer. At the same time, Program menu entries, desktop icons and application removal programs are placed on the user's computer.

The best way to illustrate use of Setup Wizard is through an example. In these notes, we will build a Setup program for our Note Editor example. Follow the example closely to see all steps involved. All results of this example will be found in the Example 6-5 and Note Editor folders of the LearnVB\VB Code\Class 6 folder. Let's start.

Open the Note Editor project (Example 6-4). Attach an icon to the Titles form (one possible icon, NOTE.ICO, is included in the project folder). The form should look like this with its new icon:

![](bbox=[0.01, 0.47, 0.38, 0.67])

Assign this same icon to the application using the steps mentioned earlier:

![](bbox=[0.01, 0.73, 0.66, 0.98])
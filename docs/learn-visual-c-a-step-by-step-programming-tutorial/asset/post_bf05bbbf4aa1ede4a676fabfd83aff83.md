

```
return;
}
else
{
    this.Close();
}
}
```

```
If mnuFmtBold is clicked, the program toggles the current bold status: private void mnuFmtBold_Click(object sender, EventArgs e) {
   // Toggle bold font status
   mnuFmtBold.Checked = !mnuFmtBold.Checked;
   ChangeFont();
}
```

```
If mnuFmtItalic is clicked, the program toggles the current italic status: private void mnuFmtItalic_Click(object sender, EventArgs e) {
   // Toggle italic font status
   mnuFmtItalic.Checked = !mnuFmtItalic.Checked;
   ChangeFont();
}
```

```
If mnuFmtUnderline is clicked, the program toggles the current underline status: private void mnuFmtUnderline_Click(object sender, EventArgs e) {
   // Toggle underline font status
   mnuFmtUnderline.Checked = !mnuFmtUnderline.Checked; ChangeFont();
}
```

```
If either of the three size sub-menus is clicked (we use one method for all three Click events), indicate the appropriate check mark location and change the font size: private void mnuSize_Click(object sender, EventArgs e) {
   //determine which size was clicked
   string sizeClick = ((ToolStripMenuItem) sender).Text; mnuFmtSizeSmall.Checked = false;
   mnuFmtSizeMedium.Checked = false;
   mnuFmtSizeLarge.Checked = false;
   switch (sizeClick)
   {
      case "&Small":
         fontSize = 8;
         mnuFmtSizeSmall.Checked = true;
         break;
      case "&Medium":
         fontSize = 12;
         mnuFmtSizeMedium.Checked = true;
         break;
      case "&Large":
         fontSize = 18;
         mnuFmtSizeLarge.Checked = true;
         break;
   }
   ChangeFont();
}
```

7. Save your application (saved in Example 6-4 folder in LearnVCS\VN Code\Class 6 folder). We will use it again in Class 7 where we'll learn how to save and open text files created with the Note Editor. Test out all the options. Notice how the toggling of the check marks works. Try the shortcut keys. Here's some text I wrote – note the appearance of the scroll bar since the text exceeds the size allotted

![](img/da3db8c23c9184c7b36b2733f0aad18a_580_0.png)

to the text box:

Notice whatever formatting is selected is applied to all text in the control. You cannot selectively format text in a text box control. In Class 10, we look at another control, the rich text control that does allow selective formatting.

## Distribution of a Visual C# Windows Application

I bet you're ready to show your friends and colleagues some of the applications you have built using Visual C#. Just give them a copy of all your project files, ask them to buy and install Visual C# and learn how to open and run a project. Then, have them open your project and run the application. I think you'll agree this is asking a lot of your friends, colleagues, and, ultimately, your user base. We need to know how to run an application **without** Visual C#.

To run an application without Visual C#, you need to create an **executable** version of the application. So, how is an executable created? A little secret ... Visual C# builds an executable version of an application every time we run that application! In every project folder is a sub-folder named **Bin\Debug**. The executable file is in that folder. Open the Bin/Debug folder for any project you have built and you'll see a file with your project name of type **Application**. For example, using Windows Explorer to open the Bin/Debug folder for Example 6-4 shows:

![](img/da3db8c23c9184c7b36b2733f0aad18a_583_0.png)

The file named **Example 6-4.exe** (of size 12 KB) is the executable version of the application. If I make sure Visual C# is not running and double-click this file, the following appears:

![](img/da3db8c23c9184c7b36b2733f0aad18a_583_1.png)

Voila! The Note Editor application is running outside of the Visual C# IDE!

So distributing a Visual C# application is as simple as giving your user a copy of the executable file, having them place it in a folder on their computer and double-clicking the file to run it? Maybe. This worked on my computer (and will work on yours) because I have a very important set of files known as the **.NET Framework** installed (they are installed when Visual C# is installed). Every Visual C# application needs the .NET Framework to be installed on the hosting computer. The .NET Framework is central to Microsoft's .NET initiative. It is an attempt to solve the problem of first determining what language (and version) an application was developed in and making sure the proper run-time files were installed. The .NET Framework supports all Visual Studio languages, so it is the only runtime software need by Visual Studio applications.

The next question is: how do you know if your user has the .NET Framework installed on his or her computer? And, if they don't, how can you get it installed? These are difficult questions. For now, it is best to assume your user does not have the .NET Framework on their computer. It is new technology that will take a while to get disseminated. Once the .NET Framework is included with new Windows operating systems, most users will have the .NET Framework and it can probably be omitted from any distribution package. Also, to use the .NET Framework requires Windows 2000, NT or XP. At this time, you cannot run Visual C# developed applications on Windows 9X machines.

So, in addition to our application's executable file, we also need to give a potential user the Microsoft .NET Framework files and inform them how to install and register these files on their computer. Things are getting complicated. Further complications for application distribution are inclusion and installation of ancillary data files, graphics files and configuration files. Fortunately, Visual C# offers help in distributing, or deploying, applications.

Visual C# uses Setup Wizard for deploying applications. Setup Wizard will identify all files needed by your application and bundle these files into a Setup program. You distribute this program to your user base (usually on a CD-ROM). Your user then runs the resulting Setup program. This program will:

- Install the application (and all needed files) on the user's computer.
- Add an entry to the user's Start/Programs menu to allow execution of your application.
- Add an icon to the user's desktop to allow execution of your application.

We'll soon look at use of Setup Wizard to build a deployment package for a Visual C# application. First, let's quickly look at the topic of icons.

## Application Icons

Notice there is an icon file that looks like a little, blank Windows form associated with the application executable. And, notice that whenever you design a form in the Visual C# IDE (and run it), a small icon appears in the upper left hand corner of the form. Icons are used in several places in Visual C# applications: to represent files in Windows Explorer, to represent programs in the Programs menu, to represent programs on the desktop and to identify an application removal tool. Icons are used throughout applications. The default icons are ugly! We need the capability to change them.

Changing the icon connected to a form is simple. The idea is to assign a unique icon to indicate the form’s function. To assign an icon, click on the form’s Icon property in the properties window. Click on the ellipsis (...) and a window that allows selection of icon files will appear. The icon file you load must have the .ico filename extension and format.

A different icon can be assigned to the application. This will be the icon that appears next to the executable file’s name in Windows Explorer, in the Programs menu and on the desktop. To choose this icon, first make sure the project file is highlighted in the Solution Explorer window of the IDE. Choose the View menu item and select Property Pages. Select the Application page and this window will appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_587_0.png)

The icon is selected in the Icon drop-down box. You can either choose an icon already listed or click the ellipsis (...) that allows you to select an icon using a dialog box. Once you choose an icon, two things will happen. The icon will appear on the property pages and the icon file will be added to your project’s folder. This will be seen in the Solution Explorer window.

The Internet and other sources offer a wealth of icon files from which you can choose an icon to assign to your form(s) and applications. But, it’s also fun to design your own icon to add that personal touch.

It is possible to create your own icon using Visual Studio. To do this, you need to understand use of the Microsoft Paint tool. We will show you how to create a template for an icon and open and save it in Paint. To do this, we assume you have some basic knowledge of using Paint. For more details on how to use Paint, go to the internet and search for tutorials.

To create an icon for a particular project, in Solution Explorer, right-click the project name, choose Add, then New Item. This window will appear:


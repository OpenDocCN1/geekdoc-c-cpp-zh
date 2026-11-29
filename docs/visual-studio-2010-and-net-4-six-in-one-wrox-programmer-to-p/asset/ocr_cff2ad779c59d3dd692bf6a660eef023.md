> Chapter 6 discusses in detail the Visual Studio SDK, and shows several examples of its application, including Visual Studio Packages and Editor extensions. You can download Visual Studio 2010 SDK through the Visual Studio Development Center (http://msdn.com/vsx). It is about 12 MB. Its installation is straightforward and takes about two minutes.

Microsoft created a Visual Studio project template to develop Start Pages. This template can be found among the online templates. The first time you want to create a project with this template, select the File > New > Project command to display the New Project dialog. Click the Online Templates tab and select the Visual Studio Extensions category. In this category, you can locate the Custom Start Page Project Template, as shown in Figure 5-26.

![](bbox=[0.105, 0.36, 0.75, 0.7])

FIGURE 5-26: Locating the Custom Start Page Project Template

Name the project SimpleStartPage. When you click OK, Visual Studio downloads the project template and starts installing it, asking you for a confirmation. After you confirm the installation, the project is created. The next time you want to create a Start Page, you'll find the template under the Installed Template tab, so you do not have to download it again.

Build and run the project without debugging by pressing Ctrl+F5. When you start it, a new instance of Visual Studio (the Experimental Instance) is launched, and it uses the default Start Page. Go to Tools > Options and select the Startup option page under the Environment category, as shown in Figure 5-25. Now, drop down the Customize Start Page combo box and select the “Installed Extension SimpleStartPage” item. When you click OK, the page is changed to the new one that is implemented by the SimpleStartPage project, as shown in Figure 5-27.


| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 | 4 |
| Datsun 710 | 22.8 | 4 | 108.0 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 | 1 |
| Hornet 4 Drive | 21.4 | 6 | 258.0 | 110 | 3.08 | 3.215 | 19.44 | 1 | 0 | 3 | 1 |
| Hornet Sportabout | 18.7 | 8 | 360.0 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 3 | 2 |
| Valiant | 18.1 | 6 | 225.0 | 105 | 2.76 | 3.460 | 20.22 | 1 | 0 | 3 | 1 |
| Duster 360 | 14.3 | 8 | 360.0 | 245 | 3.21 | 3.570 | 15.84 | 0 | 0 | 3 | 4 |
| Merc 240D | 24.4 | 4 | 146.7 | 62 | 3.69 | 3.190 | 20.00 | 1 | 0 | 4 | 2 |
| Merc 230 | 22.8 | 4 | 140.8 | 95 | 3.92 | 3.150 | 22.90 | 1 | 0 | 4 | 2 |
| Merc 280 | 19.2 | 6 | 167.6 | 123 | 3.92 | 3.440 | 18.30 | 1 | 0 | 4 | 4 |
| Merc 280C | 17.8 | 6 | 167.6 | 123 | 3.92 | 3.440 | 18.90 | 1 | 0 | 4 | 4 |
| Merc 450SE | 16.4 | 8 | 275.8 | 180 | 3.07 | 4.070 | 17.40 | 0 | 0 | 3 | 3 |

### FIGURE 29-10

When the Variable Explorer opened, the scope was set to the current method by default. You can change the scope if there are different variables you want to explore. Above the list of variables and their values, there is a dropdown list. This list contains all of the packages that have been installed as well as a scope called .GlobalEnv. This scope contains all of the variables and functions defined at the command-line level. So if you choose .GlobalEnv, you will see the say_hello function.

### Workspaces

The idea behind a workspace is to allow you to change where your scripts are running, while maintaining a comparable user experience regardless of where the execution takes place. From a practical perspective, it is likely that you will be developing your R scripts against a subset of the actual data. At some point, you will need to run your script against real data. Workspaces allow you to both define and quickly switch between workspaces.

Figure 29-11 shows a Workspaces window. You can display it using Ctrl+9 or the R Tools > Windows > Workspaces menu option.

![](img/4b094f2fedf2a850ca45ab75a3c83389_878_0.png)

### FIGURE 29-11

You can see three separate workspaces have been defined. The Microsoft R Client is the engine that is defined by default when the Data Science and Analytic workload is installed. On this machine, the CRAN 3.4.0 engine has been installed and a workspace has been created that points to the CRAN server. As well, a workspace has been defined against a remote instance of an R Server that is running in Azure.

To define a new workspace, click on the Add link. A section is displayed within the Workspaces window, as seen in Figure 29-12.

![](img/4b094f2fedf2a850ca45ab75a3c83389_879_0.png)

### FIGURE 29-12

Provide a name for your entry and either a URL or a path to the R Server executables. For remote entries, you'll need to provide a URL. If you have installed different versions of R locally, then a path is sufficient.

The R Interactive window works against the currently active workspace. This is denoted by a green checkmark in the icon to the left of the name. Currently the Microsoft R Client is the active workspace. To change the workspace, click on the right-pointing arrow icon. This not only changes the workspace, but causes messages indicating the details about the new instance to be displayed. From that point forward, any executed commands will be run on the remote server.

### Plotting Windows

One of the strengths of R is its ability to visualize data. Along with some built-in functionality, there are a number of libraries that are available to facilitate this capability. A frequently used one is called ggplot. But to get you started, let's look at the basic plotting functionality. Execute the following command in the interactive window:

```
plot(mtcars$mpg)
```

This generates a plot of the mpg column (for Miles per Gallon) in the mtcars dataset. The result can be seen in Figure 29-13.

![](img/4b094f2fedf2a850ca45ab75a3c83389_880_0.png)

### FIGURE 29-13

A second dimension can be added to this plot by executing a slightly different command:

```
plot (mtcars$mpg,mtcars$disp)
```

The result, seen in Figure 29-14, maps the miles per gallon against the engine displacement.

![](img/4b094f2fedf2a850ca45ab75a3c83389_881_0.png)

### FIGURE 29-14

Naturally, there are R functions that will let you generate line graphs, add labels and legends, and change colors for the various elements. But that gets more into the realm of R and out of the realm of Visual Studio. In the plot window, you do have a number of options available to you.

The first couple of icons allow you to manipulate plot windows. The first icon lets you create a new plot window. The plot command sends its output to the currently active plot window. Creating a plot window starts a new window and makes it the active one. The second icon is used to activate that plot window, making it the target for the interactive window's commands.

The next three icons are used to work with the plot history. The first icon launches the Plot History window (Figure 29-15).

![](img/4b094f2fedf2a850ca45ab75a3c83389_882_0.png)

### FIGURE 29-15

These are the most recently created plots. You can zoom in or out on the plots or show them in the window using the Show Plot icon or by clicking the Show Plot option in the context menu.

Back in the plot window, to the right of the Plot History icon, there are two arrows that let you navigate back and forth through the plot history.

The next four icons let you convert the plot to a different format. It can be saved as an image (.png) or an Adobe Acrobat (.pdf) file. It can also be copied to the clipboard as a bitmap (.bmp) or a Windows Metafile (.wmf).

The last two icons let you remove the last plot that you added to the plot window or to just clear all of the plots from the window. Once the plots have been cleared, they are also removed from the Plot History window.

### SUMMARY

If analyzing data is in the list of tasks you need to do regularly (or you’re supporting people who do so), then the R language is an incredibly useful tool. With the extensibility provided by Visual Studio, R Tools for Visual Studio has been integrated into the development environment quite seamlessly. In this chapter, we looked at some of the ways that Visual Studio can help increase the productivity of a data analyst who is working with R, both while using the tool and while creating an R Project.

## PART IX

### Debugging

- CHAPTER 30: Using the Debugging Windows
- CHAPTER 31: Debugging with Breakpoints

## 30 Using the Debugging Windows

### WHAT’S IN THIS CHAPTER?

- Learning basic debugging concepts in Visual Studio, including breakpoints and DataTips
- Understanding the debugging windows in Visual Studio

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The **wrox.com** code downloads for this chapter can be found at www.wrox.com by searching for this book’s ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

Debugging an application is one of the more challenging tasks developers must tackle, but correct use of the Visual Studio 2017 debugging windows can help you analyze the state of the application and determine the cause of any bugs. This chapter examines the numerous windows available in Visual Studio 2017 to support you in building and debugging applications.

### THE CODE WINDOW

The most important window for debugging purposes is the code window. With the capability to set breakpoints and step through code, this window is the starting point for almost all debugging activities. Figure 30-1 shows a simple snippet of code with both a breakpoint (red dot) and the current execution point (yellow arrow) visible.

![](img/4b094f2fedf2a850ca45ab75a3c83389_886_0.png)

### FIGURE 30-1

### Breakpoints

The first stage in debugging an application is usually to identify the area causing the error by setting a breakpoint and gradually stepping through the code. Chapter 31, “Debugging with Breakpoints,” covers in detail setting breakpoints and working with the current execution point. Breakpoints are marked in the code window with a red dot in the margin of the page and a colored highlighting of the code itself. When a breakpoint is encountered within a running application, the current execution point is marked with a yellow arrow in the margin, and the actual code is also highlighted in yellow. This marker can be dragged forward and backward to control the order of execution. However, you should do this judiciously because it can impact the behavior of the application.

### DataTips

After hitting a breakpoint, the application is paused, or is in Debug Mode. In this mode, you can retrieve information about current variables simply by hovering your mouse over the variable name. Figure 30-1 shows that the value of the name variable is currently “Kyle Johnson.” This debugging tooltip is commonly referred to as a DataTip, and you can use it not only to view the values of simple types, such as strings and integers, but also to drill down and inspect more complex object types, such as those made up of multiple nested classes.

> NOTE
> DataTips are used to both query and edit the value of a variable.


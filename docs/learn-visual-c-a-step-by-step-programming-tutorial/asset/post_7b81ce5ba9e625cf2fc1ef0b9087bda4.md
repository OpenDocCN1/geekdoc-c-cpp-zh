
## Installing a Visual C# Application

To install the program, simply run the Setup.exe program. These are the same brief instructions you need to provide a user. Users have become very familiar with installing software and running Setup type programs. Let's try the example just created and see what a nice installation interface is provided. Double-click the Setup.exe program from Example 8-3 and this introduction window should appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_606_0.png)

Click Next and you will be asked where you want the application installed.

After a few clicks, installation is complete and you will see:

![](img/da3db8c23c9184c7b36b2733f0aad18a_606_1.png)

After installing, look on your desktop. There should be an icon named Note Editor. Double-click that icon and the program will run. Similarly, the program can be accessed by clicking Start on your taskbar, then choosing All Apps. Click the Note Editor entry and the program runs. I think you'll agree the installer does a nice job.

## Class Review

After completing this class, you should understand:

- How to work with tab controls in a Visual C# application
- How to use general methods in a Visual C# application
- How to insert a menu structure into a Visual C# application using the MenuStrip control
- How to use the ContextMenuStrip control to add menus to controls
- The concept of a Font object and use of the FontDialog control
- How to design an icon using Icon Editor and how to assign an icon to a Visual C# application
- Use of the Setup Wizard to create a deployment package (Setup program) for a Visual C# application

## Practice Problems 6

### Problem 6-1. Tab Control Problem.
Build an application with three tabs on a tab control. On each tab, have radio buttons that set the background color of the corresponding tab page.

### Problem 6-2. Note Editor About Box Problem.
Most applications have a Help menu heading. When you click on this heading, at the bottom of the menu is an About item. Choosing this item causes a dialog box to appear that provides the user with copyright and other application information. Prepare such an About box (use a message box) for the Note Editor we build in this chapter (Example 6-4). Implement the About box in the application.

### Problem 6-3. Normal Numbers Problem.
There are other ways to generate random numbers in Visual C#. One is the NextDouble method (associated with the Random object) that returns a double type number between 0 and 1. These numbers produce what is known as a uniform distribution. This means all numbers come up with equal probabilities. Statisticians often need a 'bell-shaped curve' to do their work. This curve is what is used in schools when they 'grade on a curve.' Such a 'probability distribution' is spread about a mean with some values very likely (near the mean) and some not very likely (far from the mean). Such distributions (called normal distributions) have a specified mean and a specified standard deviation (measure of how far spread out possible values are). One way to simulate a single 'normally distributed' number, using the 'uniformly distributed' random number generator, is to sum twelve random numbers (from the NextDouble method) and subtract six from the sum. That value is approximately 'normal' with a mean of zero and a standard deviation of one. See if such an approximation really works by first writing a general method that computes a single 'normally distributed number.' Then, write general methods to compute the mean (average) and standard deviation of an array of values (the equations are found back in Exercise 2-1). See if the described approximation is good by computing a large number of 'normally approximate' numbers.

### Problem 6-4. Context Menu Problem.
Build an application with a single button control. When you click on the button, have a font dialog box appear, allowing you to change the font and color of the displayed text. When you right-click the button, have a context menu appear allowing you to change the background color of the button.

## Exercise 6

### US/World Capitals Quiz

Develop an application that quizzes a user on states and capitals in the United States and/or capitals of world countries. Or, if desired, quiz a user on any matching pairs of items – for example, words and meanings, books and authors, or inventions and inventors. Use a menu structure that allows the user to decide whether they want to name states (countries) or capitals and whether they want multiple choice or type-in answers. Thoroughly test your application. Design an icon for your program using the Image Editor or some other program. Create an executable file. Create a **Setup** program using the Setup Wizard. Try installing and removing the program from your computer. Or, give it to someone else and let him or her enjoy your nifty little program.

## 7. Sequential Files, Error-Handling and Debugging

## Review and Preview

In this class, we expand our Visual C# knowledge from past classes and examine a few new topics. We first study reading and writing sequential disk files. We then look at handling errors in programs, using both run-time error trapping and debugging techniques.

## Sequential Files

In many applications, it is helpful to have the capability to read and write information to a disk file. Information could be some computed data or perhaps information needed by your Visual C# project. Visual C# supports several file formats. We will look at the most common format: sequential files.

A sequential file is a line-by-line list of data that can be viewed with any text editor. Sequential access easily works with files that have lines with mixed information of different lengths. Hence, sequential files can include both variables and text data. When using sequential files, it is helpful, but not necessary, to know the order data was written to the file to allow easy retrieval.

The ability to read and generate sequential files is a very powerful capability of Visual C#. This single capability is the genesis of many applications I've developed. Let's examine a few possible applications where we could use such files. One possibility is to use sequential files to provide initialization information for a project. Such a file is called a configuration or initialization file and almost all applications use such files. Here is the idea:

![](img/da3db8c23c9184c7b36b2733f0aad18a_621_0.png)

In this diagram, the configuration file (a sequential file) contains information that can be used to initialize different parameters (control properties, variable values) within the Visual C# application. The file is opened when the application begins, the file values are read and the various parameters established.

Similarly, when we exit an application, we could have it write out current parameter values to an output configuration file:

![](img/da3db8c23c9184c7b36b2733f0aad18a_621_1.png)

This output file could then become an input file the next time the application is executed. We will look at how to implement such a configuration file in a Visual C# application.

Many data-intensive, or not-so intensive, Windows applications provide file export capabilities. For example, you can save data from a Microsoft Excel spreadsheet to an external file. The usual format for such an exported data file is a CSV (comma separated variables) sequential file. You can write a Visual C# application that reads this exported file and performs some kind of analysis or further processing of the data:

![](img/da3db8c23c9184c7b36b2733f0aad18a_621_2.png)

In the above example, the results of the Visual C# program could be displayed using Windows controls (text boxes, list boxes, picture boxes) or the program could also write another sequential file that could be used by some other application (say Microsoft Access or Microsoft Word). This task is actually more common than you might think. Many applications support exporting data. And, many applications support importing data from other sources. A big problem is that the output file from one application might not be


## 1.9 Viewing Your Results

How you view your output depends on what operating environment you are using and how you submit your program.

### SAS windowing environment

If you submit your program in the SAS windowing environment under Microsoft Windows, then your output will, by default, go to the Results Viewer window and be displayed in HTML. Under UNIX, your output will also be displayed in HTML by default, but it will be displayed in a separate web browser window. Under z/OS, output will display as text in the Output window.

### Batch mode

If you submit your program in batch mode, then your output will be in a file on your computer and you would use your operating environment's commands to view the output file (also called the listing). For example, if you execute your SAS program in batch mode on a UNIX system, then your output will be in a file with an extension .lst. To view the file, you can use either the cat or more commands.

### Results Viewer window

After submitting your program in the SAS windowing environment under Microsoft Windows, your results will go to the Results Viewer window. The Results Viewer window is automatically opened and appears on top of any of the other programming windows that are open. The following figure shows what your Results Viewer window might look like after submitting a program containing an ANOVA (Analysis of Variance) procedure. Notice that the Results Viewer window is automatically scrolled down so that you see the end of the procedure's output.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_34_0.png)

### Results window

When you have a lot of output, the Results window can be very helpful. The Results window is like a table of contents for your output. It lists each procedure that produces output, and if you open or expand the procedure in the Results tree, you can see each part of the procedure output. Expand the results tree, by clicking the plus (+) signs, or by right-clicking the result and selecting **Expand All**.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_35_0.png)

Double-click the output you want to see, and it will appear at the top of the Results Viewer window. The following figure shows what your Results Viewer window would look like after double-clicking the **Overall ANOVA** item in the Results Viewer window.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_35_1.png)

## 1.10 SAS Data Libraries

Before you can use a SAS data set, you have to tell SAS where to find it. You do that by setting up a SAS library. A SAS library is simply a location where SAS data sets (as well as other types of SAS files) are stored. Depending on your operating environment, a SAS library might be a folder or directory on your computer, or it might be a physical location like a hard drive, flash drive, or CD. To set up a library, all you have to do is make up a name for your library and tell SAS where it is. There are several ways to do this including using the LIBNAME statement (covered in sections 2.18 to 2.19) and using the New Library window in the SAS windowing environment.

When you start the SAS windowing environment, you see the basic SAS windows including the SAS Explorer window on the left. (If the Explorer window is under the Results window, click its tab to bring it forward.) If you double-click the Libraries icon, Explorer will open the Active Libraries window showing all the libraries that are currently defined. To go back to the previous window within Explorer, choose View -> Up one level from the menu bar, or click the Explorer window to make it active, and then click the Up One Level button on the toolbar.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_36_1.png)

### Active Libraries window

When you open the Active Libraries window, you will see at least three libraries: SASHELP, SASUSER, and WORK. You may have other libraries for specific SAS products (such as the MAPS library for SAS/GRAPH software), or libraries that have been set up by you or someone you work with. The SASHELP library contains information that controls your SAS session along with sample SAS data sets. The WORK library is a temporary storage location for SAS data sets. It is also the default library. If you create a SAS data set without specifying a library, SAS will put it in the WORK library, and then delete it when you end your session. If you make changes to the default settings for the SAS windowing environment, this information will be stored in the SASUSER library. You can also store SAS data sets, SAS programs, and other SAS files in the SASUSER library. However, many people prefer to create a new library for their SAS files.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_36_2.png)

## Creating a new library

You can create new SAS libraries using the New Library window. To open this window, either select **Tools ▶ New Library** from the menu bar, or right-click the Active Libraries window and choose **New** from the pop-up menu.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_1.png)

In the New Library window, type the name of the library you want to create. This name is called a libref, which is short for library reference. A libref must be 8 characters or fewer; start with a letter or underscore; and contain only letters, numerals, or underscores. In this window, the name BIKES has been typed in as the libref. In the Path field, enter the complete path to the folder or directory where you want your data sets to be stored, or click the **Browse...** button to navigate to the location. If you don't want to define your library reference every time you start up SAS, then check the **Enable at startup** box. Click **OK** and then your new library reference will appear in the Active Libraries window.

Here is the Active Libraries window showing the newly created BIKES library.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_37_2.png)

## 1.11 Viewing Data Sets in the Viewable Window

In addition to listing your current libraries and creating new libraries, you can also use SAS Explorer to open SAS data sets for viewing in Viewtable. When you are writing programs, it is always a good idea to check the data sets you create to make sure they are correct. Viewtable is one way you can look at your SAS data sets.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_38_0.png)

Start by double-clicking the Libraries icon in the Explorer window as shown in the previous section. This will open the Active Libraries window showing all the libraries that are currently defined on your system. If you double-click a library icon, SAS will open a Contents window showing you all the SAS files in that particular library.

To go back to the previous window within Explorer, choose View ▶ Up one level from the menu bar, or click the Explorer window to make it active, and then click the Up One Level button on the toolbar.

### Contents window

This window shows the contents of a library. SAS data sets are represented by an icon showing a little table of data and a red ball. The library shown on the right contains three data sets named CUSTOMERS, MODELS, and ORDERS. If you double-click a data set, SAS will open a Viewtable window showing that data set. (If you don't yet have any SAS data sets of your own, you can view sample data sets that are provided with SAS in the SASHELP library. The CLASS data set in the SASHELP library is a good one to view.)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_38_1.png)

### Viewtable window

This window allows you to create, browse, and edit data sets. When you first open SAS data sets, the data are in browse mode so you cannot make any changes. To switch to edit mode, select Edit ▶ Edit Mode from the menu bar. Creating and editing data sets using Viewtable is discussed in more detail in section 2.2. This picture shows the data set named MODELS from the BIKES library.

VIEWTABLE: Bikes.Models

| # | Model Name | Type of Bicycle | List Price | Frame Composition |
|---|---|---|---|---|
| 1 | Black Bora | Track | $7,995.00 | Aluminum |
| 2 | Data Beize | Road | $3,399.00 | CroMoly |
| 3 | Jet Stream | Track | $1,130.00 | CroMoly |
| 4 | Metal | Road | $1,995.00 | Carbon Comp |
| 5 | Norheater | Mountain | $889.00 | Aluminum |
| 6 | Aero | Mountain | $345.00 | Aluminum |
| 7 | Santacruz | Mountain | $2,255.00 | Titanium |
| 8 | Trade Wind | Road | $7,695.00 | Aluminum |

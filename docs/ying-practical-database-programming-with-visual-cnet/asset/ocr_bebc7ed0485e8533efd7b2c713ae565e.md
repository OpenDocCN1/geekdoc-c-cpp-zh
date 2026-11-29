in this book are stored in that folder. To display the requested faculty image in a form, the following operations need to be performed:

+   1. Copy all default faculty photos from the folder Image located at the accompanying ftp site (see Chapter 1 ), and paste them into our current client project folder, that is, into the Debug folder that is under our project's bin folder. For example, in this application, it is the folder C:\Chapter 9\WinClientSQLSelect\bin\Debug.

+   2. Develop the codes to perform this faculty image displaying.

Now let's develop the codes for this method. Open the code window from our client project, and type the codes shown in Figure 9.32 into this code window to create our method ShowFaculty(). The codes for this method are straightforward with no trick. A switch-case structure is used to pick up each associated or matched faculty image file based on the input faculty name. The selected faculty image file is passed as an argument to the system method Image.FromFile() and then is displayed in the PhotoBox control in this form window. A warning message will be displayed if no matched faculty image can be found.

![](bbox=[0.19, 0.42, 0.9, 0.92])

Figure 9.32 Codes for the ShowFaculty method.
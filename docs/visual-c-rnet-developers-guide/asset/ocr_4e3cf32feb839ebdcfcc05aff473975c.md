is choose a place to store the DSN information. The example uses the 'Chapter 07' folder on the source code CD.

+   2. Click the Look In drop-down list box. You'll see a list of directories and drives for the current machine. You can use any storage location for the DSN. I normally choose the database storage directory on the network. Using UNC (universal naming convention) directory paths means that everyone will access the DSN file using the same path. Note that you'll need to click Set Directory to change the default directory to the one you select using the Look In drop-down list box.

Tip The Up One Level button (next to the Look In drop-down list box) works just the way it does in Explorer. You can use this button to go up one directory at a time. Eventually, you'll end up at My Computer and see a listing of all the drives on your machine.

+   3. Click Add. You'll see a Create New Data Source dialog.

+   4. Choose one of the ODBC drivers in the list, then click Next. For this example, I again chose Access. You'll see the next page of the Create New Data Source dialog. This is where you'll choose a name and storage location for your data source. Click Browse and you'll see a 'File Open' type dialog box where you can choose a storage location. Type a filename and the ODBC wizard will automatically add DSN as the extension. I chose SAMPLE.DSN as the name for the DSN file in this example.

+   5. Click Next and you'll see a summary dialog like the one shown here. It tells you the parameters for the DSN you're going to create.

+   6. Click Finish. At this point, you'll see a modified version of the ODBC Microsoft Access Setup dialog. You won't be able to add information in the Data Source Name or Description fields as we did in the previous section. However, everything else will work the same way as before.

+   7. Make sure you enter the name of a database by clicking the Select button and then choosing the database you want to use. (You can also click Create if you want to create a new database.)

+   8. Click OK when you complete the configuration process. You'll see a new DSN file entry in the ODBC Data Source Administrator dialog.

Unlike the previous DSN that we created, this one actually creates a file that you can view and edit with a text editor. Figure 7-1 shows what my file looks like. Notice that it follows a standard INI file format. You can see the [ODBC] heading at the top. All of the settings I chose follow. This file will allow me to choose a data source from Visual C++, yet it's very easy to transfer from machine to machine. I could even change the locations as required during the installation process—this is a real plus when you don't know what kind of setup the user will have.

![](bbox=[0.19, 0.67, 0.57, 0.83])

Figure 7-1: The SAMPLE.DSN file contains all of the settings required to use my database from within Visual C++.

# Logging ODBC Transactions
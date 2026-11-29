
SAS Enterprise Guide can read just about any type of raw data file including delimited data files and fixed-column data files. In delimited data files, a delimiter separates the data values. CSV (comma-separated values) files use commas as delimiters. Other files may use a different delimiter such as a tab, semicolon, or space. Fixed-column data files are similar to delimited data files, but instead of having a delimiter separating the data values, the data values are lined up in tidy vertical columns. Reading raw data files is described in more detail in sections 2.8 and 2.9.

![](img/caa880643b9b1d677e94baf955919bde_185_0.png)

### Other software files

SAS Enterprise Guide can read files produced by many other types of software. When you install SAS Enterprise Guide, you get everything you need to read most PC data files. You do not need to install any additional software to read data in these formats:

- dBASE files
- HTML files
- IBM Lotus 1-2-3 files
- Microsoft Access files
- Microsoft Excel files
- Microsoft Exchange files
- Paradox files

However, if you have large PC data files, you may be able to improve performance by using SAS/ACCESS software. To read files this way, you must have SAS/ACCESS (either SAS/ACCESS Interface to PC Files or SAS/ACCESS Interface to ODBC, depending on the type of data files you are reading), and it must be installed on the same computer where SAS is installed. Then you select the option **Import the data using SAS/ACCESS Interface to PC Files whenever possible** in the Import wizard. Section 2.7 shows an example of reading a Microsoft Excel file.

![](img/caa880643b9b1d677e94baf955919bde_185_1.png)

If you have SAS/ACCESS Interface to PC Files software, you can also read data in these formats:

- JMP files
- SPSS save files in Microsoft Windows format (with a .sav extension)
- Stata files in Microsoft Windows format (with a .dta extension)

To read these files, select **Tasks ➤ Data ➤ Import Data** from the menu bar. A task icon will be added to your project, and the imported table will be saved in your WORK library. The WORK library is erased when you exit SAS Enterprise Guide. To recreate the table at a later time, just rerun the task.

SAS Enterprise Guide can read many other kinds of database files, including Oracle and DB2. To read these other database files, you must have the corresponding SAS/ACCESS product (such as SAS/ACCESS Interface to Oracle or SAS/ACCESS Interface to DB2) installed on the same computer where SAS is installed. Then you define a SAS data library on that computer using the corresponding SAS/ACCESS engine. The SAS data library tells SAS Enterprise Guide where to find the data file and how to read it.

## 2.2 Locations for Data

Before you can read a data file, you must tell SAS Enterprise Guide where to find it. For any particular file, there may be several ways to do this.

### Server List window

Most types of files can be brought into a project using the Server List window. This window appears in the Resources pane. To view the Server List window, select View ► Server List from the menu bar, or click the Server List icon in the Resources pane.

![](img/caa880643b9b1d677e94baf955919bde_186_0.png)

A SAS server is any computer running SAS software. The Server List window lists all the SAS servers that are available to you, and the files and SAS data libraries on those servers. To see more detail for any part of the list (such as Libraries or Files) click the plus signs (+).

![](img/caa880643b9b1d677e94baf955919bde_186_1.png)

### Libraries

A SAS data library is a set of SAS files residing in a particular location. Instead of referring to the location by its full path, you identify it by a short name, called a libref. Here are some libraries you are likely to see:

WORK is a special library for temporary data tables. The WORK library is erased when you exit SAS Enterprise Guide.

SASUSER is the default library for output data tables and is permanent on most systems, so your data tables will not be erased by SAS Enterprise Guide. However, on z/OS and some UNIX systems, SASUSER may be temporary. In some environments, SASUSER may be read-only. If you have more than one SAS server, then you may have a SASUSER library on each server.

EGTASK is another special library. If a library with this name has been defined on your system, then SAS Enterprise Guide will use it as the default for output data sets instead of SASUSER.

### Other ways to bring data into a project

Most types of files can be brought into a project by selecting either File ▶ Open ▶ Data, or File ▶ Import Data from the menu bar. For some types of files, opening the data produces the same result as importing it. For other types of files, importing produces a different result. See sections 2.7 to 2.9 for more information about importing Microsoft Excel and raw data files.

To bring JMP, SPSS, or Stata data files into a project, you must import them. See the preceding section for a description of how to do this.

You may have other libraries that have been defined for your use. This Server List window shows that a library named FAITLIB has been defined.

If you want to define your own libraries, there are several ways to do that. These include using the Assign Project Library task (see the next section), using the SAS Enterprise Guide Explorer, and submitting a LIBNAME statement from a Program window or via the OPTIONS window (see section 1.16).

To view the data sets in a SAS data library, click the plus sign (+) next to the library's name. You can add a data set to your project by clicking its name and dragging it into the Process Flow, or by right-clicking its name and selecting Add to Project from the pop-up menu. In this window, the Tours data set is being added to the project.

### Files

If you click Files in the Server List window, SAS Enterprise Guide will list the folders or directories on that SAS server. From there, you can navigate through the server's directory system to find the file you want. These files may be SAS data tables or other types of files such as Excel spreadsheets. The file extension for a standard SAS data table in Windows is .sas7bdat.

You can add a file to your project by clicking its name and dragging it into the Process Flow, or by right-clicking its name and selecting Add to Project from the pop-up menu.

Notice that the SAS data tables in the library FAITLIB are also listed under Files. That is because the FAITLIB data library points to that Windows subdirectory. If you add a SAS data table from Files, SAS Enterprise Guide will automatically define a library for you and give it a name like ECLIB000.

![](img/caa880643b9b1d677e94baf955919bde_187_0.png)

![](img/caa880643b9b1d677e94baf955919bde_187_1.png)

## 2.3 Assigning Libraries with the Assign Project Library Task

A SAS data library is a set of SAS files stored in a particular location. You use SAS data libraries to tell SAS Enterprise Guide where to find existing data tables, and where to save new ones. This section describes how to define SAS data libraries using the Assign Project Library task.

**Assign Project Library wizard** To define a project library, select **Tools ▶ Assign Project Library** from the menu bar. The Assign Project Library wizard will open. This wizard has four windows.

In the first window, type a name for your new library. The library name cannot be longer than eight characters; must start with a letter or underscore; and can contain only letters, numerals, and underscores. This name is called a *libref*, and it is like a nickname for your library. Next select the server where your data are stored. In this example, a library named FAITLIB is being created, and it will reside on the Local server. Click **Next** when you are done.

![](img/caa880643b9b1d677e94baf955919bde_188_0.png)

In the second window, you specify the engine. The SAS data engine determines the type of data that will reside in this library. Click the down-arrow on the box labeled **Engine type** to select the general type of engine, and then click the down-arrow on the box labeled **Engine** to select the engine. Depending on the engine type you choose, other options may appear in the lower portion of the window. For ordinary SAS data tables, use an engine type of **File System**, and the **BASE** engine. In the box labeled **Path**, type the path for your library, or click the **Browse** button to navigate to the location of your data. Click **Next** when you are done.

![](img/caa880643b9b1d677e94baf955919bde_188_1.png)

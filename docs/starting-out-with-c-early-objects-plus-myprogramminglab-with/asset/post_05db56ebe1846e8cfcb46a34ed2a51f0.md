
- Spreadsheets: Spreadsheet programs are used to work with numerical data. Numbers and mathematical formulas can be inserted into the rows and columns of the spreadsheet. The spreadsheet can then be saved in a file for later.
- Image editors: Image editing programs are used to draw graphics and edit images, such as the ones that you take with a digital camera. The images that you create or edit with an image editor are saved in files.
- Business operations software: Programs used in daily business operations rely extensively on files. Payroll programs keep employee data in files, inventory programs keep data about a company’s products in files, accounting systems keep data about a company’s financial operations in files, and so on.
- Web browsers: Sometimes when you visit a Web page, the browser stores a small file known as a cookie on your computer. Cookies typically contain information about the browsing session, such as the contents of a shopping cart.
- Games: Many computer games keep data stored in files. For example, some games keep a list of player names with their scores stored in a file. These games typically display the players’ names in order of their scores, from highest to lowest. Some games also allow you to save your current game status in a file so you can quit the game and then resume playing it later without having to start from the beginning.

Programmers usually refer to the process of saving data in a file as writing data to the file. When a piece of data is written to a file, it is copied from a variable in RAM to the file. This is illustrated in Figure 5-8. The term output file is used to describe a file that data is written to. It is called an output file because the program stores output in it.

### Figure 5-8 Writing data to a file

![](img/9245f44394d422ccff065269d9e9978e_311_0.png)

The process of retrieving data from a file is known as reading data from the file. When a piece of data is read from a file, it is copied from the file into a variable in RAM. Figure 5-9 illustrates this. The term input file is used to describe a file that data is read from. It is called an input file because the program gets input from the file.

### Figure 5-9 Reading data from a file

![](img/9245f44394d422ccff065269d9e9978e_312_0.png)

## Types of Files

In general, there are two types of files: text and binary. A text file contains data that has been encoded as text, using a scheme such as ASCII or Unicode. Even if the file contains numbers, those numbers are stored in the file as a series of characters. As a result, the file may be opened and viewed in a text editor such as Notepad. A binary file contains data that has not been converted to text. As a consequence, you cannot view the contents of a binary file with a text editor. In this chapter we will work only with text files. In Chapter 13 you will learn to work with binary files.

## File Access Methods

There are two general ways to access data stored in a file: sequential access and direct access. When you work with a sequential access file, you access data from the beginning of the file to the end of the file. If you want to first read a piece of data that is stored at the very end of the file, you have to first read all of the data that comes before it. You cannot jump directly to the desired data. This is similar to the way cassette tape players work. If you want to listen to the last song on a cassette tape, you have to either fast-forward over all of the songs that come before it or listen to them. There is no way to jump directly to a specific song.

When you work with a random access file (which is also known as a direct access file), you can directly access any piece of data in the file without reading the data that comes before it. This is similar to the way a CD player or an MP3 player works. You can jump directly to any song that you want to listen to.

This chapter focuses on sequential access text files. These files are easy to work with, and you can use them to gain an understanding of basic file operations. In Chapter 13 you will learn to work with random access and binary files.

## Filenames and File Stream Objects

Files on a disk are identified by a *filename*. For example, when you create a document with a word processor and then save the document in a file, you have to specify a filename. When you use a utility such as Windows Explorer to examine the contents of your disk, you see a list of filenames. Figure 5-10 shows how three files named `cat.jpg`, `notes.txt`, and `resume.doc` might be represented in Windows Explorer.

### Figure 5-10 Three files

![](img/9245f44394d422ccff065269d9e9978e_313_0.png)

Each operating system has its own rules for naming files. Many systems, including Windows, support the use of *filename extensions*, which are short sequences of characters that appear at the end of a filename preceded by a period. The files depicted in Figure 5-10 have the extensions `.jpg`, `.txt`, and `.doc`. The period is called a “dot”. So, for example, the filename `resume.doc` would be read “resume dot doc”. The extension usually indicates the type of data stored in the file. For example, the `.jpg` extension usually indicates that the file contains a graphic image compressed according to the JPEG image standard. The `.txt` extension usually indicates that the file contains text. The `.doc` extension usually indicates that the file contains a Microsoft Word document.

In order for a program to work with a file on the computer’s disk, the program must create a file stream object in memory. A *file stream object* is an object that is associated with a specific file and provides a way for the program to work with that file. It is called a “stream” object because a file can be thought of as a stream of data.

File stream objects work very much like the `cin` and `cout` objects. A stream of data may be sent to `cout`, which causes values to be displayed on the screen. A stream of data may be read from the keyboard by `cin` and stored in variables. Likewise, streams of data may be sent to a file stream object, which writes the data to the file it is associated with. When data is read from a file, the data flows from the file stream object associated with the file into variables.

## Setting Up a Program for File Input/Output

There are five steps that must be taken when a file is used by a program:

- 1. Include the header file needed to perform file input/output.
- 2. Define a file stream object.
- 3. Open the file.
- 4. Use the file.
- 5. Close the file.

Let's examine each of these, beginning with step 1.

Just as you need to include the iostream file in your program to use cin and cout, you need another header file to use files. The fstream file contains all the declarations necessary for file operations. You can include it with the following statement:

```
#include <fstream>
```

The fstream header file defines the data types ofstream, ifstream, and fstream. Before a C++ program can work with a file, it must define an object of one of these data types. The object will be “linked” with an actual file on the computer’s disk, and the operations that may be performed on the file depend on which of these three data types you pick for the file stream object. Table 5-1 lists and describes the file stream data types.

| File Stream Data Type | Description |
|---|---|
| ofstream | This stands for output file stream and is pronounced ‘o’ ‘f’ stream. An object of this data type can be used to create a file and write data to it. |
| ifstream | This stands for input file stream and is pronounced ‘i’ ‘f’ stream. An object of this data type can be used to open an existing file and read data from it. |
| fstream | This stands for file stream and is pronounced ‘f’ stream. An object of this data type can be used to open files for reading, writing, or both. |

NOTE: In this chapter we only discuss the ofstream and ifstream data types. The fstream type is covered in Chapter 13.

## Creating a File Stream Object and Opening a File

Before data can be written to or read from a file, two things must happen:

- A file stream object must be created.
- The file must be opened and linked to the file stream object.

The following code shows an example of opening a file for input (reading).

```
ifstream inputFile;
inputFile.open("Customers.txt");
```

The first statement defines an ifstream object named inputFile. The second statement calls the object’s open member function, passing the string “Customers.txt” as an argument. In this statement, the open member function opens the Customers.txt file and links it with the inputFile object. After this code executes, you will be able to use inputFile to read data from the Customers.txt file.

The following code shows an example of opening a file for output (writing).

```
ofstream outputFile;
outputFile.open("Employees.txt");
```

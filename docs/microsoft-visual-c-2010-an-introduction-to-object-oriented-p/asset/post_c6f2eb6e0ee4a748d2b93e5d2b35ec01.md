
(continued)

```csharp
if(File.Exists(fileName))
{
    Console.WriteLine("File exists");
    Console.WriteLine("File was created " +
    File.GetCreationTime(fileName));
    Console.WriteLine("File was last accessed " +
    File.GetLastAccessTime(fileName));
    Console.WriteLine("File was last written to " +
    File.GetLastWriteTime(fileName));
}
else
{
    Console.WriteLine("File does not exist");
}
}
```

Figure 14-1 The FileStatistics program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_683_0.png)

Figure 14-2 Two typical executions of the FileStatistics program

In the FileStatistics program in Figure 14-1, the file must be in the same directory as the program that is running.

The Directory class provides you with information about directories or folders. Table 14-2 lists some available methods in the Directory class.

| Method | Description |
| :--- | :--- |
| CreateDirectory() | Creates a directory |
| Delete() | Deletes a directory |
| Exists() | Returns true if the specified directory exists |
| GetCreationTime() | Returns a DateTime object specifying when a directory was created |
| GetDirectories() | Returns a string array that contains the names of the subdirectories in the specified directory |
| GetFiles() | Returns a string array that contains the names of the files in the specified directory |
| GetLastAccessTime() | Returns a DateTime object specifying when a directory was last accessed |
| GetLastWriteTime() | Returns a DateTime object specifying when a directory was last modified |
| Move() | Moves a directory to the specified location |

Table 14-2 Selected Directory class methods

Figure 14-3 contains a program that prompts a user for a directory and then displays a list of the files stored within it. Figure 14-4 shows two typical executions of the program.

```csharp
using System;
using System.IO;
public class DirectoryInformation
{
    public static void Main()
    {
        string directoryName;
        string[] listOfFiles;
        Console.Write("Enter a folder >> ");
        directoryName = Console.ReadLine();
        if(Directory.Exists(directoryName))
        {
            Console.WriteLine("Directory exists, " +
            "and it contains the following: ");
            listOfFiles = Directory.GetFiles(directoryName);
            for(int x = 0; x < listOfFiles.Length; ++x);
            Console.WriteLine(" {0}", listOfFiles[x]);
        }
        else
        {
            Console.WriteLine("Directory does not exist");
        }
    }
}
```

Figure 14-3 The DirectoryInformation program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_685_0.png)

Figure 14-4 Two typical executions of the DirectoryInformation program

## Computer Files and the File and Directory Classes

- 1. Temporary storage is nonvolatile; permanent storage is volatile.
- 2. When you write to a file, you copy data from RAM to a permanent storage device.
- 3. Most computer users organize their files into directories; the complete hierarchy of directories in which a file resides is its path.

The false statement is #1. Temporary storage is volatile; permanent storage is nonvolatile.

## Understanding Data Organization Within a File

Most businesses generate and use large quantities of data every day. You can store data in variables within a program, but this type of storage is temporary. When the application ends, the variables no longer exist, and the data is lost. Variables are stored in the computer's main or primary memory (RAM). When you need to retain data for any significant amount of time, you must save the data on a permanent, secondary storage device.

Businesses store data in a relationship known as the data hierarchy, as shown in Figure 14-5. The smallest useful piece of data to most people is the character. A character is any one of the letters, numbers, or other special symbols (such as punctuation marks) that comprise data. Characters are made up of bits (the zeros and ones that represent computer circuitry), but people who use data do not care whether the internal representation for an 'A' is 01000001 or 10111110; rather, they are concerned with the meaning of 'A'. For example, it might represent a grade in a course, a person's initial, or a company code.

C# uses Unicode to represent its characters. You first learned about Unicode in Chapter 1.

In computer terminology, a character can be any group of bits, and it does not necessarily represent a letter or number. Some of these do not correspond to characters in natural language; for example, some "characters" produce a sound or control your display. You also have used the "\n" character to start a new line.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_686_0.png)

Figure 14-5 Data hierarchy

You can think of a character as a unit of information instead of data with a particular appearance. For example, the mathematical character pi (π) and the Greek letter pi look the same, but have two different Unicode values.

The set of all the characters used to represent data on a particular computer is that computer's character set.

When businesses use data, they group characters into fields. A field is a character or group of characters that has some meaning. For example, the characters T, o, and m might represent your first name. Other data fields might represent items such as last name, Social Security number, zip code, and salary.

Fields are grouped together to form records. A record is a collection of fields that contain data about an entity. For example, a person's first and last names, Social Security number, zip code, and salary represent that person's record. When programming in C#, you have created many classes, such as an Employee class or a Student class. You can think of the data typically stored in each of these classes as a record. These classes contain individual variables that represent data fields. A business's data records usually represent a person, item, sales transaction, or some other concrete object or event.

The field used to uniquely identify each record in a sequential file is the key field.

Records are grouped to create files. Data files consist of related records, such as a company's personnel file that contains one record for each company employee. Some files have only a few records—perhaps your professor maintains a file for your class with 25 records—one record for each student. Other files contain thousands or even millions of records. For example, a large insurance company maintains a file of policyholders, and a mail-order catalog company maintains a file of available items. A data file is a sequential access file when each record is read in order of its position in the file. Usually, the records are stored in order based on the value in some field; for example, employees might be stored in Social Security number order, or inventory items might be stored in item number order.

When records are not used in sequence, the file is used as a random access file, which means that records can be accessed in any order.

Before an application can use a data file, it must open the file. A C# application opens a file by creating an object and associating a stream of bytes with that object. When you finish using a file, the program should close the file—that is, make the file no longer available to your application. Failing to close an input file (a file from which you are reading data) usually does not result in serious consequences; the data still exists in the file. However, if you fail to close an output file (a file to which you are writing data), the data might become inaccessible. You should always close every file you open, and you should close the file as soon as you no longer need it. Leaving a file open for no reason uses computer resources, and your computer's performance will suffer. Also, particularly within a network, another program might be waiting to use the file.

Frequently, business data is stored in databases. You will learn about databases in the next chapter.

Failing to close an input file for which only one client is allowed access at a time can present consequences for another application. For example, if your program leaves the company's inventory file open after adding a new item, the program that fills orders for customers might fail to work correctly.

## Understanding Data Organization Within a File

- 1. A field is a character or group of characters that has some meaning.
- 2. A record is a collection of data files that contain information about an entity.
- 3. A sequential access data file frequently contains records stored in order based on the value in some field.

The false statement is #2. A record is a collection of fields that contain data about an entity.

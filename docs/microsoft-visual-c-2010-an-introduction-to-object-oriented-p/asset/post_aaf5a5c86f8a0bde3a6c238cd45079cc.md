
QUALITY Every program example in the book, as well as every exercise, case project, and game solution, was tested by the author and again by a Quality Assurance team using Visual Studio 2010.

## Instructor Resources

The following supplemental materials are available when this book is used in a classroom setting. All of the teaching tools for this book are provided to the instructor on a single CD-ROM, and are also available for download at the companion site for the text (www.cengage.com/coursetechnology).

### ELECTRONIC INSTRUCTOR'S MANUAL

The Instructor's Manual that accompanies this textbook includes:

- Additional instructional material to assist in class preparation, including suggestions for lecture topics.
- Solutions to Review Questions, end-of-chapter programming exercises, debugging exercises, and Up For Discussion questions.

### EXAMVIEW®

This textbook is accompanied by ExamView, a powerful testing software package that allows instructors to create and administer printed, computer (LAN-based), and Internet exams. ExamView includes hundreds of questions that correspond to the topics covered in this text, enabling students to generate detailed study guides that include page references for further review. The computer-based and Internet testing components allow students to take exams at their computers, and save the instructor time by grading each exam automatically.

### POWERPOINT PRESENTATIONS

This book comes with Microsoft PowerPoint slides for each chapter. These slides are included as a teaching aid for classroom presentation; teachers can make them available on the network for classroom review or print them for classroom distribution. Instructors can add their own slides for additional topics they introduce to the class.

### SOLUTION FILES

Solutions to all “You Do It” exercises and end-of chapter exercises are provided on the Instructor Resources CD-ROM and on the Course Technology Web site at www.cengage.com/coursetechnology. The solutions are password protected.

### DISTANCE LEARNING

Cengage Learning is proud to present online test banks in WebCT and Blackboard to provide the most complete and dynamic learning experience possible. Instructors are encouraged to make the most of the course, both online and offline. For more information on how to access the online test bank, contact your local Course Technology sales representative.

## Acknowledgments

I would like to thank all of the people who helped to make this book a reality, especially Dan Seiter, the development editor, who once again worked against multiple, aggressive deadlines to make this book into a superior instructional tool. Thanks also to Alyssa Pratt, Senior Product Manager; Amy Jollymore, Acquisitions Editor; and Lisa Weidenfeld, Content Project Manager. I am grateful to be able to work with so many fine people who are dedicated to producing good instructional materials.

I am also grateful to the many reviewers who provided helpful comments and encouragement during this book's development, including Matthew Butcher, Mohave Community College; Dan Guilfette, Cochise College; and Jorge Vallejos, Columbus State Community College.

Thanks, too, to my husband, Geoff, for his constant support and encouragement. Finally, this book is dedicated to Andrea and Forrest, wishing them a lifetime of happiness together.

Joyce Farrell

## Read This Before You Begin

### To the User

To complete the debugging exercises in this book, you will need data files that have been created specifically for the book. Your instructor will provide the data files to you. You also can obtain the files electronically from the Course Technology Web site by connecting to www.cengage.com/coursetechnology and then searching for this book title. Note that you can use a computer in your school lab or your own computer to complete the exercises in this book.

The data files for this book are organized such that the examples and exercises are divided into folders named Chapter.xx, where xx is the chapter number. You can save these files in the same folders unless specifically instructed to do otherwise in the chapter.

### Using Your Own Computer

To use your own computer to complete the steps and exercises, you will need the following:

- **SOFTWARE** Microsoft Visual C# 2010, including the Microsoft.NET Framework. If your book came with a copy of the software, you may install it on your computer and use it to complete the material.
- **HARDWARE** Minimum requirements identified by Microsoft are a 1.6 GHz CPU, 1024 MB of RAM, 3 GB of available hard disk space, 5400 RPM hard disk drive, DirectX 9-capable video card that runs at 1280x1024 or higher display resolution, and a DVD-ROM drive.
- **OPERATING SYSTEM** Windows 7, Vista, or XP.
- **DATA FILES** You will not be able to complete the debugging exercises in this book using your own computer unless you have the data files. You can get the data files from your instructor, or you can obtain them electronically from the Course Technology Web site by connecting to www.cengage.com/coursetechnology and searching for this book title. Additionally, the data files include code for every example shown in a figure in the book.

### To the Instructor

To complete the debugging exercises and chapters in this book, your users must work with a set of data files. These files are included on the Instructor Resources CD. You can also obtain these files electronically through the Course Technology Web site at www.cengage.com/coursetechnology. Follow the instructions in the Help file to copy the user files to your server or stand-alone computer. You can view the Help file using a text editor such as WordPad or Notepad.

Once the files are copied, you can make copies for the users yourself or tell them where to find the files so they can make their own copies.

### License to Use Data Files

You are granted a license to copy the files that accompany this book to any computer or computer network used by people who have purchased this book.

## A First Program Using C#

In this chapter you will:

- Learn about programming
- Learn about procedural and object-oriented programming
- Learn about the features of object-oriented programming languages
- Learn about the C# programming language
- Write a C# program that produces output
- Learn how to select identifiers to use within your programs
- Improve programs by adding comments and using the System namespace
- Write and compile a C# program using the command prompt and using Visual Studio

Programming a computer is an interesting, challenging, fun, and sometimes frustrating task. It requires you to be precise and careful as well as creative. If you are, you will find that learning a new programming language expands your horizons.

C# (pronounced “C Sharp”) is a programming language that provides you with a wide range of options and features. As you work through this book, you will master many of them, one step at a time. If this is your first programming experience, you will learn new ways to approach and solve problems and to think logically. If you know how to program but are new to C#, you will be impressed by its capabilities.

In this chapter, you will learn about the background of programming that led to the development of C#, and you will write and execute your first C# programs.

### Programming

A computer **program** is a set of instructions that tell a computer what to do. Programs are also called **software**; software comes in two broad categories:

- System software describes the programs that operate the computer. Examples include operating systems such as Microsoft Windows, Mac OS X, and Linux.
- Application software describes the programs that allow users to complete tasks such as creating documents, calculating paychecks, and playing games.

The physical devices that make up a computer system are its **hardware**. Internally, computer hardware is constructed from circuitry that consists of small on/off switches; the most basic circuitry-level language that computers use to control the operation of those switches is called **machine language**. Machine language is expressed as a series of 1s and 0s—1s represent switches that are on, and 0s represent switches that are off. If programmers had to write computer programs using machine language, they would have to keep track of the hundreds of thousands of 1s and 0s involved in programming any worthwhile task. Not only would writing a program be a time-consuming and difficult task, but modifying programs, understanding others’ programs, and locating errors within programs all would be cumbersome. Additionally, the number and location of switches vary from computer to computer, which means you would need to customize a machine-language program for every type of machine on which the program had to run.

Fortunately, programming has become easier because of the development of high-level programming languages. A high-level programming

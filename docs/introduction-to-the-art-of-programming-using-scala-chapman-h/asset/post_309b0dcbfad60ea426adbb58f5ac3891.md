
- 4. One of the more famous predictions in the field of computing hardware is Moore's law. This is the term used to describe a prediction that the number of components on an integrated circuit will double roughly every 18 months. The name comes from Intel® co-founder Gordon Moore who noted in 1965 that the number had doubled every year from 1958 to that point and predicted that would continue for at least a decade. This has now led to exponential growth in computing power and capabilities for over five decades.³ Write a short report on the impact this has had on the field and what it might mean moving forward.

- 5. Investigate and write a short report on some developments in future hardware technology. Make sure to include things that could come into play when the physical limits of silicon are reached.

- 6. Investigate and write a short report on some developments in future software technology. What are some of the significant new application areas that are on the horizon? This should definitely include a look at artificial intelligence and robotics.

- 7. As computers run more and more of our lives, computer security and information assurance become more and more significant. Research some of the ways that computers are compromised and describe how this is significant for programmers writing applications and other pieces of software.

Additional exercises and projects can be found on the website.

## Chapter 2

## Getting to Know the Tools

| Section | Page |
|---------|------|
| 2.1 Unix/Linux (includes Mac OS X) | 18 |
| 2.1.1 Command-Line | 18 |
| 2.1.1.1 Files and Directories | 18 |
| 2.1.1.2 Aside | 22 |
| 2.1.1.3 Helpful Tips | 23 |
| 2.1.1.4 Permissions | 24 |
| 2.1.1.5 Compression/Archiving | 26 |
| 2.1.1.6 Remote | 27 |
| 2.1.1.7 Other Commands | 29 |
| 2.1.2 I/O Redirection | 30 |
| 2.1.3 Text Editors (vi/vim) | 31 |
| 2.2 Windows | 33 |
| 2.2.1 Command-Line | 34 |
| 2.2.1.1 Files and Directories | 34 |
| 2.2.2 Text Editors | 36 |
| 2.2.2.1 Edit | 36 |
| 2.2.2.2 Notepad | 36 |
| 2.2.2.3 Others | 36 |
| 2.2.3 Other Commands | 37 |
| 2.3 Scala Tools | 38 |
| 2.4 End of Chapter Material | 40 |
| 2.4.1 Summary of Concepts | 40 |
| 2.4.2 Exercises | 41 |

Everything you do on a computer involves the running of software. At the most basic level, your computer has some operating system on it that controls everything that happens, organizes data, and lets you execute other programs inside of it. What operating system and tool set you choose to use has a significant impact on how you go about doing things. This chapter walks you through some tools that you might use and might not be familiar with. It then moves on to look at some of the tools that are part of a standard Scala distribution that we will use through the rest of the book.

Your choice of tools begins with your choice of operating system. It is very likely that you are familiar with common graphical environments on a Windows PC or Macintosh environment. For that reason, we are not going to take time to introduce them. Instead, this chapter talks about how you interact with various operating systems using a text interface. There are a number of reasons why it is good to be able to use this type of interface. For our purposes, the most significant is that it is the way we will interact with some of the Scala tools that we will be using.

### 2.1 Unix/Linux (includes Mac OS X)

This section covers the environment you will encounter in a Linux and Unix environment. Mac OS X is built on top of BSD Unix so everything here applies to the Mac. If you are on a Mac you can open a console to get access to the command-line tools.

#### 2.1.1 Command-Line

Most people these days are used to the point and click approach of a Graphical User Interface, GUI. This is not how people have always interacted with computers. Indeed, a GUI takes a significant amount of processing power to run. For many years, computers had to have a simpler interface. Even today, there are times when you will need to interact with a computer without a GUI. This can happen when something goes wrong with the computer or if you need to use a computer that is located far away. There are also situations where people will need to not run a GUI on a computer simply because they don't want to waste the processing power.

Even when a computer is running a GUI, you can choose to interact using a command-line interface. The GUI can give you the ability to keep multiple command prompts open at once and using the command-line itself provides you with abilities that are not easily accomplished with a GUI. The reason why many people choose not to use a command prompt is that it does have a bit of a learning curve. You have to know some basic commands to be able to do anything. If you are going to spend much time working on computers it is worth putting in the small amount of effort to learn the basic commands for the command prompt interface on your OS. Odds are that you will find that not only does it speed things up on a regular basis, but there will be times when it allows you to do things that you simply could not do otherwise.

Figure 2.1 shows a terminal window under Linux that gives a command prompt. Your command prompt might look different than this. In general, the prompt should display some useful information followed by a character that signifies the end of the prompt. In this figure the prompt shows the user name and computer name followed by the current directory and a $. It is the $ that signifies the end of the prompt. Commands that you enter appear after the $. Anything that the command displays will be printed out below the prompt. After the command finishes, another prompt will be given.

##### 2.1.1.1 Files and Directories

In a GUI you organize your files in folders. You have icons that represent different file types or folders and you can place files/folders inside of folders to organize them. These concepts came from the systems already placed on the command-line. The only change is terminology. The term folder worked well from a graphical standpoint. On the command-line they have long been called directories.

The first set of commands we will learn about allow us to work with files and directories so that we can navigate around and do the types of things we are used to doing by clicking, double-clicking, or drag and dropping. Here is a list of commands with a brief description of each. You will notice that in general they are abbreviations for what they do.

- cat – Display the contents of one or more files.
- cd – Change directory.
- cp – Copy one file to another name or location.

![](img/ac77fa5629f6b6775571d77945ea990e_53_0.png)

FIGURE 2.1: An example of a Linux terminal with a command prompt.

- less – Display out the contents of one or more files with the ability to move forward and backward, search, etc. (Less is more than more.)
- ls – List the contents of a directory.
- mkdir – Make a directory.
- more – Display the contents of one or more files with the ability to page through or search.
- mv – Move a file to a new name or location.
- pwd – Stands for “print working directory”. This prints out the directory you are currently working in.
- rm – Remove a file.
- rmdir – Remove a directory if it is empty.

The big advantage of the command line is that each command can be followed by arguments. Just entering a command is like double-clicking on a program icon. It is the arguments that let you specify additional information. Most of these commands do not do anything unless you give them one or more file/directory names to work on.

To see how you go about using these commands we will begin with pwd. It is a very simple command and can come in handy when we are starting off, or if you have lost track of where you are in the directory structure. At the command prompt simply type in pwd and hit Enter. Exactly what you get will depend on many things, but it should print out one line of output showing you the current directory. It could look something like this.

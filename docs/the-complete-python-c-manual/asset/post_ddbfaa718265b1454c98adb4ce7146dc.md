
## Equipment Needed

You don't need to invest a huge amount of money in order to learn C++ and you don't need an entire computing lab at your disposal either. Providing you have a fairly modern computer, everything else is freely available.

### C++ SETUPS

Most, if not all, operating systems have C++ in their code, so it stands to reason that you can learn to program in C++ no matter what OS you're currently using.

![](img/b81521b57a17d06e8550659ac0dc5b51_85_0.png)

- **COMPUTER**
  Unless you fancy writing out your C++ code by hand on a sheet of paper (which is something many older coders used to do), a computer is an absolute must have component. PC users can have any recent Linux distro or Windows OS, Mac users the latest macOS.

![](img/b81521b57a17d06e8550659ac0dc5b51_85_1.png)

- **AN IDE**
  Just as with Python, an IDE is used to enter and execute your C++ code. Many IDEs come with extensions and plugins that help make it work better, or add an extra level of functionality. Often, an IDE provides enhancements depending on the core OS being used, such as being enhanced for Windows 10.

- **COMPILER**
  A compiler is a program that converts the C++ language into binary, so that the computer can understand. While some IDEs come with a compiler built in, others don't. Code::Blocks is our favourite IDE that comes with a C++ compiler as part of the package. More on this later.

![](img/b81521b57a17d06e8550659ac0dc5b51_85_2.png)

- **TEXT EDITOR**
  Some programmers much prefer to use a text editor to assemble their C++ code before running it through a compiler. Essentially you can use any text editor to write code, just save it with a .cpp extension. However, Notepad++ is one of the best code text editors available.

- **INTERNET ACCESS**
  While it's entirely possible to learn how to code on a computer that's not attached to the Internet, it's extraordinarily difficult. You need to install relevant software, keep it up to date, install any extras or extensions and look for help when coding. All of these require access to the Internet.

![](img/b81521b57a17d06e8550659ac0dc5b51_85_3.png)

- **TIME AND PATIENCE**
  Yes, as with Python, you're going to need to set aside significant time to spend on learning how to code in C++. Sadly, unless you're a genius, it's not going to happen overnight, or even a week. A good C++ coder has spent many years honing their craft, so be patient, start small and keep learning.

## OS SPECIFIC NEEDS

C++ will work in any operating system but getting all the necessary pieces together can be confusing to a newcomer. Here are some OS specifics for C++.

### LINUX

Linux users are lucky in that they already have a compiler and text editor built into their operating system. Any text editor allows you to type out your C++ code, when it's saved with a .cpp extension, use g++ to compile it.

![](img/b81521b57a17d06e8550659ac0dc5b51_86_0.png)

### WINDOWS

We have mentioned previously that a good IDE is Microsoft's Visual Studio. However, a better IDE and compiler is Code::Blocks, which is regularly kept up to date with a new release twice a year. Otherwise Windows users can enter their code in Notepad++, then compile it with MinGW as used by Code::Blocks.

![](img/b81521b57a17d06e8550659ac0dc5b51_86_1.png)

### RASPBERRY PI

The Raspberry Pi's operating system is Raspbian, which is Linux based. Therefore, you're able to write your code out using a text editor, then compile it with g++ as you would in any other Linux distro.

![](img/b81521b57a17d06e8550659ac0dc5b51_86_2.png)

### MAC

Mac owners will need to download and install Xcode to be able to compile their C++ code natively. Other options for the macOS include Netbeans, Eclipse or Code::Blocks. Note: the latest Code::Blocks isn't available for Mac due to a lack of Mac developers.

![](img/b81521b57a17d06e8550659ac0dc5b51_86_3.png)

## How to Set Up C++ in Windows

Windows users have a wealth of choice when it comes to programming in C++. There are plenty of IDEs and compilers available, including Visual Studio from Microsoft. However, in our opinion, the best C++ IDE to begin with is Code::Blocks.

### CODE::BLOCKS

Code::Blocks is a free C++, C and Fortran IDE that's feature rich and easily extendible with plug-ins. It's easy to use, comes with a compiler and has a vibrant community behind it.

### STEP 1

Start by visiting the Code::Blocks download site, at www.codeblocks.org/downloads. From there, click on the 'Download the binary releases' link to be taken to the latest downloadable version for Windows.

![](img/b81521b57a17d06e8550659ac0dc5b51_87_0.png)

### STEP 2

You can see that there are several Windows versions available. The one you want to download has 'mingw-setup.exe' at the end of the current version number. At the time of writing this is: codeblocks-17.12mingw-setup.exe. The difference is that the mingw-setup version includes a C++ compiler and debugger from TDM-GCC (a compiler suite).

![](img/b81521b57a17d06e8550659ac0dc5b51_87_2.png)

### STEP 3

When you've located the file, click on the Sourceforge.net link at the end of the line and a download notification window appears; click on Save File to start the download and save the executable to your PC. Locate the downloaded Code::Blocks installer and double-click to start. Follow the on-screen instructions to begin the installation.

![](img/b81521b57a17d06e8550659ac0dc5b51_87_1.png)

### STEP 4

Once you've agreed to the licencing terms, there is a choice of installation options available. You can opt for a smaller install, missing out on some of the components but we would recommend you opt for the Full option as default.

![](img/b81521b57a17d06e8550659ac0dc5b51_87_3.png)

### STEP 5

Next choose an install location for the Code::Blocks files. It's your choice, but the default will generally suffice, unless of course you have any special requirements. When you click Next, the install begins; when it's finished a notification pops up asking you if you want to start Code::Blocks now, so click Yes.

![](img/b81521b57a17d06e8550659ac0dc5b51_88_0.png)

### STEP 6

The first time Code::Blocks loads it runs an auto-detect for any C++ compilers you may already have installed on your system. If you don't have any, click on the first detected option, GNU GCC Compiler, and click the Default button to set it as the system's C++ compiler. Click OK when you're ready to continue.

![](img/b81521b57a17d06e8550659ac0dc5b51_88_1.png)

### STEP 7

When the program starts another message appears, informing you that Code::Blocks is currently not the default application for C++ files. You have a couple of options: to leave everything as it is or allow Code::Blocks to associate all C++ file types. Again, we would recommend you opt for the last choice to associate Code::Blocks with every supported file type.

![](img/b81521b57a17d06e8550659ac0dc5b51_88_2.png)

### STEP 8

Before you start using Code::Blocks it's worth explaining exactly why you need the added compiler. First, a compiler is a separate program that reads through your C++ code and checks it against the latest acceptable programming standards; this is why you need the most recently available compiler. This is currently C++17, with C++20 underway.

![](img/b81521b57a17d06e8550659ac0dc5b51_88_3.png)

### STEP 9

Essentially, computers work and understand only binary, ones and zeros, or Machine Language. Programming in binary isn't effective for human beings. For example, to output the words “Hello World!” to the screen in C++ would appear in binary as:

```
01100011 01101111 01110101 01110100 00100000
00111100 00111100 00100000 00100010 01001000
01100101 01101100 01101100 01101111 00100000
01010111 01101111 01110010 01101100 01100100
00100000 00100001
```

![](img/b81521b57a17d06e8550659ac0dc5b51_88_4.png)

### STEP 10

The compiler therefore takes what you've entered as C++ code and translates that to Machine Language. To execute C++ code the IDE ‘builds’ the code, checking for errors, then pass it through the compiler to check standardisation and convert it to ones and zeros for the computer to act upon. It’s rather clever stuff, when you stop to think about it.

![](img/b81521b57a17d06e8550659ac0dc5b51_88_5.png)

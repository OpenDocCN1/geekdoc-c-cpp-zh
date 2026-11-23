
When you try to run your program on this file, you get the following result:

```
Enter a file name ("STOP" to stop): paper1.txt
[ correct output of reading paper1.txt omitted for brevity ]
Enter a file name ("STOP" to stop): paper2.txt
Author with no citations
Segmentation fault (core dumped)
```

The segmentation fault means that the program crashed. This time you decide to give the debugger a shot. The GNU Debugger (gdb) is widely available on Unix and Linux platforms. First, you must compile your program with debugging info (-g with g++). After that, you can launch the program under gdb. Here's an example session using the debugger to find the root cause of this problem. This example assumes your compiled executable is called buggyprogram. Text that you have to type is shown in bold.

```
> gdb buggyprogram
[ Start-up messages omitted for brevity ]
Reading symbols from /home/marc/c++/gdb/buggyprogram...done.
(gdb) run
Starting program: buggyprogram
Enter a file name ("STOP" to stop): paper1.txt
[ correct output of reading paper1.txt omitted for brevity ]
Enter a file name ("STOP" to stop): paper2.txt
Program received signal SIGSEGV, Segmentation fault.
0x06a8f7bd in std::basic_string<char, std::char_traits<char>, std::allocator<char> >::assign(std::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) () from /usr/lib/libstdc++.so.6
(gdb) bt
```

When the program crashes, the debugger breaks the execution, and allows you to poke around in the state of the program at that time. The bt command shows the current stack trace. Such a stack trace shows the last operation at the top, with frame number zero, #0:

```
(gdb) bt
#0  0x05a87bdc in std::basic_string<char, std::char_traits<char>, std::allocator<char> >::assign(std::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) () from /usr/lib/libstdc++.so.6
#1  0x06a8f7b5 in std::basic_string<char, std::char_traits<char>, std::allocator<char> >::assign(std::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) () from /usr/lib/libstdc++.so.6
#2  0x080492ba in ArticleCitations::ArticleCitations (this=0xbxfff2c4, src=...) at ArticleCitations.cpp:24
#3  0x080499ba in main (argc=1, argv=0xbxfff384) at ArticleCitationsTest.cpp:20
```

When you get a stack trace like this, you should try to find the first stack frame from the top that is in your own code. In this example, this is stack frame #2. From this frame you can see that there seems to be some sort of problem in the ArticleCitations copy constructor. This copy constructor is invoked because the main() function calls processCitations() and the argument is passed by value. Of course, in production code you should pass a const reference, but pass-by-value is used for this example of a buggy program. You can tell the debugger to switch to stack frame #2 with the up command, which requires an argument specifying how many frames to go up:

```
(gdb) up 2
#0 0x808492ba in ArticleCitations::ArticleCitations (this=0xbffff2c4, src=...) at
ArticleCitations.cpp:24
24 mCitations[i] = src.mCitations[i];
```

This output shows that the following line caused a problem:

```
mCitations[i] = src.mCitations[i];
```

Now, use the list command to show the code in the current stack frame around the offending line:

```
(gdb) list
19     mNumCitations = src.mNumCitations;
20     // Allocate an array of the correct size
21     mCitations = new string[mNumCitations];
22     // Copy each element of the array
23     for (size_t i = 0; i < mNumCitations; i++) {
24         mCitations[i] = src.mCitations[i];
25     }
26     }
27
28     ArticleCitations& ArticleCitations::operator=(const ArticleCitations& rhs)
```

In gdb, you can print values available in the current scope with the print command. In order to find the root cause of the problem, you can try printing some of the object member variables. The error happens inside the copy constructor, so checking the value of the src parameter is a good start:

```
(gdb) print src
$3 = (const ArticleCitations &) @0xbffff2b4: {mArticle = "Author with no citations",
mCitations = 0x80d4c00c, mNumCitations = 5}
```

Ah-ha! Here's the problem. This article isn't supposed to have any citations. Why is mNumCitations set to 5? Take another look at the code in readFile() for the case that there are no citations. In this case, it looks like it never initializes mNumCitations and mCitations! They are left with whatever junk is already in those memory locations. In this case, the previous ArticleCitations object had the value 5 in mNumCitations. The second ArticleCitations object must have been placed in the same location in memory and so received that same value. You need to initialize mCitations and mNumCitations, whether or not you actually find any citations in the file. Here is the fixed code:

```
void ArticleCitations::readFile(const string& fileName)
{
    // Code omitted for brevity
    mCitations = nullptr;
    mNumCitations = 0;
    if (count == 0) {
        // Allocate an array of strings to store the citations.
        mCitations = new string[count];
        mNumCitations = count;
        // Clear the previous eof.
        istr.clear();
// Seek back to the start of the citations.
istr.seekg(citationsStart);
// Read each citation and store it in the new array.
for (count = 0; count < mNumCitations; count++) {
string temp;
getline(istr, temp);
mCitations[count] = temp;
}
}
}
```

Code snippet from ArticleCitations\FinalVersion\ArticleCitations.cpp

As this example shows, memory errors don't always show up right away. It often takes a debugger and some persistence to figure them out.

> If you attempt to replicate this debugging session on a different platform, you may find that, due to the vagaries of memory errors, the program crashes in a different place than this example shows.

## Using the Code::Blocks Debugger

The previous section gives a demonstration of how you can use the popular gdb debugger on Linux. This is a command-line debugger. Code::Blocks on the other hand is a free open-source graphical IDE (Integrated Development Environment), which includes a debugger. Basically, Code::Blocks is a graphical user interface on top of the GCC compiler and the gdb debugger, and is available for several different platforms. This section demonstrates how you can use this graphical debugger to debug the same ArticleCitations example from the previous section.

This example assumes that Code::Blocks is installed properly on your system. Consult the Code::Blocks website for instructions. The first thing you have to do is start Code::Blocks and create a new project. Select Console Application as your new project type and click on the Go button. You will be asked if you want to use C or C++; choose C++ and continue. On the next page of the wizard you need to specify a name for the new project. Choose “ArticleCitations” and select the folder where you want Code::Blocks to save your new project. On the last page of the wizard you need to select your C++ compiler. Select GNU GCC Compiler and click the Finish button. Code::Blocks will now create your new project.

Once the project has been created, you will see a Management tree on the left. This tree contains your source code files. Initially it contains a file called main.cpp. Delete that file from the list. Then right-click the ArticleCitations project in the Management tree and choose Add Files. Add ArticleCitations.cpp and ArticleCitations.h from the DebuggerDebugging folder in the downloadable code archive, and add ArticleCitationsTest.cpp. Figure 27-1 shows how the Management tree should look after this step.

![](img/54b594caaf7430c479dc1b5dd490a4e6_994_0.png)

FIGURE 27-1

Now you can compile the project by choosing Build from the Build menu. If everything was set up correctly, the compilation should succeed without errors.

To test the application you first need to copy paper1.txt and paper2.txt to the ArticleCitations project folder. The two text files should be in the same folder as the ArticleCitations.cbp Code::Blocks project file. To start debugging the program, click on Debug and then Start. First, type paper1.txt and press enter. The paper1 citations will be shown. Next, type paper2.txt and press enter. The application crashes and Code::Blocks will automatically break into the debugger. To find out where the crash happened, go to Debug menu, click on Debugging Windows and then on Call Stack. This will show you the call stack at the time of the crash. This call stack might look like Figure 27-2.

![](img/54b594caaf7430c479dc1b5dd490a4e6_995_0.png)

If you run this on a different platform, your call stack might look different due to the vagaries of memory errors.

The first frame that is in your code is frame #1, the ArticleCitations copy constructor. When you double-click that frame, Code::Blocks will jump to it, and will mark the current source code line with a little arrow on the left in Figure 27-3.

![](img/54b594caaf7430c479dc1b5dd490a4e6_995_1.png)

From this, you notice that the following assignment is causing the problem:

```
mCitations[i] = src.mCitations[i];
```

At the bottom of the Code::Blocks window there should be a Debugger tab that looks like Figure 27-4.

![](img/54b594caaf7430c479dc1b5dd490a4e6_995_2.png)

In this Debugger tab you can type gdb commands like in the previous section. To debug the crash in the copy constructor, you can inspect the src parameter by typing the following in the Debugger tab:

```
print src
```

From the output you will see that mNumCitations is five. However, paper2 doesn't have any citations so mNumCitations should be zero. The reason and the fix is exactly the same as in the previous section.

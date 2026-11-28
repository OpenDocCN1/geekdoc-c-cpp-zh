
## Compile and Execute

You've created your first C++ program and you now understand the basics behind the structure of one. Let's actually get things moving and compile and execute, or run if you prefer, the program and see how it looks.

### GREETINGS FROM C++

Compiling and executing C++ code from Code::Blocks is extraordinarily easy; just a matter of clicking an icon and seeing the result. Here's how it's done.

### STEP 1

Open Code::Blocks. If you haven't already, and created. Ensure that there are no visible errors, such as missing semicolons at the end of the std::cout line.

![](img/140ffc487d82ceeb0aea36a604da7885_101_0.png)

### STEP 2

If your code is looking similar to the one in our screenshot, then look to the menu bar along the top of the screen. Under the Fortran entry in the topmost menu you can see a group of icons: a yellow cog, green play button and a cog/play button together. These are Build, Run, Build and Run functions.

![](img/140ffc487d82ceeb0aea36a604da7885_101_2.png)

### STEP 3

Start by clicking on the Build icon, the yellow cog. At this point, your code has now been run through the Code::Blocks compiler and checked for any errors. You can see the results of the Build by looking to the bottom window pane. Any messages regarding the quality of the code are displayed here.

![](img/140ffc487d82ceeb0aea36a604da7885_101_1.png)

### STEP 4

Now click on the Run icon, the green play button. A command line box appears on your screen displaying the words: Hello world!, followed by the time it's taken to execute the code, and asking you press a key to continue. Well done, you just compiled and executed your first C++ program.

![](img/140ffc487d82ceeb0aea36a604da7885_101_3.png)

### STEP 5

Pressing any key in the command line box closes it, returning you to Code::Blocks. Let's alter the code using namespace std;

Then, delete the std. part of the cout line; like so:

```
cout << "Hello, world\n";
```

![](img/140ffc487d82ceeb0aea36a604da7885_102_0.png)

### STEP 6

In order to apply the new changes to the code, however, you need to re-compile, build, and run it again. This time, however, you can simply click the Build/Run Icon, the combined yellow cog and green play button.

![](img/140ffc487d82ceeb0aea36a604da7885_102_2.png)

### STEP 7

Just as we mentioned in the previous pages, using namespace std; doesn't need to have std::cout if you already declare using namespace std; at the beginning of the code. We could have easily clicked the Build/Run Icon to begin with but it's worth going through the available options. You can also see that by building and running, the file has been saved.

![](img/140ffc487d82ceeb0aea36a604da7885_102_4.png)

### STEP 8

Create a deliberate error in the code. Remove the semicolon from the cout line, so it reads:

```
cout << "Hello, world\n";
```

![](img/140ffc487d82ceeb0aea36a604da7885_102_1.png)

### STEP 9

Now click the Build and Run icon again to apply the changes to the code. This time Code::Blocks refuses to execute the code, due to the error you put in. In the Log pane at the bottom of the screen you are informed of the error. In this case: Expected ';' before } token, indicating the missing semicolon.

![](img/140ffc487d82ceeb0aea36a604da7885_102_3.png)

### STEP 10

Replace the semicolon and under the cout line, enter a new line to your code:

```
cout << "And greetings from C++\n";
```

The \n simply adds a new line under the last line of outputted text. Build and Run the code, to display your handiwork.

![](img/140ffc487d82ceeb0aea36a604da7885_102_5.png)

## Using Comments

While comments may seem like a minor element to the many lines of code that combine to make a game, application or even an entire operating system, in actual fact they're probably one of the most important factors.

### THE IMPORTANCE OF COMMENTING

Comments inside code are basically human readable descriptions that detail what the code is doing at that particular point. They don't sound especially important but code without comments is one of the many frustrating areas of programming, regardless of whether you're a professional or just starting out.

In short, all code should be commented in such a manner as to effectively describe the purpose of a line, section, or individual elements. You should get into the habit of commenting as much as possible, by imagining that someone who doesn't know anything about programming can pick up your code and understand what it's going to do simply by reading your comments.

In a professional environment, comments are vital to the success of the code and ultimately, the comment. In an organisation, many programmers work in teams alongside engineers, other developers, hardware analysts and so on. If you're a part of the team that's writing a bespoke piece of software for the company, then your comments help save a lot of time should something go wrong, and another team member has to pick up and follow the trail to pinpoint the issue.

Place yourself in the shoes of someone whose job it is to find out what's wrong with a program. The program has in excess of 800,000 lines of code, spread across several different modules. You can soon appreciate the need for a little help from the original programmers in the form of a good comment.

The best comments are always concise and link the code logically, detailing what happens when the program hits this line or section. You don't need to comment on every line. Something along the lines of: if x == 0 doesn't require you to comment that if x equals zero then do something, that's going to be obvious to the reader. However, if x equalling zero is something that drastically changes the program for the user, such as, they've run out of lives, then it certainly needs to be commented on.

Even if the code is your own, you should write comments as if you were going to publicly share it with others. This way you can return to that code and always understand what it was you did or where it was you went wrong or what worked brilliantly.

Comments are good practice and once you understand how to add a comment where needed, you soon do it as if it's second nature.

![](img/140ffc487d82ceeb0aea36a604da7885_103_0.png)

```
DEBUG 24h, 70h, 23h, 24h, 19h, 0Ah, 0, 1, 12h, 73h, 71h, 72h, 72h, 75h, 52h
DEFB 60h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 19h, 22h, 42h, 42h, 32h, 42h, 42h
DEFB 42h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 32h, 32h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h
TITLE DEFB 19h, 0h, 1h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h
DEFB 50h, 72h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h
DEFB 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
' Game entry point
;START:
LD A,(RESET).A
LD HL,(STACK).A
LD (SP),A
LD (8000h),A
LD (8041h),A
LD (8040h),A
LD (8042h),A
LD (8043h),A
LD (8044h),A
LD (8045h),A
LD (8046h),A
LD (8047h),A
LD (8048h),A
LD (8049h),A
LD (804Ah),A
LD (804Bh),A
LD (804Ch),A
LD (804Dh),A
LD (804Eh),A
LD (804Fh),A
LD (8050h),A
LD (8051h),A
LD (8052h),A
LD (8053h),A
LD (8054h),A
LD (8055h),A
LD (8056h),A
LD (8057h),A
LD (8058h),A
LD (8059h),A
LD (805Ah),A
LD (805Bh),A
LD (805Ch),A
LD (805Dh),A
LD (805Eh),A
LD (805Fh),A
LD (8060h),A
LD (8061h),A
LD (8062h),A
LD (8063h),A
LD (8064h),A
LD (8065h),A
LD (8066h),A
LD (8067h),A
LD (8068h),A
LD (8069h),A
LD (806Ah),A
LD (806Bh),A
LD (806Ch),A
LD (806Dh),A
LD (806Eh),A
LD (806Fh),A
LD (8070h),A
LD (8071h),A
LD (8072h),A
LD (8073h),A
LD (8074h),A
LD (8075h),A
LD (8076h),A
LD (8077h),A
LD (8078h),A
LD (8079h),A
LD (807Ah),A
LD (807Bh),A
LD (807Ch),A
LD (807Dh),A
LD (807Eh),A
LD (807Fh),A
;Initial lives count
;clear screen image
;fill screen bitmap
; 100h = 500h * 7 + 29
;subroutines for the last room
;(title screen)
;attributes for title screen
;(bottom two-thirds)
BC, 11
BC, 11
84641h
A
E, (C)
;E=0
;E=1
```

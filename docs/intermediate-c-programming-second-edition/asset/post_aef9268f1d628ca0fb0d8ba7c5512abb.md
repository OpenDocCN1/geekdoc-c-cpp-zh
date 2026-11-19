
## Emphasis on Preventing Mistakes (“Bugs”) and Debugging

Most programming books talk about how to create correct programs. However, few books talk about common mistakes and why they are wrong. It is helpful to learn what is correct and also what is wrong. It is important to compare correct programs with incorrect programs. A careless mistake can make a program behave unexpectedly. Worse, the program may be correct in some scenarios and wrong in others. Such bugs (mistakes in computer programs are often called “bugs”) are difficult to find. This book explains some common mistakes so that readers understand how to prevent these mistakes. Debugging is ignored in most books. Few books mention the word “debugger” and readers simply do not know the existence of such tools. Learning how to use a debugger can save precious time.

## Integration of Programming and Discrete Mathematics

Programming and discrete mathematics are two important subjects in computing. However, most books treat these two topics independently. It is rare to see mathematical equations in programming books. It is rare to see code in books for discrete mathematics. We believe that readers can learn better if they see a closer connection between these two subjects.

## Why Does This Book Use C?

IEEE (Institute of Electrical and Electronics Engineers) is a professional society. IEEE reports the most popular programming languages every year. In the 2022 report, the top five programming languages are (1) Python, (2) C, (3) C++, (4) C#, and (5) Java. Among these languages, C++ and C# are directly inspired by C. Java is inspired by C++. Thus, four of the top five programming languages are directly related to C.

## Who Should Read this book?

If you are a student in computer science, computer engineering, or electrical engineering, you should read this book. This book covers many concepts essential for understanding how programs work inside computers. If your major is engineering, science, mathematics, or technology, you will very likely need to work with computers and this book will be helpful.

## Improvements in the Second Edition

The first edition was published in 2015. We received many suggestions to improve the book. Here is a summary of the changes in the second edition:

- Many chapters have practice questions. If this book is used as a textbook, the questions may be used for homework assignments. Answers are available to the instructors.
- A chapter about computer security is added to Part I. The chapter provides an example of how to modify a program’s behavior by using an invalid index of an array.
- A chapter about Unit Test is added to Part III.
- A chapter about solving Sudoku is added to Part IV. This chapter also explains how to transfer data over the Internet.
- The chapter on Huffman compression is revised for better clarity. The reference code is better organized to show how to test the program.
- Appendix A Linux is removed because many websites provide similar information.
- Appendix B Version Control is updated by using github and moved to a chapter in Part I.
- Appendix C Integrated Development Environment (IDE) is removed because many websites offer similar information.
- Some materials in the first edition were similar and appeared repetitive. The overlaps have been removed.
- In terms of representation, the source code and the Linux commands have light gray background for easier reading.
- Slides are available online.

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Acknowledgments

The authors want to thank James Davis, Usman Chaudhary, and Dev Thakkar for their valuable suggestions.

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Source Code

The book's source code is available at

https://github.com/icptwo

(icptwo means Intermediate C Programming, 2nd Edition.)

![](img/53ef1200f60fbd6d474acc5e9724d107_30_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Author and Artist

### Author

Yung-Hsiang Lu is a professor at the School of Electrical and Computer Engineering at Purdue University, West Lafayette, Indiana, USA. His research areas include computer vision and embedded systems. He is the inaugural director of Purdue John Martinson Engineering Entrepreneurial Center (2020–2022). In 2021, he was selected as a University Faculty Scholar of Purdue University. Dr. Lu is a Fellow of the IEEE (Institute of Electrical and Electronics Engineers), a Distinguished Visitor of the IEEE Computer Society, Distinguished Scientist and Distinguished Speaker of the ACM (Association for Computing Machinery). Dr. Lu received the Ph.D. degree from the Department of Electrical Engineering in Stanford University, California, USA and the B.S. degree from the Department of Electrical Engineering at National Taiwan University, Taipei, Taiwan. He is one of the editors of the book “Low-Power Computer Vision: Improve the Efficiency of Artificial Intelligence” (ISBN 9780367744700, published by Chapman & Hall in 2022).

George K. Thiruvathukal is a professor and chairperson at the Department of Computer Science at Loyola University Chicago. He is also a visiting computer scientist at the Argonne National Laboratory in the Leadership Computing Facility. His primary research areas include high-performance computing, distributed systems, software engineering and energy-efficient computer vision. His interdisciplinary interests include computational science, data science, neuroscience, and digital humanities. He has co-authored multiple books: Software Engineering for Science (CRC Press), Codename Revolution: The Nintendo Wii Platform (MIT Press), Web Programming: Techniques for Integrating Python, Linux, Apache, and MySQL (Prentice Hall PTR), and High Performance Java Computing: Multi-Threaded and Networked Programming (Prentice Hall PTR and Sun Microsystems Press Java Series). Dr. Thiruvathukal received the Ph.D. degree from the Department of Computer Science at Illinois Institute of Technology, Illinois, USA. He is one of the editors of the book “Low-Power Computer Vision: Improve the Efficiency of Artificial Intelligence” (ISBN 9780367744700, published by Chapman & Hall in 2022).

### Artist

The book’s cover is painted by Kyong Jo Yoon. Yoon is a Korean artist and he often places heroic figures in natural settings. He is an adviser of the Korean SongPa Arts Association.

![](img/53ef1200f60fbd6d474acc5e9724d107_32_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Part I

### Storage: Memory and File

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Chapter 1

### Program Execution

### 1.1 Compile

This chapter explains how to write, compile, and execute programs in Linux. We use a Linux terminal and explain the commands. The terminal is a flexible and convenient interface for working with a computer. Many cloud computing or web services offer terminal access. This is a natural method of providing computing resources, especially when working with many computers (like in a data center). A graphical user interface (GUI) is nice when working with one computer. However, when dealing with many computers, GUI can become a distraction. Start a terminal in Linux and type

```
$ cd
$ pwd
$ mkdir cprogram
$ cd cprogram
```

In this book, $ is used as the terminal prompt. The first command cd means “change directory.” If no argument is added after cd, as in the first command, then it will return to the home directory (also called “folder”). The second command pwd means “print the current working directory”. It will be something like /home/yourname/. The third command mkdir means “make a directory”. The command mkdir cprogram means “make a directory whose name is cprogram”. Do not create a directory or a file whose name includes spaces. The international standard for directory names and file names (called International Standard Organization or ISO 9660) disallows spaces. If a name has spaces, then some programs may not work. The last command cd cprogram means “change directory to (i.e., enter) cprogram”. This is the directory that was just created. In the terminal, use your favorite text editor (such as vi, vim, gedit, or emacs). Type the following code:

```
1 // CH01:prog1.c
2 #include <stdio.h> // needed for printf
3 #include <stdlib.h> // needed for EXIT_SUCCESS
4
5 int main(int argc, char **argv)
6 {
7 int a = 5;
8 int b = 17;
9 printf("main: a = %d, b = %d, argc = %d\n", a, b, argc);
10 return EXIT_SUCCESS;
11 }
```

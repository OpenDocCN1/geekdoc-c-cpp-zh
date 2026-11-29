
ls | wc. Direct the output stream of one process to feed the input of another process. So for IPC, we need to create a pipe and identify the direction of feeding the pipe. Shared memory is used to read/write to shared region.

Another way of communication would be to use memory locations. We can have one process write into a memory location and expect the other process to read from it. In this case the memory location is a shared memory location.

- Pipes are a way to allow processes to communicate with each other.
- Pipes implement one form of IPC (Interprocess Communication).
- This allows synchronization of process execution.
- Pipe enables one process to send its standard output to another's standard input.
- It is a half-duplex communication channel, which means that data flows in only one direction.
- It is a type of file which can be used with read and write, but is created with the pipe system call.

## Inter-process Communication Mechanism

- 1. Software interrupts - process notified asynchronously signal()
- 2. Message passing - processes send and receive messages across address spaces
- 3. Remote procedure call – processes call functions in other address spaces Same or different machines

## Pipes as a Mechanism for Inter-process Communication

Pipe takes an array of two integers.

int pipe(int fildes[2]): creates a pipe and returns two file descriptors, fildes[0] and fildes[1] for reading and writing.

Let us now examine what is involved in using pipes for establishing a communication between two processes. As a first step we need to identify two executables that need to communicate.

As an example, consider a case where one process gets a character string input and communicates it to the other process which reverses strings. Then we have two processes which need to communicate.

Next we define a pipe and connect it between the processes to facilitate communication. One process gets input strings and writes into the pipe. The other process, which reverses strings, gets its input (i.e. reads) from the pipe.

![](img/d42fbffd42ac2275b084d10611d05351_134_0.png)

Figure explains how the pipes are used. As shown in the upper part of the figure, a pipe has an input end and an output end.

One can write into a pipe from the input end and read from the output end.

A pipe descriptor, therefore, has an array that stores two pointers. One pointer is for its input end and the other is for its output end. When a process defines a pipe it gets both the addresses, as shown in the middle part of above figure.

Let us suppose array pp is used to store the descriptors. pp[0] stores the write end address and pp[1] stores the read end address. Suppose two processes, Process A and Process B, need to communicate then the following should happen.

Process A should keep its write end open and close read end of the pipe. i.e. The process which writes closes its read end of the pipe. Similarly, Process B should keep its read end open and close its write end. i.e. The process which reads closes its write end of the pipe. This is what is shown in the lower part of Figure.

## Let us now describe how we may accomplish this

First we have a parent process which declares a pipe in it. Next we spawn two child processes. Both of these would get the pipe definition which we have defined in the parent. The child processes, as well as the parent, have both the write and read ends of the pipe open at this time.

Next, one child process, say Process A, closes its read end and the other child process, Process B, closes its write end. The parent process closes both write and read ends.

Next, Process A is populated with code to get a string and Process B is populated to reverse a string. With the above arrangement the output from Process A is piped as input to Process B.

```
int pipefd[2]; /* file descriptors for pipe ends */
/* NO ERROR CHECKING, ILLUSTRATION ONLY!!!!! */
main() {
char sbBuf[BUFFSIZE];
pipe(pipefd);
if (fork() > 0) { /* parent, read from pipe */
    close(pipefd[1]); /* close write end */
    read(pipefd[0], sbBuf, BUFFSIZE);
    /* do something with the data */
}
else { close(pipefd[0]); /* close read end */
    /* child, write data to pipe */
    write(pipefd[1], data, sizeof(DATA));
    close(pipefd[1]);
    exit(0);
}
}
```

## REVIEW QUESTIONS

### Conceptual Type

- 1. What is secondary storage Management?
- 2. What is disk space?
- 3. What is file system?
- 4. What is formatting?
- 5. Write the command used to check the amount of disk free in unix.
- 6. What is disk partitioning?
- 7. What is file compression?
- 8. Name any commands for compressing and decompressing files in Unix.
- 9. What is filter?
- 10. What is stream editor SED?
- 11. Mention the purpose of any two SED commands.
- 12. What is AWK?
- 13. What is Unix system call?
- 14. What is interrupt?
- 15. State library functions.
- 16. What are filters in UNIX? Explain.
- 17. What is signals?
- 18. Write the difference between who and finger commands.
- 19. Write the usage of scale function in bc command.
- 20. What is the function of boot block?

### Analytical Type

- 1. Explain formatting of secondary storage disk.
- 2. Explain making a File System.(mkfs)
- 3. Explain mountable file system.
- 4. Explain mounting and unmounting of file systems in unix.
- 5. Discuss checking disk space.
- 6. Explain the command used to check for disk space in Unix.
- 7. Explain the commands used for Secondary Storage Management.
- 8. Discuss Disk partitioning.
- 9. Write a note on Compression.
- 10. Explain the finger command.
- 11. Explain advanced filter commands with syntax.
- 12. Explain stream editor SED and AWK.
- 13. Built the variables and AWK string function.
- 14. Explain UNIX system calls.
- 15. Explain the steps involved in OPEN system call.
- 16. Explain any three File display commands.
- 17. Explain the usage of following commands with an example. a) Cat b) Sort.
- 18. Explain various library functions.
- 19. What is a signal? What are its types?
- 20. Explain file permissions.
- 21. Explain the purpose of the following commands with an example.
- 22. Explain the use of following commands with example. a) grep b) tail.
- 23. Explain the use of tr and sort command with example.
- 24. Explain the command to change file permission.
- 25. What is storage and compression facilities.

## UNIT-3

## SHELL PROGRAMMING

## SYLLABUS

Shell Programming: Vi editor, shell types, shell command line processing, shell script features, executing a shell script, system and user-defined variables, expr command, shell screen interface, read and echo statement, command substitution, escape sequence characters, shell script arguments, positional parameters, test command, file test, string test, numeric test.

## VI EDITOR

The vi editor (visual editor) is a screen editor which is available on almost all UNIX systems. vi has no menus but instead uses combinations of keystrokes in order to accomplish commands. Alternate editors for UNIX environments include pico and emacs, a product of GNU.

Nowadays you would find an improved version of vi editor which is called VIM. Here VIM stands for Vi IMproved.

There are three editors available in Unix: ed, ex and vi.

The ed program is the original editor that has been a part of unix since the very beginning. The ed program is basically a line editor, which means that ed assigns line numbers to the lines in the file.

An improved version of ed, called ex, understands all the commands of ed. Compared to ed it is better in user-friendliness with more informative error messages.

Compared to ed or ex the vi text editor is an improved version in almost every way. It is a screen editor rather than a line editor. Since it was the first full screen editor, it allowed the user to view and edit the entire document at the same time and that's the reason it became an instant hit with the programmers.

## MODES OF OPERATION

The vi program has three modes of operation as shown in fig:

- 1. **Command Mode:** This mode enables you to perform administrative tasks such as saving files, executing commands, moving the cursor, cutting (yanking) and pasting lines or words, and finding and replacing. In this mode, whatever you type is interpreted as a command.

- 2. **Insert Mode:** This mode enables you to insert text into the file. Everything that's typed in this mode is interpreted as input and finally it is put in the file.

The vi always starts in command mode. To enter text, you must be in insert mode. To come in insert mode you simply type i. To get out of insert mode, press the Esc key, which will put you back into command mode.

- 3. **The ex Command Mode:** This mode permits us to give commands at bottom (last) line of the vi screen is called the command line. The user can enter the ex mode from command mode by typing the colon (:) character. Anything typed in front of colon (:) is taken to be an ex command. The user can return to command mode by pressing the enter key.

Hint: If you are not sure which mode you are in, press the Esc key twice, and then you'll be in command mode.

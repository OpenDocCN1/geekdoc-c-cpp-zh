huge file and storing the sorted output in a file in the background. This way he would not be required to wait till the sorting is over. He can immediately concentrate on another task the moment sorting process is submitted to run in the background.

While executing the background command use ampersand (&) symbol at the end of the command then executes this command in the background. When you run a process in the background a number is displayed on the screen. This number is nothing but the PID of the process that you have just executed in the background.

```
Example 1: $sort stuname.dat > student. out&
13456
$
```

Background process comes with few limitations, they are:

+   1. On termination of a background process no success or failure is reported on the screen. To verify of the process state we can use PID of a process.

+   2. The output of a background process should always be redirected to a file. Otherwise you would get garbled screen showing the output of the background process along with whatever you are doing in the foreground.

+   3. With too many processes running in the background the overall system performance is likely to degrade.

+   4. All your processes are children/grandchildren/great grandchildren of your sh (shell) process. And when we log out the sh process dies along with all its children.

The advantage of running a process in the background is that you can run other commands; you do not have to wait until it completes to start another!

The simplest way to start a background process is to add an ampersand ( & ) at the end of the command.

```
[amrood]$ls ch*.doc &
```

This would also display all the files whose name start with ch and ends with .doc:

```
ch01-1.doc ch010.doc ch02.doc ch03-2.doc
ch04-1.doc ch040.doc ch05.doc ch06-2.doc
ch01-2.doc ch02-1.doc
```

Here if the ls command wants any input (which it does not), it goes into a stop state until I move it into the foreground and give it the data from the keyboard.

That first line contains information about the background process - the job number and process ID. You need to know the job number to manipulate it between background and foreground.
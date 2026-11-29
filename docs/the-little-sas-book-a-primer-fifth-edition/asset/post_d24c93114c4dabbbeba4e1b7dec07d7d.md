
## 1.7 Submitting a Program in the SAS Windowing Environment

Naturally after going to the trouble of writing SAS programs, you want to see some results. As we have already discussed, there are several ways of submitting SAS programs. If you use the SAS windowing environment, then you can edit and submit programs, and see results all within the windowing environment.

### Getting your program into the editor

The first thing you need to do is get your program into the Editor window. You can either type your program into the editor, or you can bring the program into the Editor window from a file. The commands for editing in the editor and for opening files should be familiar. SAS tries to follow conventions that are common for your operating environment. For example, to open a file in the editor, you can select File ► Open from the menu bar. For some operating environments you may have an Open icon on the toolbar, and you may also have the option of pasting your file into the editor from the clipboard.

### Submitting your program

Once your program appears in the editor, you execute it (either the whole program or a part you have highlighted) using the SUBMIT command. Depending on your operating environment, you have a few choices on how to execute the SUBMIT command. First click the Editor window to make it active. Then do one of the following:

- Click the Submit button on the toolbar.
- Enter SUBMIT in the command line area of your SAS session.
- Select Run ► Submit from the menu bar.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_30_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_30_1.png)

### Viewing the SAS Log and Results

In the Windows operating environment, after you submit your program, the program remains in the Enhanced Editor window and the results of your program go into the Log and Results Viewer windows. In the UNIX environment, your results go into the Log window and a separate web browser window, while in z/OS your results go into the Log and Output windows. For both UNIX and z/OS, after submitting your program it disappears from the Program Editor window. At first it may be a shock for you to see your program disappear in front of your eyes, but don’t worry; the program you spent so long writing is not gone forever. If your program produced any output, then you will also get new entries in the Results window. The Results window is like a table of contents for your SAS output and is discussed in more detail in section 1.9. The following figure is an example of what your screen might look like after you submit a program from the Enhanced Editor in the Windows environment.

You may not see all of the windows at the same time. In some operating environments, the windows are placed one on top of the other. In this figure the Explorer window is under the Results window and the Output and Log windows are beneath the Enhanced Editor and Results Viewer windows. You can bring a window to the top by clicking it or its tab, typing its name in the command line area, or selecting it from the Window menu.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_31_0.png)

### Getting your program back

Unfortunately for most of us, our programs do not run perfectly every time. If you have an error in your program, you will most likely want to edit the program and run it again. If you are using the Enhanced Editor, then your program will remain in the window after you submit it. However, if you are using the Program Editor window, you will need to get your program back in the Program Editor window using the RECALL command. You have two choices for executing the RECALL command.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_31_1.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_31_2.png)

- Make the Program Editor the active window, then enter **RECALL** in the command line area of your SAS session.
- Make the Program Editor the active window, then select **Run ▶ Recall Last Submit** from the menu bar.

The RECALL command will bring back the last block of statements you submitted. If you use the RECALL command again, it will insert the block of statements submitted before the last one, and so on and so on, until it retrieves all the statements you submitted.

## 1.8 Reading the SAS Log

Every time you submit a SAS program, SAS writes messages in your log. Many SAS programmers ignore the SAS log and go straight to the output. That’s understandable, but dangerous. It is possible—and sooner or later it happens to all of us—to get bogus results that look fine in the output. The only way to know they are bad is to check the SAS log. Just because it runs doesn’t mean it’s right.

### Where to find the SAS log

The location of the SAS log varies depending on the operating environment you use, the mode you use (SAS windowing environment or batch), and local settings. If you submit a program in the windowing environment, you will, by default, see the SAS log in your Log window as in the following figure.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_32_0.png)

If you submit your program in batch mode, the log will be written to a file that you can view or print using your operating environment’s commands for viewing and printing. The name given to the log file is generally some permutation of the name you gave the original program. For example, if you named your SAS program

Marathon.sas, then it is a good bet that your log file will be Marathon.log.

### What the log contains

People tend to think of the SAS log as either a rehash of their program or as just a lot of gibberish. OK, we admit, there is some technical trivia in the SAS log, but there is also plenty of important information. Here is a simple program that converts miles to kilometers and prints the result:

```sas
* Create a SAS data set named distance;
* Convert miles to kilometers;
DATA distance;
   Miles = 26.22;
   Kilometers = 1.61 * Miles;
RUN;
* Print the results;
PROC PRINT DATA = distance;
RUN;
```

If you run this program, SAS will produce a log similar to this:

```
NOTE: Copyright (c) 2002-2010 by SAS Institute Inc., Cary, NC, USA.
NOTE: SAS (r) Proprietary Software Version 9.3 (TS1M0)
      Licensed to XYZ Inc., Site 0099999001.
NOTE: This session is executing on the W32_VSPRO platform.

NOTE: SAS initialization used:
      real time           1.40 seconds
      cpu time            0.96 seconds

1    * Create a SAS data set named distance;
2    * Convert miles to kilometers;
3    DATA distance;
4       Miles = 26.22;
5       Kilometers = 1.61 * Miles;
6    RUN;

NOTE: The data set WORK.DISTANCE has 1 observations and 2 variables.
NOTE: DATA statement used (Total process time):
      real time           0.03 seconds
      cpu time            0.03 seconds

7    * Print the results;
8    PROC PRINT DATA = distance;
9    RUN;
NOTE: There were 1 observations read from the data set WORK.DISTANCE.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.01 seconds
      cpu time            0.00 seconds
```

The SAS log above is a blow-by-blow account of how SAS executes the program.

- 1. It starts with notes about the version of SAS and your SAS site number.
- 2. It contains the original program statements with line numbers added on the left.
- 3. The DATA step is followed by a note containing the name of the SAS data set created (WORK.DISTANCE), and the number of observations (1) and variables (2). A quick glance is enough to assure you that you did not lose any observations or accidentally create a lot of unwanted variables.
- 4. Both DATA and PROC steps produce a note about the computer resources used. At first you probably won't care in the least. But if you run on a multi-user system or have long jobs with large data sets, these statistics may start to pique your interest. If you ever find yourself wondering why your job takes so long to run, a glance at the SAS log will tell you which steps are the culprits.

If there were error messages, they would appear in the log, indicating where SAS got confused and what action it took. You may also find warnings and other types of notes which sometimes indicate errors and other times just provide useful information. Chapter 11 discusses several of the more common errors SAS users encounter.

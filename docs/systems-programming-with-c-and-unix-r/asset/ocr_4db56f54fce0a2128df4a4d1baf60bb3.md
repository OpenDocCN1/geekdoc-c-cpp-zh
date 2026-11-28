![](bbox=[0.255, 0.1, 0.88, 0.44])

Figure 9.1 Standard MATLAB interface.

format compact suppresses the display of empty lines, allowing more text to be seen without scrolling. The display of output can be suppressed entirely by including a semicolon (;) at the end of a line. For example:

```
>> x=7;
>> y=-3;
>> z=2*x*y
z =
-21
>>
```

After the last line, the result is displayed because the command did not end in a semicolon.

A MATLAB script is a list of MATLAB commands that is intended to be executed like a program. It can be written using any text editor. The MATLAB interface provides its own text editor that can be accessed from the main menu as File->New->M-File. By convention, MATLAB scripts are stored using a .m filename extension and are sometimes called M-files. The following code will be used to demonstrate the execution of a MATLAB script:
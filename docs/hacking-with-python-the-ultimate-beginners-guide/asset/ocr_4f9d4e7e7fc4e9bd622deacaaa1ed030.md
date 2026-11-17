This code is in C language, which means that you will need to add some lines. To do that, enter this command string in the Kali Linux terminal:

```
nano shell.py
```

You will get a text editor with this code:

![](bbox=[0.031, 0.155, 0.73, 0.465])

Import the system's library code that will enable you to run C programs from Python. To do that, add the following line at the beginning of the code:

```
from ctypes import *
```

Add the following to the beginning of the initial hexadecimal code line:

```
shellcode = (
```

After that, remove the following line:

```
Unsigned char buf[]
```

Your code in the nano text editor should appear like this:
# The commands for compiling and running the Hello Worlds application

![](bbox=[0.15, 0.11, 0.85, 0.36])

# The basic syntax for compiling and linking managed code

```
CL source-file-name.cpp /CLR
```

# The basic syntax for compiling and linking unmanaged code

```
CL source-file-name.c /EHsc
or
CL source-file-name.cpp /EHsC
```

# The syntax for running an application

```
source-file-name.exe
or
source-file-name
```

# Description

+   - To compile an application, you use the C++ 2008 compile and link (CL) command. On this command, you specify the name of the source file to be compiled and a switch that indicates if you want to generate managed or unmanaged code.
+   - If the code in the source file compiles and links successfully, an executable file with the same name as the source file and with the extension exe is generated. Then, you can run the application by entering the name of the executable file with or without the extension.
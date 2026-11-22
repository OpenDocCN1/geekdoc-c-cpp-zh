```
fout << "========================================\n";
fout << "Empno Name Salary\n";
fout << "----------------------------------------\n";
fin.read((char*)&e, sizeof(e));
while (!fin.eof())
{
    fout << setw(10) << setiosflags (ios:left) << e.empno
    << setw(10) << setiosflags (ios:left) << e.name
    << setw(10) << setiosflags (ios:right) << e.salary << "\n";
    fin.read((char*)&e, sizeof(e));
}
return 0;
}
```

On the execution of Program 18.13, the contents of the file emp.dat are sent to the printer.

Note: The header file emp.h is assumed to contain the emp class definition and the member data are assumed to be public.

# 18.9 Error Handling During File I/O Operations

The file I/O operations can not always be expected to be smooth sailing. During the course of I/O operations, some errors may be encountered. As a consequence of the error conditions, the underlying program may prematurely terminate or it may produce erroneous results. Let us now try to enumerate the situations which lead to the error conditions and then understand how they can be countered. Following are the circumstances under which the file I/O operations fail:

+   1. Trying to open a file, which does not exist, for reading purpose.
+   2. Trying to open a file for writing purpose when there is no disk space.
+   3. Trying to write to a read-only file.
+   4. Trying to perform an operation over a file when the file has been opened for some other purpose.
+   5. Trying to read a file beyond its end-of-file-mark.

Even the error-capturing feature is incorporated into the built-in classes. Associated with each file stream is a member data by name stream-state inherited from the class ios. The member stream-state is an integer member and its low order four bits store the status values of the file.

The names of the status bits and the circumstances when they are set to 1 are given in Table 18.4.

![](bbox=[0.2, 0.76, 0.75, 0.88])
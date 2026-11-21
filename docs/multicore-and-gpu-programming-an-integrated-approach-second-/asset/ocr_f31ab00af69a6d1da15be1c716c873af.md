```
if (buffers[i] == 0)     // if file existed
    {
    f[i].waitForFinished (); // wait for the calculation to �
    complete
    cout << argv[i + 1] << ": " << f[i].result () << endl;
    delete[]buffers[i];      // cleanup the buffer
    return 0;
    }
```

The key points of the above program are:

+   - The md5 function used at line 30 is supplied by a publicly available MD5 source code library based on the reference C implementation. The full code is provided in the book's supplementary material.
+   - The number of file names supplied at the command-line N is retrieved at line 9. This is subsequently used to allocate an array of QFuture<QString> objects (line 10) for accessing the results of each individual thread run.
+   - Each file is loaded into memory before being processed. The buffer array of pointers (declared at line 11) reference the individual blocks used.
+   - The size of each file (determined on lines 21-23) is used to allocate space for its contents (line 25) and read it in one go (line 26). Each block is zero-terminated (line 27). It should be noted that the program does not produce correct output for binary files because the md5 function is coded to work on data of type string.
+   - Line 30 serves to request the execution of the md5 function by a separate thread. The exact time that this will happen is unknown, depending on the availability of free threads.
+   - The main thread uses the loop of lines 34-40 to wait for each run to complete (line 37), print out the 16-character-long string retrieved from the QFuture object (line 38), and release the memory held by the file contents.

Depending on the version of Qt used, lines similar to the following may need to be added to the .pro file, for a program using QtConcurrent facilities to compile successfully:

```
INCLUDEPATH += /usr/include/x86_64-linux-gnu/qt5/QtConcurrent
LIBS += -lQt5Concurrent
```

It all depends on the directory structure employed by the operating system, and this can change from one release to the next. Using a Qt-aware IDE such as QtCreator can alleviate the hassle associated with properly setting up the project file.

# ## 9.3 Qt's pool of threads

As mentioned in the previous section, Qt maintains a pool of threads that are ready to go, without the need for the OS to allocate and initialize a new thread entity. While
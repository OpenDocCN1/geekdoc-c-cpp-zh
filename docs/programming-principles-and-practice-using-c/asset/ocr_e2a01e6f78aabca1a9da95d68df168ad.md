+   10.1 Input and output
+   10.2 The I/O stream model
+   10.3 Files
+   10.4 Opening a file
+   10.5 Reading and writing a file
+   10.6 I/O error handling
+   10.7 Reading a single value
+   10.7.1 Breaking the problem into manageable parts
+   10.7.2 Separating dialog from function
+   
+   10.8 User-defined output operators
+   10.9 User-defined input operators
+   10.10 A standard input loop
+   10.11 Reading a structured file
+   10.11.1 In-memory representation
+   10.11.2 Reading structured values
+   10.11.3 Changing representations

# ## 10.1 Input and output

Without data, computing is pointless. We need to get data into our program to do interesting computations and we need to get the results out again. In §4.1, we mentioned the bewildering variety of data sources and targets for output. If we don’t watch out, we’ll end up writing programs that can receive input only from a specific source and deliver output only to a specific output device. That may be acceptable (and sometimes even necessary) for specialized applications, such as a digital camera or a sensor for an engine fuel injector, but for more common tasks, we need a way to separate the way our program reads and writes from the actual input and output devices used. If we had to directly address each kind of device, we’d have to change our program each time a new screen or disk came on the market, or limit our users to the screens and disks we happen to like. That would be absurd.

Most modern operating systems separate the detailed handling of I/O devices into device drivers and then access the device drivers through an I/O library that makes I/O from/to different sources appear as similar as possible. Generally, the device drivers are deep in the operating system where most users don’t see them, and the I/O library provides an abstraction of I/O so that the programmer doesn’t have to think about devices and device drivers:

![](bbox=[0.2, 0.72, 0.8, 0.93])
However, sometimes it is more efficient to program the I/O operations explicitly. The idea is to issue a time-consuming read or write operation and gain control back before it has completed. Other useful work can then proceed in parallel. At some point, the program can poll the I/O operation using the *inquire* statement to probe to see if it has completed. Alternatively, both the *wait* and the *inquire* statements can block execution of the program until the operation has completed. File positioning statements, such as *rewind*, can also block the program execution until the I/O operation terminates.

Several key areas need to be addressed by any program that uses asynchronous I/O:

+   - Ensure asynchronous I/O is supported by the operating system for the file.
+   - Ensure that requests will be large enough that the additional coding complexity will be beneficial.
+   - Document and account for side effects by using the *asynchronous* attribute.
+   - Check for errors upon issuing the I/O request.
+   - Ensure completion to the extent possible.
+   - Check for errors upon completion of the I/O request.

When you open a file for asynchronous I/O, by using the *asynchronous='yes'* specifier in the *open* statement, you should check the result returned by the *iostat* argument. If the file cannot be properly connected in asynchronous mode, it may be necessary to provide alternative code to perform normal synchronous requests.

Two key performance parameters for a device are its latency, which is the time it takes for a typical minimal request to begin, and its bandwidth, which is the speed additional data can be transferred between the device and the computer's memory once the operation has begun. These specifications can be determined by looking at manufacturer's data sheets and by using benchmarking tools such as *lmd* (see Reference [48]).

A typical disk drive at the time of this writing spins at 7200 RPM, giving a maximum rotational latency of about 8 milliseconds. Ignoring operating system and hardware buffering, large data transfers run at about 150 megabytes per second. To checkpoint a large three-dimensional array, say 1000x1000x128 data points at 8 bytes per point, the time required is easily computed. It would take:

0.008 + 1.024e9/1.50e8 = 6.835 seconds

If this operation needs to be performed many times, it could be beneficial to split the data across multiple disk drives by using asynchronous I/O.

When declaring variables, the *asynchronous* attribute is used to indicate data objects that are in the I/O list of synchronous operations. The attribute indicates that side-effects on the objects can occur, so compilers will be conservative in how they optimize code. In this sense, the attribute is similar to the *volatile* attribute. However, *asynchronous* is weaker than *volatile* because
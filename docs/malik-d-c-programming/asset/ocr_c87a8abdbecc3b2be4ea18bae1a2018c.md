# C++ Stream Classes

Chapter 3 described in detail how to perform input/output (I/O) using standard I/O devices and file I/O. In particular, you used the object cin, the extraction operator >>, and functions such as get and ignore to read data from the standard input device. You also used the object cout and the insertion operator << to send output to the standard output device. To use cin and cout, the programs included the header file iostream, which includes the definitions of the classes istream and ostream. Moreover, for file I/O, the programs included the header file fstream, and they used objects of type ifstream for file input and objects of type ofstream for file output. This section briefly describes how stream classes are related and implemented in C++.

In C++, stream classes are implemented using the inheritance mechanism, as shown in Figure 11-6.

![](bbox=[0.2, 0.38, 0.89, 0.57])

FIGURE 11-6 C++ stream classes hierarchy

Figure 11-6 shows the stream classes that we have encountered in previous chapters. From this figure, it follows that the class ios is the base class for all stream classes. Classes istream and ostream are directly derived from the class ios. The class ifstream is derived from the class istream, and the class ofstream is derived from the class ostream. Moreover, using the mechanism of multiple inheritance, the class iostream (not to be confused with the header file iostream—these are separate things) and the class fstream are derived from the class iostream. (The classes iostream and fstream are not discussed in this book.)

The class ios contains formatting flags and member functions to access and/or modify the setting of these flags. To identify the I/O status, the class ios contains an integer status word. This integer status word provides a continuous update that reports the status of the stream.

The classes istream and ostream are responsible for providing the operations for the data transfer between memory and devices. The class istream defines the extraction operator, >>, and functions such as get and ignore. The class ostream defines the insertion operator, <<, which is used by the object cout.
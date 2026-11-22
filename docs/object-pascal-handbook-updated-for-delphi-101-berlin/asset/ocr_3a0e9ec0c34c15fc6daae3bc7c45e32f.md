+   - System.IOUtils defines records for file system access (files, folders, paths), which were covered earlier in this chapter.
+   - System.JSON includes same core classes for processing data in the commonly used JavaScript Object Notation, or JSON.
+   - System.Math defines functions for mathematical operations, including trigonometric and financial functions. It also has other units in its namespace for vectors and matrices.
+   - System.Messaging has shared code for messages handling on different operating systems.
+   - System.NetEncoding includes processing for some common Internet encodings, like base64, HTML, and URL.
+   - System.RegularExpressions defines regular expression (regex) support.
+   - System.Rtti has the entire set of RTTI classes, as explained in Chapter 16.
+   - System.StrUtils has the core and traditional string processing functions.
+   - System.SyncObjs defines a few classes for synchronizing multi-threaded applications.
+   - System.SysUtils has the basic collection of system utilities, with some of the most traditional ones dating back to the early days of the compiler.
+   - System.Threading includes the interfaces, records and classes of the fairly recent Parallel Programming Library.
+   - System.Types has some core additional data types, like TPoint, TRectangle, and TSize records, the TBitConverter class, and many more basic data types used by the RTL.
+   - System.TypInfo defines the older RTTI interface, also introduced in Chapter 16, basically superseded by those in the System.RTTI unit.
+   - System.Variants and System.VarUtils have functions for working with variants (a language feature covered in Chapter 5).
+   - System.Zip interfaces a file compression and decompression library.

There are also several other portions of the RTL that are sub-sections of the System name space, with each section encompassing multiple units (occasionally a large numbers, like the System.win namespace), including HTTP clients (System.Net), and Internet of Things support (System.Beacon, System.Bluetooth, System.Sensors, and System.Tether). There are also, of course, translated APIs and headers file for interfacing with all of the supported operating systems.
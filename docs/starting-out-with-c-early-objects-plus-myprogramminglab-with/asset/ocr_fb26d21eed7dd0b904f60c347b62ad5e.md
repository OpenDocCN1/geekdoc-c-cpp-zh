13.30 ios::beg The offset is calculated from the beginning of the file
ios::end The offset is calculated from the end of the file
ios::curr The offset is calculated from the current position

13.31 0

13.32 file.seekp(100L, ios::beg);
Moves the write position to the one hundred first byte (byte 100) from the beginning of the file.
file.seekp(-10L, ios::end);
Moves the write position to 10 bytes before the end of the file.
file.seekp(-25L, ios::cur);
Moves the write position 25 bytes backward from the current position.
file.seekp(30L, ios::cur);
Moves the write position 30 bytes forward from the current position.

13.33 file.open("info.dat", ios::in | ios::out);
Input and output
file.open("info.dat", ios::in | ios::app);
Input and output. Output will be appended to the end of the file.
file.open("info.dat", ios::in | ios::out | ios::ate);
Input and output. If the file already exists the program goes immediately to the end of the file.
file.open("info.dat", ios::in | ios::out | ios::binary);
Input and output, binary mode

# Chapter 14

14.1 A simple case of the problem that can be solved without recursion.
14.2 The function calls itself with no way of stopping. It creates an infinite recursion.
14.3 10
14.4 In direct recursion, a recursive function calls itself. In indirect recursion, function A calls function B, which in turn calls function A.

# Chapter 15

15.1 Let p be a pointer pointing to an object ob of a class that is part of an inheritance hierarchy. In general, p will be a pointer to some base class B, and the object ob will be an instance of a class D derived from B. Let f be a member function of B that is overridden in D. If the call p->f() is being made, static binding will call the version of f that is in the class B. Static binding will select the function to call based on the type of the pointer and will do so at compile time. Dynamic binding will wait until runtime and will select the version of f that is in D, the class of the object.
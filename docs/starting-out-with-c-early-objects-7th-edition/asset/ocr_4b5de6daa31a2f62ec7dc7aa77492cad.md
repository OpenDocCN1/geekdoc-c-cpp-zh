void display(char ch, int row, int row):
can be used to display the image map's shape at
a given position. The first of the two methods
specifies a fill character to be used for the
display; the second uses the asterisk as
a convenience method-it calls the first
display method and passes the asterisk as
fill character. Finally, the method

void erase(char ch, int row, int col):
is used to erase the image map's shape at
a given position. The full implementation of
the ImageMap class, and an illustration of its
use to achieve graphics animation, are shown in
the listings that follow.

```
Contents of ImageMap.h
1: #include <iostream>
2: #include <cctype>
3: #include <windows.h>
4: using namespace std;
5:
6: const HANDLE console = GetStdHandle(STD_OUTPUT_HANDLE);
7:
8: class ImageMap: public COORD {
9: public:
10: // Add an array of coordinates to the image map
11: void add(COORD coordinates[])
12: {
13: // Convenience method for adding an array of coordinates
14: // to the image map
15: // Display a given character at a specified position
16: void display(char ch, int col, int row);
17: // Display an asterisk at a given position
18: void display(int col, int row);
19: {
20: display('*', col, row);
21: }
22:
23: // Erase whatever character is at a given position
24: void erase(int col, int row);
25: {
26: erase(' ', col, row);
27: }
28: };
```
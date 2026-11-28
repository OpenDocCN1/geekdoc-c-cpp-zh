| Mode Flag | Description |
| :--- | :--- |
| ios::beg | The offset is calculated from the beginning of the file. |
| ios::end | The offset is calculated from the end of the file. |
| ios::cur | The offset is calculated from the current position. |

Table 13-6 shows examples of seekp and seekg using the various mode flags.

| Statement | How It Affects the Read/Write Position |
| :--- | :--- |
| file.seekp(32L, ios::beg); | Sets the write position to the 33rd byte (byte 32) from the beginning of the file. |
| file.seekp(-10L, ios::end); | Sets the write position to the 11th byte (byte 10) from the end of the file. |
| file.seekp(120L, ios::cur); | Sets the write position to the 121st byte (byte 120) from the current position. |
| file.seekg(2L, ios::beg); | Sets the read position to the 3rd byte (byte 2) from the beginning of the file. |
| file.seekg(-100L, ios::end); | Sets the read position to the 101st byte (byte 100) from the end of the file. |
| file.seekg(40L, ios::cur); | Sets the read position to the 41st byte (byte 40) from the current position. |
| file.seekg(0L, ios::end); | Sets the read position to the end of the file. |

Notice that some of the examples in Table 13-6 use a negative offset. Negative offsets result in the read or write position being moved backward in the file, while positive offsets result in a forward movement.

Assume the file letters.txt contains the following data:

```
abcdefghijklmnopqrstuvwxyz
```

Program 13-14 uses the seekg function to jump around to different locations in the file, retrieving a character after each stop.

```
1 // This program demonstrates the seekg function.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
```
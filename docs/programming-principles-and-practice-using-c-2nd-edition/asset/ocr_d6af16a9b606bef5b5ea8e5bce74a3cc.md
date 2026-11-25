| File stream open modes |
| :--- |
| ios_base::app | append (i.e., add to the end of the file) |
| ios_base::ate | “at end” (open and seek to end) |
| ios_base::binary | binary mode — beware of system-specific behavior |
| ios_base::in | for reading |
| ios_base::out | for writing |
| ios_base::trunc | truncate file to 0 length |

A file mode is optionally specified after the name of the file. For example:

```
```cpp
ofstream of1 (name1); // defaults to ios_base::out
ifstream if1 (name2); // defaults to ios_base::in

ofstream ofs (name, ios_base::app); // ofstreams by default include
// ios_base::out
fstream fs ("myfile", ios_base::in|ios_base::out); // both in and out
```
```

The | in that last example is the "bitwise or" operator (§A.5.5) that can be used to combine modes as shown. The app option is popular for writing log files where you always add to the end.

In each case, the exact effect of opening a file may depend on the operating system, and if an operating system cannot honor a request to open a file in a certain way, the result will be a stream that is not in the good() state:

```
```cpp
if (!fs) // oops: we couldn't open that file that wa
```
```

The most common reason for a failure to open a file for reading is that the file doesn't exist (at least not with the name we used):

```
```cpp
ifstream ifs ("readings");
if (!ifs) // error: can't open "readings" for reading
```
```

In this case, we guess that a spelling error might be the problem.

Note that typically, an operating system will create a new file if you try to open a nonexistent file for output, but (fortunately) not if you try to open a non-existent file for input:

```
```cpp
ofstream ofs ("no-such-file"); // create new file called no-such-file
ifstream ifs ("no-file-of-this-name"); // error: it will not be good()
```
```
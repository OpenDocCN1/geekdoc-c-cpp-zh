reach it. If you've ever searched for a song on a cassette tape, you understand sequential access. To find a song, you have to listen to all the songs that come before it or fast-forward over them. There is no way to immediately jump to that particular song.

Although sequential file access is useful in many circumstances, it can slow a program down tremendously. If the file is very large, locating information buried deep inside it can take a long time. Alternatively, C++ allows a program to perform random file access. In random file access, a program may immediately jump to any byte in the file without first reading the preceding bytes. The difference between sequential and random file access is like the difference between a cassette tape and a compact disc. When listening to a CD, there is no need to listen to or fast-forward over unwanted songs. You simply jump to the track that you want to listen to. This is illustrated in Figure 13-4.

# Figure 13-4

![](bbox=[0.32, 0.36, 0.78, 0.52])

# The seekp and seekg Member Functions

File stream objects have two member functions that are used to move the read/write position to any byte in the file. They are seekp and seekg. The seekp function is used with files opened for output, and seekg is used with files opened for input. (It makes sense if you remember that “p” stands for “put” and “g” stands for “get.” seekp is used with files that you put information into, and seekg is used with files you get information out of.)

Here is an example of seekp’s usage:

```
file.seekp(20L, ios::beg);
```

The first argument is a long integer representing an offset into the file. This is the number of the byte you wish to move to. In this example, 20L is used. (Remember, the L suffix forces the compiler to treat the number as a long integer.) This statement moves the file’s write position to byte number 20. (All numbering starts at 0, so byte number 20 is actually the 21st byte.)

The second argument is called the mode flag, and it designates where to calculate the offset from. The flag ios::beg means the offset is calculated from the beginning of the file. Alternatively, the offset can be calculated from the end of the file or the current position in the file. Table 13-5 lists the flags for all three of the random-access modes.
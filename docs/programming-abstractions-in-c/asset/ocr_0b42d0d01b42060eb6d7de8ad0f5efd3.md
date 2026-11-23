![](bbox=[0.21, 0.12, 0.63, 0.22])

Although the logic behind the implementation of `promptUserForFile` is easy to follow, there are a few important details that are worth mentioning. The `open` call, for example, needs to use `c_str` to convert the C++ string stored in `filename` to the old-style C string that the stream library requires. Similarly, the call to `clear` inside the `while` loop is necessary to ensure that the failure status indicator in the stream is reset before the user enters a new file name.

When you are reading character data from an input file, you will sometimes find yourself in the position of not knowing that you should stop reading characters until you have already read more than you need. Consider, for example, what happens when the C++ extraction operator tries to read an integer, which is represented as a string of decimal digits. The library implementation cannot know that the number is finished until it reads a character that is not a digit. That character, however, may be part of some subsequent input, and it is essential not to lose that information.

C++ solves this problem for input streams by exporting a method called `unget` that has the following form:

```
infile.unget();
```

The effect of this call is to “push” the most recent character back into the input stream so that it is returned on the next call to `get`. The specifications for the C++ library guarantees that it will always be possible to push one character back into the input file, but you should not rely on being able to read several characters ahead and then push them all back. Fortunately, being able to push back one character is sufficient in the vast majority of cases.

# Line-oriented I/O

Because files are usually subdivided into individual lines, it is often useful to read an entire line of data at a time. The stream function that performs this operation is called `getline`, which is not the same as the `getLine` function from `simpio.h` even though they serve a similar purpose. The `getline` function—which is defined as a free function rather than a method—takes two reference parameters: the input stream from which the line is read and a string variable into which the result is written. Calling
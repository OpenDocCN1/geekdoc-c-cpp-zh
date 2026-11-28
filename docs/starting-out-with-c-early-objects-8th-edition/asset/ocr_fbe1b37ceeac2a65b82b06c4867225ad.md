# Figure 5-9 Reading data from a file

![](bbox=[0.1, 0.12, 0.9, 0.48])

# Types of Files

In general, there are two types of files: text and binary. A text file contains data that has been encoded as text, using a scheme such ASCII or Unicode. Even if the file contains numbers, those numbers are stored in the file as a series of characters. As a result, the file may be opened and viewed in a text editor such as Notepad. A binary file contains data that has not been converted to text. As a consequence, you cannot view the contents of a binary file with a text editor. In this chapter we will work only with text files. In Chapter 13 you will learn to work with binary files.

# File Access Methods

There are two general ways to access data stored in a file: sequential access and direct access. When you work with a sequential access file, you access data from the beginning of the file to the end of the file. If you want to first read a piece of data that is stored at the very end of the file, you have to first read all of the data that comes before it. You cannot jump directly to the desired data. This is similar to the way cassette tape players work. If you want to listen to the last song on a cassette tape, you have to either fast-forward over all of the songs that come before it or listen to them. There is no way to jump directly to a specific song.

When you work with a random access file (which is also known as a direct access file), you can directly access any piece of data in the file without reading the data that comes before it. This is similar to the way a CD player or an MP3 player works. You can jump directly to any song that you want to listen to.

This chapter focuses on sequential access text files. These files are easy to work with, and you can use them to gain an understanding of basic file operations. In Chapter 13 you will learn to work with random access and binary files.
![](bbox=[0.11, 0.08, 0.88, 0.42])

# A file pointer is used to read in the contents of a file I

n the previous chapter, we looked at how to get input from the user at the console. In this chapter, we'll look at the other common method of input and output in C: reading and

writing files.

Many programs need to be able to access files on the host computer's disk; even if it's just for saving user preferences and the like, file access is a fundamental requirement for a lot of programming tasks.

In C, files are accessed by use of file pointers. A file pointer contains all the information required to access a file: both its name and location on the file system, and the current position within the file at which data will be read or written.

So the first thing we need to do is to get a file pointer. This is done using the C function fopen, which takes two arguments. The first argument is the path to the file, including its name and extension. The second argument is called
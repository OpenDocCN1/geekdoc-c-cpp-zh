![](bbox=[0.276, 0.103, 0.882, 0.453])

**FIGURE 6.8**
This program creates a thumbnail index of all images in a given directory.

# Creating a Directory Handle with opendir()

Of course, directory operations focus on a particular directory. It's smart to store a directory name in a variable for easy changing, as directory conventions change when you migrate your programs to different systems. In the ImageIndex program, I stored the target directory in a variable called $dirName. You can store the directory as a relative reference (in which case it is located in reference to the current program's directory) or as an absolute reference (in the current file system).

# Getting a List of Files with readdir()

The readdir() function reads a file from a valid directory pointer. Each time you call the readdir() function, it returns the name of the next file it finds, until no files are left. When the function has run out of files, it returns the value FALSE.

I find it useful to store all the directory files in an array, so I usually loop like this:

```
//add all files in directory to $theFiles array
$currentFile = "";
while ($currentFile != false){
$currentFile = readdir($dp);
$theFiles[] = $currentFile;
} // end while
```
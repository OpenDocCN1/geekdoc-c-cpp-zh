```
int rmdir(const char *path);
```

The argument *path specifies the path of the directory we want to delete from the disk. The following program demonstrates this function in details:

# Program # 24

```
//include header files here
void main()
{
int stat;
stat = rmdir("C:/test"); //Delete the directory test from drive C
if (stat == 0)
cout<<"Directory has successfully deleted";
else
{
cout<<"Unable to delete directory";
exit(1);
}
getch(); //press any key to exit program
}
```

# The getcurdir() Function

This function is used to get the name of the current working directory. When this function gets the name of the current working directory then it returns 0, otherwise it returns –1. Following is its general declaration:

```
int getcurdir(int drive, char *directory);
```

This function takes two arguments. The first argument drive specifies a drive number (0 = default, 1 = A, 2 = B, 3 = C, etc), the second argument *directory points to an area of memory where the null terminated directory name will be placed.

# The getcwd() Function

This function is used to get the full path name of a working directory. When this function is executed successfully then it returns
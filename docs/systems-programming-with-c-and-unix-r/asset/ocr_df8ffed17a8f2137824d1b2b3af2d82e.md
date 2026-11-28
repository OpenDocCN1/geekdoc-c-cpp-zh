15. Write a program that provides a file listing for the given directory. The program should list the filename, file size, and time last modified for each file within the directory. The program should provide the user with the option to sort the listing based on filename, on file size, or on time last modified. The program should run once and quit (it does not loop).

The syntax (usage) for the program should be

```
prog_name [directory] [[-s] [-t]]
```

where -s indicates sort by file size and -t indicates sort by time last modified. These flags are optional but mutually exclusive. The directory is also optional; if it is omitted, then a default directory of "" (the current directory) should be assumed. Every possible combination of command line arguments from the above syntax should be tested.

The output should be displayed with fixed-width columns for the size and date. Column orders should be size, then date, then filename. The time last modified should be printed as a 12-character string (e.g., "Oct 10 11:37"). This can be done by manipulating the returned string from the ctime() function and printing only a portion of it.

If the given directory is not a directory—for example, if it is a single filename—then the program should report an error and quit.

Sorting of filenames should be done in a to z order. No special cases need to be handled; simple ASCII ordering is sufficient (this means for example, that uppercase A through Z comes before lowercase through z; they do not need to be interleaved). Sorting of file sizes should be done largest to smallest. Sorting of times should be sorted most recent to least recent. Because the year is not to be shown in the printed listing, this may look out of order, but that is not an issue to be addressed in this exercise.
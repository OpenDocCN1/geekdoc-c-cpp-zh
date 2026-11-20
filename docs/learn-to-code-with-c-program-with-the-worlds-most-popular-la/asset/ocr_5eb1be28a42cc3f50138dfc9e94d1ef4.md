yourfile, but it’s important to do so. On some systems, when writing to the file system, the write doesn’t actually complete until fclose is called; if your program doesn’t call fclose, you might find that you write to files and nothing shows up in them.

```
if (fp) {
for (value = 30; value < 40; value++) {
fputc (value, fp); }
fclose (fp);
}
}
```

In this case, we open the file /home/pi/output.txt with the mode "wb", which indicates ‘write binary’. This opens the file for writing; if this file already exists, the contents are deleted.

We then call the function fputc (for ‘file put character’) in a loop, writing the bytes 30, 31...39 to the file. (These are the character codes for the text characters for the 10 digits 0, 1...9.) As before, we then close the file pointer. If you run this and then look in your home directory, you should find the file output.txt, containing the string 0123456789.

Right Reading orwriting a file requires a file pointer to be opened with fopen, and the resulting pointer is then used in all operations. Remember to close the pointer afterwards with fclose

> [ READ AND WRITE THE SAME FILE ]

You can open a file for simultaneous reading and writing with the same
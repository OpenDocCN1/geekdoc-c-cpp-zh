# FIGURE 11.1 (continued)

```
/* Close files and notify user of backup completion */
fclose(inp);
fclose(outp);
printf("Copied %s to %s.\n", in_name, out_name);
return(0);
}
```

could not be successfully opened; in this case, the user is asked to reenter the name of the file.

In the next program segment, a similar for loop is used to get the name of an output file and to open the file, storing the file pointer in outp.

The for loop that follows manipulates not the standard I/O streams but rather the input and output files accessed through the file pointers in inp and outp. Function getc is called repeatedly to take one character at a time from the input file, and putc echoes these characters to the output file. When the copy is complete, the calls to fclose release the two files after writing an <eof> on the output file.

Figure 11.2 shows the input and output streams used by the file backup program.

# FIGURE 11.2
Input and Output Streams for File Backup Program

![](bbox=[0.25, 0.61, 0.9, 0.88])
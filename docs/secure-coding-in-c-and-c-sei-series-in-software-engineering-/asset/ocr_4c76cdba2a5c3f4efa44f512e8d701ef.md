```
01 char *file_name;
02 int new_file_mode;
03
04 /* initialize file_name and new_file_mode */
05
06 int fd = open(
07     file_name, O_CREAT | O_WRONLY, new_file_mode
08 );
09 if (fd == -1) {
10     /* handle error */
11 }
```
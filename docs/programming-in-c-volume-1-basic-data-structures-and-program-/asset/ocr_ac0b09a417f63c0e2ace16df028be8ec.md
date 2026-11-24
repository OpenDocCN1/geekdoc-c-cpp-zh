| Name | Prototype | Functionality | Return value |
|---|---|---|---|
| puts | int puts(char *str); | Write the C string pointed by str to the standard output and appends a newline character (\n). | A non-negative value on success, EOF on error |
| read | int read(int fd, char *buf, unsigned count); | Read up to count bytes from file descriptor fd into the buffer starting at buf. | The number of bytes read on success, -1 on error |
| remove | int remove(char *fname); | Delete the file whose name is specified in fname. | 0 on success, -1 on error |
| rename | int remove(char *oname, char *nname); | Change the name of the file or directory specified by oname to nname. | 0 on success, -1 on error |
| rewind | void rewind(FILE *fp); | Set the position indicator associated with fp to the beginning of the file, clear the end-of-file and error internal indicators. | None |
| scanf | int scanf(char *format, args, ... ); | Read data from stdin and stores them according to the parameter format into the locations pointed by the additional arguments. | The number of items of the argument list successfully filled. EOF if end-of-file is reached. 0 on error. |
| sscanf | int sscanf(const char *str, const char *format, ... ); | Read data from str and stores them according to parameter format into the locations given by the additional arguments, as if scanf was used, but reading from s instead of the standard input. | The number of items in the argument list successfully filled. -1 on error, and the error reason is stored in errno. |
| write | int write(int fd, char *buf, unsigned count); | Write up to count bytes from the buffer starting at buf to the file referred to by the file descriptor fd. | The number of bytes written on success, -1 on error. |

# ## 5 Dynamic storage allocation functions

To use dynamic storage allocation functions (see Table C.5), we should use the following preprocessing command in our source file.

```
#include <stdio.h> or #include "stdlib.h"
```
encountering the end of the file. The returned value is stored in the unsigned char ch. Hence, on comparison it will always be unequal to EOF and thus the while loop becomes infinite.

# 27. Compilation error:

# Explanation:

In the declaration statement, the variable fp is declared to be of type FILE and not FILE*. Hence, it cannot be used to hold the value returned by the function fopen, since the function fopen returns a value of type FILE*. Moreover, the conversion from the type FILE* to the type FILE is not a standard conversion and cannot be carried out by the compiler implicitly. Hence, there will be a compilation error.

# 28. Compilation error:

# Explanation:

The function fclose can have only one argument of type FILE*. Hence, the function call fclose(fp, fp2) is erroneous and leads to 'Extra parameter in call to fclose in function main' error.

# 29. 5 47

# Explanation:

The following file status macros are defined in the header file stdio.h:

| S.No. | File status flags | Description |
| :--- | :--- | :--- |
| 1. | #define F_RDWR 0x0003 | File is opened for reading/writing |
| 2. | #define F_READ 0x0001 | File is opened for reading only |
| 3. | #define F_WRT 0x0002 | File is opened for writing only |
| 4. | #define F_BUF 0x0004 | Stream is fully buffered |
| 5. | #define F_LBF 0x0008 | Stream is line buffered |
| 6. | #define F_ERR 0x0010 | Error indicator flag for the stream |
| 7. | #define F_EOF 0x0020 | End-of-file indicator for the stream |
| 8. | #define F_BIN 0x0040 | Stream is opened in binary mode |
| 9. | #define F_IN 0x0080 | Data are incoming |
| 10. | #define F_OUT 0x0100 | Data are outgoing |
| 11. | #define F_TERM 0x2000 | File is a terminal |

Since the file abc.txt is opened in read mode and as by default the stream is fully buffered, the flags _F_READ and _F_BUF for the stream are set. Thus, the value of fp->_flags will be equal to 0x0001 + 0x0004, i.e. 0x0005. Similarly, since the file abc.txt is opened in the binary update mode (i.e. read and write), the value of fp->_flags will be 0x0003 + 0x0004 + 0x0040, i.e. 0x0047.

# 30. The stream stdin is associated with a terminal

# Explanation:

Although the expression stdin->_flags & _F_TERM is not parenthesized, it still prints "The stream stdin is associated with a terminal" because the LSB of stdin->_flags is 1 (since the stream stdin is opened for reading only).

# Answers to Multiple-choice Questions

31. c 32. a 33. c 34. a 35. d 36. c 37. a 38. b 39. a 40. a
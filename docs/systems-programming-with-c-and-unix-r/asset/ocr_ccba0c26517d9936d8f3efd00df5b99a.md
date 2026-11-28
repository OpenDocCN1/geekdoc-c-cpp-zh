```
FILE *fpt;
char text[30];
int x;
fpt=fopen("data.txt","r+");
fscanf (fpt, "%s", text);
fscanf (fpt, "%d",&x);
fclose (fpt);
```

We will look at the byte transfers done in each fscanf() separately. A memory map of the result of the first fscanf() can be written as follows:

### File
| Byte | Value |
|---|---|
| 0 | 'F' (70) |
| 1 | 'o' (111) |
| 2 | 'r' (114) |
| 3 | 't' (116) |
| 4 | 'y' (121) |
| 5 | 't' (116) |
| 6 | 'w' (119) |
| 7 | 'o' (111) |
| 8 | '' (32) |

### Memory
| Label | Address | Value |
|---|---|---|
| text[0] | 400 | 'F' (70) |
| text[1] | 401 | 'o' (111) |
| text[2] | 402 | 'r' (114) |
| text[3] | 403 | 't' (116) |
| text[4] | 404 | 'y' (121) |
| text[5] | 405 | 't' (116) |
| text[6] | 406 | 'w' (119) |
| text[7] | 407 | 'o' (111) |
| text[8] | 408 | '\0' (0) |

Values for the bytes are shown as ASCII symbols and as two's complement integers in parentheses. The first fscanf() results in 8 bytes being transferred from the file to the variable text. In the file, the next byte has a value of 32 (the space character), but this byte is not transferred. Instead, the next byte in the text array is given a value of 0 (the NULL character). A memory map of the result of the second fscanf() reveals more byte manipulations during the transfer:

### File
| Byte | Value |
|---|---|
| 9 | '4' (52) |
| 10 | '2' (50) |
| 11 | '' (32) |

### Memory
| Label | Address | Value |
|---|---|---|
| x | 430-433 | 42 |

The second fscanf() results in 2 bytes being transferred from the file to the variable x. However, the 2 bytes are also converted into a 4-byte (int variable size),
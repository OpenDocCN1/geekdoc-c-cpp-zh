```
char cells[9][9]; // cells' values
bool allowed[9][9][10]; // allowed value in a cell; [][][0] not used
} Sudoku;
bool readSudoku(char * filename, Sudoku * sud);
void printSudoku(Sudoku * sud);
void saveSudoku(char * filename, Sudoku * sud);
void solveSudoku(Sudoku * sud);
bool networkSudoku(char * ipaddr, int port, Sudoku * sud, int * servsock);
void sendSudoku(int servsock, Sudoku * sud);
#endif
```

The program provides the following functions:

+   1. readSudoku: read an unsolved Sudoku from a file
+   2. solveSudoku: fill the cells of Sudoku
+   3. printSudoku: print the status of Sudoku
+   4. saveSudoku: save the solved Sudoku to a file

Two functions networkSudoku and sendSudoku allow the program to obtain a puzzle from the Internet. More details about network programming will be explained in Section 25.5. The readSudoku function opens a file, reads one character at a time using fgetc (line 27) and stores the value in a one-dimensional array called numbers (line 28). This program uses this one-dimensional array so that it can take advantage of the one million Sudoku problems on https://www.kaggle.com/bryanpark/sudoku. Section 25.5 will provide more details about the one million Sudoku problems. The readSudoku function skips '\n' at the end of each line (line 31).

```
bool readSudoku(char * filename, Sudoku * sud)
{
FILE * fptr = fopen(filename, "r");
if (fptr == NULL) { return false; }
char numbers[81];
int cnt = 0;
for (int row = 0; row < 9; row ++)
{
int ch;
for (int col = 0; col < 9; col ++)
{
ch = fgetc(fptr);
numbers[cnt] = ch;
cnt ++;
}
ch = fgetc(fptr); // remove '\n'
}
fclose(fptr);
createSudoku(numbers, sud);
return true;
}
```
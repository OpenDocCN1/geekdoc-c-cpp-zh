value has already been used, this function returns false. If this value has not been used, function returns true at the end.

```
220 static bool isValidFill(Sudoku * sud, int row, int col, char val)
221 {
222 for (int colcnt = 0; colcnt < 9; colcnt ++)
223 {
224 if (colcnt != col)
225 {
226 if (sud-> cells[row][colcnt] == val) // already used
227 { return false; }
228 }
229 }
230 for (int rowcnt = 0; rowcnt < 9; rowcnt ++)
231 {
232 if (rowcnt != row)
233 {
234 if (sud -> cells[rowcnt][col] == val)
235 { return false; }
236 }
237 }
238 int rowstart = (row / 3) * 3;
239 int colstart = (col / 3) * 3;
240 for (int rowcnt = rowstart; rowcnt < rowstart + 3; rowcnt ++)
241 {
242 for (int colcnt = colstart; colcnt < colstart + 3; colcnt ++)
243 {
244 if ((rowcnt != row) && (colcnt != col))
245 {
246 if (sud -> cells[rowcnt][colcnt] == val)
247 { return false; }
248 }
249 }
250 }
251 return true;
252 }
```

Sudoku is another example where recursion can be used “naturally”. Sudoku meets the three essential properties of recursion explained in Chapter 13. Sudoku has recurring patterns because each cell has to follow the same rules. The changes occur because the cells are filled gradually. The stop condition is met when all cells are filled.

# 25.4 Design Decisions

This section explains the thinking process so that readers understand the factors considered in this solution. This chapter explains why the sample solution is written in
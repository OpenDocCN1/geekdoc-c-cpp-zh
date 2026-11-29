Class Boys Girls
Total
1a 12 15 27
1b 16
14 30
Total 28
29
57

The numbers are supposed to add up horizontally and vertically.

The program reads the title line and then does the sums for each line until it reaches the final line labeled “Total”:

```
int main()
{
ptg10564057
ifstream in("table .txt");
// input file
if (!in) cerr << "no file\n";
string line;
// input buffer
int lineno = 0;
```
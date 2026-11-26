```
1 signed int si = INT_MIN;
2 unsigned int ui;
3 if (si < 0) {
4 /* handle error condition */
5 }
6 else {
7 ui = (unsigned int)si; /* cast eliminates warning */
8 }
```
```
1 char outbuf[512];
2 char buffer[512];
3 sprintf(
4     buffer,
5     "ERR Wrong command: %.400s",
6     user
7 );
8 sprintf(outbuf, buffer);
```
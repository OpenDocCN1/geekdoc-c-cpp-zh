```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 if (((unsigned int) cch) >= MAX) {
05     __report_rangecheckfailure();
06 }
07 buf[cch] = '\0';
```
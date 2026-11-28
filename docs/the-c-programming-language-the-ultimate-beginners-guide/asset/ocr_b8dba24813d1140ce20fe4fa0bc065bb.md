```
```
9
10     printf("Type some text: ");
11     fgets(string,64,stdin);
12     printf("You typed:\n%s\n",string);
13     shouting(string);
14     printf("If you were shouting, you'd typed:\n%s\n",string);
15 
16     return(0);
17 }
18 
19     void shouting(char *input)
20     {
21             while(*input)
22             {
23                     *input = toupper(*input);
24                     input++;
25             }
26     }
27 
28 
```
```

The code above is one example of making use of pointers to manipulate a string in a function, where the function is not required to give any value back. At line 19, the function 'shouting' receives a string and chews through it one character after another. Each and every character scanned is then sent to the toupper function.

The toupper function, if you still remember from our discussions in the previous chapters, converts any lowercase letter to uppercase, hence the name 'toupper.' Build and run this code. As you can see, the program works like a charm. It works all without the need to return any value from the function. Now look at the code below:

```
```
1    #include <stdio.h>
2    #include <ctype.h>
3 
4    char *encrypt(char *input);
5 
6    int main()
7    {
8            char *instructions = "Deliver the package to Berlin";
9 
10           printf("Here are your secret instructions:\n%s\n",encrypt(instructions));
11 
12           return(0);
13     }
14 
15     char *encrypt(char *input)
16     {
```
```
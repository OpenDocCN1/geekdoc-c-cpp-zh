
Save the change, and then build and run the code. Now you see a series of memory locations. Because the compiler allocated space for the strings and stuck null characters at the end, each memory location does reference a string. By the way, this method of storing multiple strings is far more efficient than declaring a two-dimensional array.

In that case, you must declare the array so that each string occupies as many characters of storage as the longest string. At our code’s pointer array declaration, that’s not an issue. Take a look at the code below:

```
1    #include <stdio.h>
2
3    int main()
4    {
5        char *gang[5] = {
6            "Spanky",
7            "Buckwheat",
8            "Alfalfa",
9            "Darla",
10           "Pete the Pup"
11       };
12       int x;
13       char *cptr;
14
15       for(x=0;x<5;x++)
16       {
17           cptr = gang[x];
18           while(*cptr)
19           {
20               putchar(*cptr);
21               cptr++;
22           }
23           putchar('\n');
24       }
25
26       return(0);
27   }
28
```

This code is another version of the previous example. Here, the for loop moves through each pointer in the array. For each iteration, the pointer variable cptr is assigned to the base address of each string. A while loop then churns through the strings one character at a time. Build and run this code.

The output is the same, although the method of printing each string was different. Pointer variable `cptr` is used to display each character by walking through the memory locations where the characters are stored. Now something might bother you about this code. That's line 17, if you haven't picked it up already. It uses array notation.

A better solution would be to convert this heinous notation into pointer notation. To do so, make this change to the code:

```
1  #include <stdio.h>
2
3  int main()
4  {
5      char *gang[5] = {
6          "Spanky",
7          "Buckwheat",
8          "Alfalfa",
9          "Darla",
10         "Pete the Pup"
11     };
12     int x;
13     char *cptr;
14
15     for(x=0;x<5;x++)
16     {
17         cptr = *(gang+x);
18         while(*cptr)
19         {
20             putchar(*cptr);
21             cptr++;
22         }
23         putchar('\n');
24     }
25
26     return(0);
27  }
```

This notation uses the memory addresses stored in the `gang` variable. The memory locations are used, not the string. Then the value `x` is added to each, and each time the loop references the next array element, which is the base address of a string. It has to be enclosed in parenthesis because the memory location is manipulated first. Then the contents of that location—the asterisk fetches the string—is referenced later. Save the changes, and then build and run the code.

As you can see, the output is the same. More can be done with pointers here, and we could broach upon the topic of pointers to pointers and all double asterisk notation. But that's more of a topic for an advanced level. In fact, here's a tip: When you see the dreaded double asterisk pointer notation, it is almost always a sign that you're dealing with an array of strings, or specifically, an array of memory locations for each of those strings.

## Conclusion

There you have it. That is all there is to the basics of C programming. The only reason all of this is scary, and the only reason anybody is nervous about programming in C, is because they do not have a firm foundation of the basics of the C programming language. Once you understand the basic syntax and various elements of C, it all gets exceptionally easy.

The topics covered in this book, though they might seem complicated to you at this point, is just pretty basic. We are confident that everything that we've covered in this book will help you get a firm grasp of the basics of C. In addition, this book will help you fully understand the more advanced levels of C language, such as object oriented C programming.

We would like to thank you for buying this book. We hope that you learned a lot about the C programming language. Feel free to make this book your beginner's quick guide as you explore the intricacies of this fantastic programming language.

At this point, we would like to encourage you to tinker and play around with the C programming language. Try making programs of your own and see where it leads you.

The C language is truly an amazing programming language. We hope that this book becomes your stepping stone into being a well-rounded programmer.

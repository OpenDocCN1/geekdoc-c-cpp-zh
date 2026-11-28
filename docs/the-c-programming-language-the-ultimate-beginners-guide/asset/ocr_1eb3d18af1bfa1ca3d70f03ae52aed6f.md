```
```text
        2         #include <stdio.h>
        3
        4         int main()
        5         {
        6                     puts("Hello Mr. Progammer");
        7                     puts("I’m thrilled to meet you");
        8
        9                     return(0);
       10         }
       11
```
```

At this point, the editor highlights all the text in the code, which is not effectively one long comment because no ending comment characters have been written in our sample code above. Next, type your name and the date like so:

```
```text
        1         /* Charles Xavier October 10, 2016 */
        2         #include <stdio.h>
        3
        4         int main()
        5         {
        6                     puts("Hello Mr. Progammer");
        7                     puts("I’m thrilled to meet you");
        8
        9                     return(0);
       10         }
       11
```
```

After typing your name and date, type an asterisk and a slash to end the comment. As we’ve mentioned earlier, comments aren’t compiled, and you can prove it. Go ahead and save the changes to the source code, click Build and Run, and you will see that the output only displays the string arguments you specified for the puts functions.

A second type of comment uses two slash symbols “//” at the start of the line. You can use this comment to disable a statement in the code, which happens a lot when you are hunting down bugs or trying to fix something. Let’s try it out in line 6 of our previous example:

```
```text
        1         /* Charles Xavier October 10 , 2016 */
        2         #include <stdio.h>
        3
        4         int main()
        5         {
        6         //              puts("Hello Mr. Progammer");
        7                     puts("I’m thrilled to meet you");
        8
        9                     return(0);
```
```
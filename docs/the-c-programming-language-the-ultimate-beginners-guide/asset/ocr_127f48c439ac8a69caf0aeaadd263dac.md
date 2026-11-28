ways pointers are utilized in a function, how to transfer pointers to functions, and finally, how to give back pointers from functions.

There have been countless instances where we utilized functions in this book. You just probably did not recognize that it was happening. Take a look at the code below:

```
```
#include <stdio.h>

int main()
{
    char x;

    printf("Type a character: ");
    scanf("%c",&x);
    printf("Character %c\n",x);

    return(0);
}
```
```

As you can see from the code above, the *scanf* function makes use of pointer values, particularly the variable it scans and their corresponding memory locations. At line 8 of the code, the ampersand symbol scans the memory location of variable *x* and passes it back to the function--*scanf*.

As you may have already noticed, the value that was returned to *scanf*--the return value--is not utilized in the function itself. What happens instead, is that the function makes use of a pointer to designate the value directly to variable *x*. Smart, isn't it?

In the code below, the ampersand symbol isn't needed for the variable *name*. Why? Well, the reason is because the variable *name* is basically an array.

```
```
#include <stdio.h>

int main()
{
    char name[15];              /* room for 14 characters */

    printf("Your name? ");
    scanf("%s",name);
    printf("You are %s.\n",name);

    return(0);
}
```
```
```
#include<stdio.h>
int main(void)
{
    int i,k,tmp;
    char str[16];
    printf("Input a string:");
    i=0;
    while((str[i]=getchar())!='\n')
    {
        i++;
    }
    str[i]='\0';
    k=i-1;
    for(i=0;i<k;++i)
    {
        tmp=str[i];
        str[i]=str[k];
        str[k]=tmp;
        k--;
    }
}
```

| Name | Value |
| :--- | :--- |
| i | 1 |
| str | 0x0018FF2c ... |
| k | 3 |
| str[i] | 101 'e' |
| str[k] | 108 'l' |

# Figure 7.83: Process tracing 4.

```
#include<stdio.h>
int main(void)
{
    int i,k,tmp;
    char str[16];
    printf("Input a string:");
    i=0;
    while((str[i]=getchar())!='\n')
    {
        i++;
    }
    str[i]='\0';
    k=i-1;
    for(i=0;i<k;++i)
    {
        tmp=str[i];
        str[i]=str[k];
        str[k]=tmp;
        k--;
    }
    for(i=0;str[i]!='\0';++i)
    putchar(str[i]);
    return 0;
}
```

| Name | Value |
| :--- | :--- |
| i | 0 |
| str | 0x0018FF2c |
| k | 2 |
| str[i] | 111 'o' |
| str[k] | 108 'l' |

# Figure 7.84: Process tracing 5.

As debugging was done, Mr. Brown added captions to the screenshots of the debugging process and sent them back to the student. When reviewing them later, he noticed that there was a typo in the file name and multiple screenshots were affected. He really hoped the compiler could do a spell check, but that would be another story.

# 7.6.3 Example of using the call stack

We mentioned in Section 7.4.4 that the execution path of a program is automatically recorded in a stack. Doing so enables us to quickly locate the function in which errors occur by inspecting the top of the stack upon a program crash. In particular, this stack refers to the Call Stack in IDE, which we can see in Debug windows as shown in Figure 7.86.
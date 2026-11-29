# ## realloc

Sometimes you may want to change the size of a block of allocated memory. To do that you can use realloc(). For example, I have allocated enough memory to hold the string "hello". That's six bytes, as calculated by sizeof: the 5 visible characters plus the null character terminator:

```
```c
char *s;
int i;

i = sizeof("hello");
s = (char*)malloc(1);
strncpy(s, "hello", 1);
printf("s is %s\n", s);
```
```

But now I decide I want to display the longer string "hello world". What do I do? Just concatenate "world" onto the end of the existing string like this?

```
```c
strcat(s, " world");
```
```

No! If I do that I am heading towards disaster.
My program will, at best, malfunction (it will display 'junk' characters) and, at worst, it may even crash.
This is the error message that Microsoft C shows when I try to debug this program:

![](bbox=[0.107, 0.55, 0.596, 0.688])

That's because I have only allocated enough memory for the string "hello". But I've tried to copy a larger string into that memory. And, quite simply, insufficient memory has been set aside to hold this larger string. That won't work. I have to allocate memory first.
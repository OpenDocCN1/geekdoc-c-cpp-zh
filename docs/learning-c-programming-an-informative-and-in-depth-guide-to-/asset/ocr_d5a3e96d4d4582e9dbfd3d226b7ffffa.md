symbols differently. When linking C++ and C code, a frequent approach is to use the extern "C" keyword.

# 9.5: Define Block scope of variables:

A block is a collection of statements in computer programming surrounded by the left and right guards, respectively. The C block, a frame that may have other blocks inside it, is where blocks may be nested. If you define a variable in a block, it is available inside the block and any inner sections of that component, but it is not usable outside the block itself.

```
#Includestdio.h #is a header file
int main ()
{
integers a = 10 and b = 20;
printf("a = percent d, b = percent dn", a, b);
integer b is equal to 30;
printf("a = percent d, b = percent dn", a, b); printf("a = percent d, b = percent dn", a, b);
printf("a = percent d, b = percent dn", a, b); printf("a = percent d, b = percent dn", a, b);
}
```

Variables a and b are defined and initialized with the values 10 and 20, respectively, at line number 5. Later on, a nested block

is formed that prints the values of the variables. Because this is an inner block, elements a and b are available. The variable b is defined and initialized with the quantity 30 at the beginning of line 9. As a result, the outer variable 'a' will be increased by one, making a=10+1=11. However, the next line, b++, raises the internal variable b by one, making b = 30+1=31. The printf function is used to show these data. Later in the program, the constant inner b is likewise
In this case the actual variable x is not changed, because we pass argument by value, hence a copy of x is passed, which is changed, and that copied value is destroyed as the function ends (goes out of scope). So the variable x inside main() still has a value 10.

But we can change this program to modify the original x, by making the function **calc()** return a value, and storing that value in x.

```
```c
int calc(int x);

int main()
{
    int x = 10;
    x = calc(x);
    printf("%d", x);
}

int calc(int x)
{
    x = x + 10 ;
    return x;
}
```
```

Output : 20

# ## Call by Reference

In this we pass the address of the variable as arguments. In this case the formal parameter can be taken as a reference or a pointer, in both the case they will change the values of the original variable.

```
```c
void calc(int *p);

int main()
{
    int x = 10;
```
```
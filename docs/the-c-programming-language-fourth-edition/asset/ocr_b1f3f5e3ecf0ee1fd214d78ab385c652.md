Overloading relies on a relatively complicated set of rules, and occasionally
a programmer will be surprised which function is called. So, why bother?
Consider the alternative to overloading.

Often, we need similar operations performed on objects of several types.
Without overloading, we must define several functions with different
names:

# 328 Functions

Chapter

12

```
void print_int(int);
void print_char(char);
void print_string(const char*); // C-style string
void g(int i, char c, const char* p, double d)
{
print_int(i); // OK
print_char(c); // OK
print_string(p); // OK
print_int(c); // OK? calls print_int(int(c)), prints a number
print_char(i); // OK? calls print_char(char(i)), narrowing
print_string(i); // error
print_int(d); // OK? calls print_int(int(d)), narrowing
}
```
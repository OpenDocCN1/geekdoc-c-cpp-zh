```
ex_constants::format_no_copy); Now we get:
{x,1}
{y,2,22}
{zaq,34567}
```

Submatches do not have to be output in order:

```
void test2()
{
string input {"x 1 y 2 z 3"};
regex pat {(\w)s(\d+)}; // word space number
string format {"$2: $1\n"};
ptg10564057
cout <<< regex_replace(input,pat,format,reg
ex_constants::format_no_copy);
}
```

Now we get:

+   1: x
+   22: y2
+   34567: zeq

# 37.4 Regular Expression

# Iterators
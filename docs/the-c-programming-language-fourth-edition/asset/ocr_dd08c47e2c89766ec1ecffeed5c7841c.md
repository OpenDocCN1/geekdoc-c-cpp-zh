ptg10564057

```
#define PI 3.141593
#define BEGIN {
#define END }
```

Here are some dangerous macros:

```
#define SQUARE(a) a*a
#define INCR__xx (xx)++
```

To see why they are dangerous, try expanding this:

```
int xx = 0;
// global counter
void f(int xx)
{
int y = SQUARE(xx+2);
// y=xx+2*xx+2; that is, y=xx+(2*xx)+2
INCR__xx; // increments argument xx (not the global xx)
}
```

# 338 Functions

# Chapter

# 12

If you must use a macro, use the scope resolution operator, ::, when referring to global names (§6.3.4) and enclose occurrences of a macro
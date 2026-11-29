If we really wanted to, we could check **printf()** format directives, such as %s. For example: `template<typename T, typename ... Args>// variadic template argument list: one or more arguments void printf(const char* s, T value, Args... args)`

```
// function argument list: two or more arguments
{
ptg10564057
while (s && *s) {
if (*s=='%0') {
// a for mat specifier or %%%
switch (*++s) {
case '%':
// not for mat specifier
break;
case 's':
if (!Is_C_style_string<T>() && !Is_string<T>())
throw runtime_error("Bad printf() format");
break;
case 'd':
if (!Is_integral<T>() throw runtime_error("Bad printf() format");
break;
case 'g':
```
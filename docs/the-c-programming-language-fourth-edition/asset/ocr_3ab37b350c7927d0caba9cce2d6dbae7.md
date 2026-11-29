the terminating zero. Thus, we read the string twice: once to find its length and once to copy it. So we try this instead:

```
int i;
for (i = 0; q[i]!=0 ; i++)
p[i] = q[i];
p[i] = 0;
// terminating zero
```

The variable i used for indexing can be eliminated because p and q are pointers: while (*q != 0) {

```
*p = *q;
p++; // point to next character
q++; // point to next character
}
*p = 0;
// terminating zero
```

Because the post-increment operation allows us first to use the value and then to increment it, we can rewrite the loop like this:

# Section 11.1.4

# Increment and Decrement

```
while (*q != 0) {
```
+   break statement causes enclosing loop or switch to be terminated immediately

+   example:

```
// Read integers from standard input until an
// error or end-of-file is encountered or a
// negative integer is read.
int x;
while (std::cin >> x) {
if (x < 0) {
break;
}
std::cout << x << '\n';
}
```
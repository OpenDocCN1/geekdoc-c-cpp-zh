```
{
try {
// ...
}
catch (std::ios_base::failure) {
// ... handle any iostream error (§30.4.1.1) ...
}
catch (std::exception& e) {
// ... handle any standard-library exception (§30.4.1.1) ...
}
catch (...) {
ptg10564057
// ... handle any other exception (§13.5.2.2) ...
}
}
```

The compiler knows the class hierarchy, so it can warn about many logical mistakes. For example: void g()

```
{
try {
// ...
}
```
```
int main()
try {
// ...
}
catch (My_error& me) {
// a My_error happened
// we can use me.interesting_value and me.what()
}
catch (runtime_error& re) {
// a runtime_error happened
// we can use re.what()
ptg10564057
}
catch (exception& e) {
// some standard-libr y exception happened
// we can use e.what()
}
catch (...) {
// Some unmentioned exception happened
// we can do local cleanup
}
```
```
template<class T> void f(T);        // declaration
void g() {
  f("Annemarie");                   // call of f<const char*>
}
```

6 The call of f is well-formed even if the template f is only declared and not defined at the point of the call. The program will be ill-formed unless a specialization for f<const char*>, either implicitly or explicitly generated, is present in some translation unit. — end example]
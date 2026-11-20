```
```cpp
// OK: pointee is const
int string_length(const char* s) {
    int n = 0;
    while (*s++ != '\0') {++n;}
    return n;
}

int main() {
    char buf[] = "Goodbye";
    const char* const m1 = "Hello";
    char* const m2 = &buf[0];
    int n1 = string_length(m1);
    // must copy argument m1 to parameter s:
    //     const char* s = m1;
    // convert from const char* const to const char*
    // OK: constness of pointee unchanged
    int n2 = string_length(m2);
    // must copy argument m2 to parameter s:
    //     const char* s = m2;
    // convert from char* const to const char*
    // OK: can add const to pointee
}
```
```
+   - if object being passed to function is *expensive to copy* (e.g., a very large data type), always faster to pass by reference

+   - if function needs to *change value of object in caller*, must pass by reference

+   - example:

```
void increment0(int x) {
    ++x; // Increment x by one.
}
```

```
void increment(int& x) {
    ++x; // Increment x by one.
}
```

```
void func() {
    int i = 0;
    increment0(i); // i is passed by value
    // i still equals 0 (i was not incremented)
    increment(i); // i is passed by reference
    // i equals 1 (i was incremented)
}
```
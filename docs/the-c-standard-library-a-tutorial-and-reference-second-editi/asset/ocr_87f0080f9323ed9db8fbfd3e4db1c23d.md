```
```cpp
// while the standard input stream is OK
while (std::cin) {
  ...
}
```
```

For the Boolean condition in a control structure, the type does not need a direct conversion to bool. Instead, a unique conversion to an integral type, such as int or char, or to a pointer type is sufficient. The conversion to bool is often used to read objects and test for success in the same expression:

```
```cpp
if (std::cin >> x) {
  // reading x was successful
  ...
}
```
```

As discussed earlier, the following expression returns cin:

```
```cpp
std::cin >> x
```
```

So, after x is read, the statement is

```
```cpp
if (std::cin) {
  ...
}
```
```

Because cin is being used in the context of a condition, its operator void* is called, which returns whether the stream has run into an error.

A typical application of this technique is a loop that reads and processes objects:

```
```cpp
// as long as obj can be read
while (std::cin >> obj) {
  // process (obj) in this case, simply output it
  std::cout << obj << std::endl;
}
```
```

This is C's classic filter pattern for C++ objects. The loop is terminated if the failbit or badbit is set. This happens when an error occurred or at end-of-file (the attempt to read at end-of-file results in setting eofbit and failbit; see Section 15.4.1, page 758). By default, operator >> skips leading whitespaces. This is normally exactly what is desired. However, if you use of type char, whitespace is normally considered to be significant. In this case, you can use the put() and get() member functions (see Section 15.5.3, page 772) or, even better, an istreambuf_iterator (see Section 15.13.2, page 831) to implement an I/O filter.

With operator !, the inverse test can be performed. The operator is defined to return whether a stream has run into an error, that is, the operator returns true if failbit or badbit is set. The operator can be used like this:

```
```cpp
if (!std::cin) {
  // the stream cin is not OK
  ...
}
```
```

Like the implicit conversion to a Boolean value, this operator is often used to test for success in the same expression in which an object was read:
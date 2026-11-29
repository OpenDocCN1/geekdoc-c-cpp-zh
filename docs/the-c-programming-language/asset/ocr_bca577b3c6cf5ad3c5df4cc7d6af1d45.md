```
```cpp
void use_file(const char* fn) // naive code
{
    FILE* f = fopen(fn,"r");

    // ... use f ...

    fclose(f);
}
```
```

This looks plausible until you realize that if something goes wrong after the call of fopen() and before the call of fclose(), an exception may cause use_file() to be exited without fclose() being called. Exactly the same problem can occur in languages that do not support exception handling. For example, the standard C library function longjmp() can cause the same problem. Even an ordinary return-statement could exit use_file() without closing f. Even an ordinary return-statement could exit use_file() without closing f. A first attempt to make use_file() fault-tolerant looks like this:

```
```cpp
void use_file(const char* fn) // clumsy code
{
    FILE* f = fopen(fn,"r");
    try {
        // ... use f ...
    }
    catch (...) { // catch every possible exception
        fclose(f);
        throw;
    }
    fclose(f);
}
```
```

The code using the file is enclosed in a try-block that catches every exception, closes the file, and rethrows the exception.

The problem with this solution is that it is verbose, tedious, and potentially expensive. Worse still, such code becomes significantly more complex when several resources must be acquired and released. Fortunately, there is a more elegant solution. The general form of the problem looks like this:

```
```cpp
void acquire()
{
    // acquire resource 1
    // ...
    // acquire resource n
    // ... use resources ...
    // release resource n
    // ...
    // release resource 1
}
```
```

It is typically important that resources are released in the reverse order of their acquisition. This
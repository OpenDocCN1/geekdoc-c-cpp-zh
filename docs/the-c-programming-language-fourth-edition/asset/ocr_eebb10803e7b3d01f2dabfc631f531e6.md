```
{
try {
Vector v(-27);
}
catch (std::length_error) {
// handle negative size
}
catch (std::bad_alloc) {
// handle memory exhaustion
}
}
```

You can define your own classes to be used as exceptions and have them carry arbitrary information from a point where an error is detected to a point where it can be handled (§13.5).

Often, a function has no way of completing its assigned task after an exception is thrown.

Then, “handling” an exception simply means doing some minimal local cleanup and rethrowing the exception (§13.5.2.1).

# Section 2.4.3.2

# Invariants
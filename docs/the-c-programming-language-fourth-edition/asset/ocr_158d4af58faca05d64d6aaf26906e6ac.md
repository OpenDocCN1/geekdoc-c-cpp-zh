```
void g3()
{
f(int{}); // default int value
f(complex<double>{}); // default complex value
// ...
}
```

The value of an explicit use of the constructor for a built-in type is 0 converted to that type (§6.3.5).

Thus, int{} is another way of writing 0. For a user-defined type T, T{} is defined by the default constructor (§3.2.1.1, §17.6), if any, otherwise by default construction, MT{}, of each member.

Explicitly constructed unnamed objects are temporary objects, and (unless bound to a reference) their lifetime is limited to the full expression in which they are used (§6.4.2). In this, they differ from unnamed objects created using new (§11.2).

# 11.5.2 Named Casts

Some type conversions are not well behaved or easy to type check; they are not simple constructuions of values from a well-defined set of argument values. For example: IO_device* d1 = reinterpret_cast<IO_device*> (0Xff00); // device at 0Xff00

There is no way a compiler can know whether the integer 0Xff00 is a valid address (of an I/O device register). Consequently, the correctness of the conversions is completely in the hands of the programmer. Explicit type conversion, often called casting, is occasionally essential. However, traditionally it is seriously overused and a major source of errors.

Another classical example of the need for explicit type conversion is dealing with “raw memory,” that is, memory that holds or will hold objects
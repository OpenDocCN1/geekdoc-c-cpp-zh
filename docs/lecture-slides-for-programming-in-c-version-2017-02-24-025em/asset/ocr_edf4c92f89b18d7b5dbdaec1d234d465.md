stream inserters write data to output stream

overload **operator<<**

have general form

std::ostream& **operator<<**(std::ostream&, T) where type T is typically const lvalue reference type

example:

```
std::ostream& **operator<<**(std::ostream& outStream,
                         **const** Complex& a)
{
    outStream << a.real() << ' ' << a.imag();
    **return** outStream;
}
```

inserter and extractor should use *compatible formats* (i.e., what is written by inserter should be readable by extractor)
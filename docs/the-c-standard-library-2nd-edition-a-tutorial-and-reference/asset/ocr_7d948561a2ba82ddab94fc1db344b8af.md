These flags are maintained by the class basic_ios and are thus present in all objects of type basic_istream or basic_ostream. However, the stream buffers don't have state flags. One stream buffer can be shared by multiple stream objects, so the flags represent only the state of the stream as found in the last operation. Even this is the case only if goodbit was set prior to this operation. Otherwise, the flags may have been set by an earlier operation.

# 15.4.2 Member Functions Accessing the State of Streams

The current state of the flags can be determined by the member functions, as presented in Table 15.4.

| Member Function | Meaning |
|---|---|
| good() | Returns true if the stream is OK (goodbit is "set") |
| eof() | Returns true if end-of-file was hit (eofbit is set) |
| fail() | Returns true if an error has occurred (failbit or badbit is set) |
| bad() | Returns true if a fatal error has occurred (badbit is set) |
| rdstate() | Returns the currently set flags |
| clear() | Clears all flags |
| clear(state) | Clears all and sets state flags |
| setstate(state) | Sets additional state flags |

# Table 15.4. Member Functions for Stream States

The first four member functions in Table 15.4 determine certain states and return a Boolean value. Note that fail() returns whether failbit or badbit is set. Although this is done mainly for historical reasons, it also has the advantage that one test suffices to determine whether an error has occurred.

In addition, the state of the flags can be determined and modified with the more general member functions. When clear() is called without parameters, all error flags, including eofbit, are cleared (this is the origin of the name clear):

```
// clear all error flags (including eofbit):
strm.clear();
```

If a parameter is given to clear(), the state of the stream is adjusted to be the state given by the parameter; that is, the flags set in the parameter are set for the stream, and the other flags are cleared. The only exception is that the badbit is always set if there is no stream buffer, which is the case if rdbuf() == 0 (see Section 15.12.2, page 820, for details).

The following example checks whether failbit is set and clears it if necessary:

```
// check whether failbit is set
if (strm.rdstate() & std::ios::failbit) {
    std::cout << "failbit was set" << std::endl;
}
// clear only failbit
strm.clear (strm.rdstate() & ~std::ios::failbit);
}
```
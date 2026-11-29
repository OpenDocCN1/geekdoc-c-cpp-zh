```
// pass resulting C-string to foo() and return memory to buffer
char* s = buffer.str();
foo(s);
buffer.freeze(false);
```

A frozen char* stream can be restored to its normal state for additional manipulation. To do so, the member function freeze() has to be called with the argument false. With this operation, ownership of the character sequence is returned to the stream object. This is the only safe way to release the memory for the character sequence. The next example demonstrates this:

```
float x;
...
std::ostrstream buffer; // dynamic char* stream
```

```
// fill char* stream
buffer << "float x: " << x << std::ends;
```

```
// pass resulting C-string to foo()
// - freezes the char* stream
foo(buffer.str());
```

```
// unfreeze the char* stream
buffer.freeze(false);
```

```
// seek writing position to the beginning
buffer.seekp(0, ios::beg);
```

```
// refill char* stream
buffer << "once more float x: " << x << std::ends;
```

```
// pass resulting C-string to foo() again
// - freezes the char* stream
foo(buffer.str());
```

```
// return memory to buffer
buffer.freeze(false);
```

The problems related to freezing the stream are removed from the string stream classes, mainly because the strings are copied and because the string class takes care of the used memory.
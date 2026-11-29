```
```cpp
}
catch(My_error& err) {
// ... clear up My_error problems ...
try {
rethrow_if_nested(err); // re-throw the nested exception, if any
}
catch (Some_error& err2) {
// ... clear up Some_error problems ...
}
}
}
```
```

This assumes that we know that **some_error** might be nested with **My_error**.

An exception cannot propagate out of a **noexcept** function (§13.5.1.1).

# 30.4.1.3 terminate()

In **`<exception>`** , the standard library provides facilities for dealing with unexpected exceptions:
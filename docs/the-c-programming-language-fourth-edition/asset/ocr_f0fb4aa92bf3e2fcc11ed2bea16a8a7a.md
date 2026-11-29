```
// ...
```

```
};
```

# 878 Standard-Library Overview

# Chapter 30

# Exception Class system_error (§iso.19.5.6)

```
system_error se {ec,s};
```

se holds {ec,s}; ec is an error_code; s is a string or a C-style string intended as part of an error message

```
system_error se {ec};
```

se holds {ec}; ec is an error_code

```
system_error se {n,cat,s};
```

se holds {error_code{n,cat},s}; cat is an error_category y and n is an int representing an error in cat; s is a string or a C-style string intended as part of an error message

```
system_error se {n,cat};
```

se holds error_code{n,cat}; cat is an error_category y and n is an int representing an error in cat

```
ec=se.code()
```

ec is a reference to se's error_code; noexcept

```
p=se.what()
```
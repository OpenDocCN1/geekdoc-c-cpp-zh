```
if (x == Warning::red) { /* ... */ }
// error : x is not a Warn ing
if (x == Traffic_light::red) { /* ... */ }
// OK
}
```

Note that the enumerators present in both enums do not clash because each is in the scope of its own enum class.

An enumeration is represented by some integer type and each enumerator by some integer value. We call the type used to represent an enumeration its underlying type. The underlying type must be one of the signed or unsigned integer types (§6.2.4); the default is int. We could be explicit about that:

```
enum class Warning : int { green, yellow, orang e, red }; // sizeof(Warn ing)==sizeof(int) If we considered that too wasteful of space, we could instead use a char: enum class Warning : char { green, yellow, orang e, red };
```

```
// sizeof(Warn ing)==1
```

By default, enumerator values are assigned increasing from 0. Here, we get: ptg10564057

```
static_cast<int>(Warning::green)==0
static_cast<int>(Warning::yellow)==1
static_cast<int>(Warning::orang e)==2
static_cast<int>(Warning::red)==3
```

Declaring a variable Warning instead of plain int can give both the user and the compiler a hint as to the intended use. For example:
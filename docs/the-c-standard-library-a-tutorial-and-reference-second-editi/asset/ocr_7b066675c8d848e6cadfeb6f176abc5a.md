| Operation | Effect |
|---|---|
| `array<Elem, N>() c` | Default constructor; creates an array with default-initialized elements |
| `array<Elem, N>() c(c2)` | Copy constructor; creates a copy of another array of the same type (all elements are copied) |
| `array<Elem, N>() c = c2` | Copy constructor; creates a copy of another array of the same type (all elements are copied) |
| `array<Elem, N>() c(rv)` | Move constructor; creates a new array taking the contents of the value `rv` (since C++11) |
| `array<Elem, N>() c = rv` | Move constructor; creates a new array, taking the contents of the value `rv` (since C++11) |
| `array<Elem, N>() c = initlist` | Creates an array initialized with the elements of the initializer list |

Table 7.4. Constructors of Class array<>

# Nonmodifying Operations

Table 7.5 lists all nonmodifying operations of arrays. See the additional remarks in Section 7.1.2, page 254.

| Operation | Effect |
|---|---|
| `c.empty()` | Returns whether the container is empty (equivalent to `size()==0` but might be faster) |
| `c.size()` | Returns the current number of elements |
| `c.max_size()` | Returns the maximum number of elements possible |
| `c1 == c2` | Returns whether `c1` is equal to `c2` (calls `==` for the elements) |
| `c1 != c2` | Returns whether `c1` is not equal to `c2` (equivalent to `!(c1==c2)`) |
| `c1 < c2` | Returns whether `c1` is less than `c2` |
| `c1 > c2` | Returns whether `c1` is greater than `c2` (equivalent to `c2<c1`) |
| `c1 <= c2` | Returns whether `c1` is less than or equal to `c2` (equivalent to `!(c2<c1)`) |
| `c1 >= c2` | Returns whether `c1` is greater than or equal to `c2` (equivalent to `!(c1<c2)`) |

Table 7.5. Nonmodifying Operations of Class array<>

# Assignments

Table 7.6 lists the ways to assign new values. Besides the assignment operator, you can use only fill() to assign a new value to each element, or swap() to swap values with another array. For operator= and swap(), both arrays have to have the same type, which means that both element type and size have to be the same.
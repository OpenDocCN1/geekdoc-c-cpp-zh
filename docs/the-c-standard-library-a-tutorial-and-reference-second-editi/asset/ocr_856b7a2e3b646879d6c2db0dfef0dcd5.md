```
    }
};
```

... // other members are meaningless for the general template

```
}
```

This general template of the numeric limits says that no numeric limits are available for type T.
This is done by setting the member is_specialized to false.

+   * Specializations of the template define the numeric limits for each numeric type as follows:
+   namespace std {
+       // numeric limits for int
+       // - implementation defined
+       template<> class numeric_limits<int> {
+       public:
+           // yes, a specialization for numeric limits of int does exist
+           static constexpr bool is_specialized = true;
+   
+           static constexpr int min() noexcept {
+               return -2147483648;
+           }
+   
+           static constexpr int max() noexcept {
+               return 2147483647;
+           }
+   
+           static constexpr int digits = 31;
+           ...

Here, is_specialized is set to true, and all other members have the values of the numeric
limits for the particular type.

The general numeric_limits template and its standard specializations are provided in the header
file <limits>. The specializations are provided for any fundamental type that can represent numeric
values: bool, char, signed char, unsigned char, char16_t, char32_t, wchar_t, short,
unsigned short, int, unsigned int, long, unsigned long, long long, unsigned long
long, float, double, and long double. 20 They can be supplemented easily for user-defined
numeric types.

Tables 5.9 and 5.10 list all members of the class numeric_limits<> and their meanings. Applica-
bble corresponding C constants for these members, defined in <climits>, <limits.h>, <cfloat>,
and <float.h>, are also given.

20 The specializations for char16_t, char32_t, long long, and unsigned long long are provided since
C++11.
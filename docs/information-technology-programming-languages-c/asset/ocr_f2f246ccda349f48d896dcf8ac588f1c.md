```
```cpp
struct timespec;
struct tm;

clock_t clock();
double difftime(time_t time1, time_t time0);
time_t mktime(struct tm* timetpr);
time_t time(time_t* timer);
int timespec_get(timespec* ts, int base);
char* asctime(const struct tm* timetpr);
char* ctime(const time_t* timer);
char* ctime(const time_t* timer);
char* time* gmtime(const time_t* timer);
struct tm* localtime(const time_t* timer);
size_t strftime(char* s, size_t maxsize, const char* format, const struct tm* timetpr);
}
```
```

1 The contents of the header <ctime> are the same as the C standard library header <time.h>.

2 The functions asctime, ctime, gmtime, and localtime are not required to avoid data races (20.5.5.9).
See also: ISO C 7.27

# 23.18 Class type_index [type.index]

# 23.18.1 Header <typeindex> synopsis [type.index.synopsis]

```
```cpp
namespace std {
class type_index;
template <> struct hash<type_index>;
}
```
```

# 23.18.2 type_index overview [type.index.overview]

```
```cpp
namespace std {
class type_index {
public:
	type_index(const type_info& rhs) noexcept;

	bool operator==(const type_index& rhs) const noexcept;
	bool operator!=(const type_index& rhs) const noexcept;
	bool operator<(const type_index& rhs) const noexcept;
	bool operator>(const type_index& rhs) const noexcept;
	bool operator>=(const type_index& rhs) const noexcept;

	size_t hash_code() const noexcept;
	const char* name() const noexcept;

private:
	const type_info* target; // exposition only
	// Note that the use of a pointer here, rather than a reference,
	// means that the default copy/move constructor and assignment
	// operators will be provided and work as expected.
};
}
```
```

1 The class type_index provides a simple wrapper for type_info which can be used as an index type in associative containers (26.4) and in unordered associative containers (26.5).

223) strftime supports the C conversion specifiers C, D, e, F, G, g, h, R, r, T, t, U, V, and z, and the modifiers E and O.
# Explicitly-Specialized Class Template: is_void

```
template <class T>
struct is_void
{static constexpr bool value = false;};

template <>
struct is_void<void>
{static constexpr bool value = true;};

template <>
struct is_void<const void>
{static constexpr bool value = true;};

template <>
struct is_void<volatile void>
{static constexpr bool value = true;};

template <>
struct is_void<const volatile void>
{static constexpr bool value = true;};

static_assert(is_void<int>::value == false, "");
static_assert(is_void<double*>::value == false, "");
static_assert(is_void<void>::value == true, "");
static_assert(is_void<const void>::value == true, "");
static_assert(is_void<volatile void>::value == true , "");
static_assert(is_void<const volatile void>::value == true,
"");

int main() {}
```
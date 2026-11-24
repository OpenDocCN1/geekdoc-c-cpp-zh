```
uint32_t a = static_cast<uint32_t>(pi);  ① Does not do what we want
//uint32_t b = reinterpret_cast<uint32_t>(pi);  ② Does not compile
// Uses type-punning, can result in UB
uint32_t c = *reinterpret_cast<uint32_t*>(&pi);
union FloatOrInt {
    float f;
    uint32_t i;
};
FloatOrInt u(pi);
uint32_t d = u.i;  ③ A lot of code just for a simple cast
uint32_t f();
memcpy(&f, &pi, sizeof(f));  ④ Copying the value
```

They all look good at first glance. We start with the safest cast in our toolbox, `static_cast` in ①. What looks good doesn't do what we want here. The `static_cast` does a proper conversion from float to int, which in this case means that `a` contains the value 3 after the cast and not the floating-point representation of `pi`.

The next logical choice then is ②, where a `reinterpret_cast` is used to cast one value to another. However, this code doesn't even compile because using `reinterpret_cast` here is invalid.

This brings us to attempt ③, where we use `reinterpret_cast` on the pointer to `pi` and later dereference the result. The bad thing is that this approach seems to work. However, depending on the compiler and the compiler's optimization level, the result might not be what we desire. With this case, we look at type-punning, where we are aliasing a pointer of one type through a pointer of another type. The compiler could optimize this away, and we would end up with an unexpected result. Compilers do warn about this if the warning level is sufficient enough.

Yes, getting this task done in a reliable way is hard in C++. So let's look at approach ④, the one requiring the most code. We use a union that contains a `float` and `int` member. We then set the `float` member with `pi` and read back the `int` member.
```
Different bit pattern results in different type
static_assert(not std::is_same_v<A<+0.6 - 0.2>, A<0.4>>);

Different bit pattern results in different type
static_assert(not std::is_same_v<A<+0.0>, A<-0.0>>);

static_assert(+0.0 == -0.0); // IEEE 754 says they are equal

Same bit pattern
static_assert(std::is_same_v<A<0.1 + 0.1>, A<0.2>>);
```

At the top in 4, we declare a template type we use for our comparisons. In 6, we see the same example where 0.6 - 0.2 is not equal to 0.4. The static_assert, together with std::is_same applied to A, our template type, verifies this. The same applies to the negative and positive zero in 8. They have a different bit pattern and value. We are looking at something that may surprise some of you because the Institute of Electrical and Electronics Engineers (IEEE) standard defines -0.0 == +0.0, as we can see in 10. Lastly, in 13, we see that if two calculations yield the same value, they are considered identical with that bit pattern.

Keep this in mind when using floating-point types are NTTP.

# 9.3 Class types as non-type template parameters

Now that we can have class types as NTTPs, let's see what nice new things we can do with them. We need a literal type or, in our case, more appropriate, a literal class. A class is a literal class if it has

+   - a constexpr destructor. Since C++20, the implicit destructor is constexpr;
+   - at least one constexpr constructor that is not a copy or move constructor. A closure type or an aggregate, which doesn't have a constructor, is also possible;
+   - only non-volatile non-static data members and base classes, which are literal types.

We can fulfill these requirements with, for example, a class that contains a char array and has a constexpr constructor that initializes this array. Like this:
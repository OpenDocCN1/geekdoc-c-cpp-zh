quirement in a Concept? The answer is yes, but only if the function does not use a parameter created in a requires expression or if we play tricks. Sounds complicated, right? It is. Listing 1.16 provides an example.

```
// A helper function with a default parameter
constepr auto GetSize(const auto& t = {})
{
    return t.size(); // Call the size function of the container
}

// A concept which uses T.size
template<typename T, size_t N>
concept SizeCheck = (GetSize<T>() == N);

// A function that uses SizeCheck
void SendOnePing(const SizeCheck<1> auto& cont);
```

In 4 we see a constexpr function template or, more precisely, an abbreviated function template. It takes a single parameter and assumes that the type behind it is default constructible. In its body, GetSize calls t.size() 6. The default parameter is key here. But let's first see the full picture.

With SizeCheck in 8, we see a concept that uses GetSize and compares its return value to N. There, we see two interesting things. First, SizeCheck is a concept taking a type and a NTTP. The order is also important, as we will see later. In its requirements, SizeCheck calls GetSize, explicitly instantiating it with T, the type parameter of the concept. The result is compared to N, the NTTP of SizeCheck.

10 illustrates a sample usage. The function SendOnePing uses SizeCheck with 1 as NTTP to ensure that whatever container gets passed has a size of exactly 1. I hope that SendOnePing being an abbreviated function template is not the most interesting part here, but the way SizeCheck is called. The compiler is smart enough to deduce the type of the function's parameter and passes it as the first argument to the concept SizeCheck. The second argument is specified explicitly by us. Cool, right?

Listing 1.17 on page 38 shows that SendOnePing can be called with a std::array of int with a size of one. No other size is allowed by the concept.
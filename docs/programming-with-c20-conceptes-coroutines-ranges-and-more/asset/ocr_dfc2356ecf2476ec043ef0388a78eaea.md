```
A second lambda which is applied to the tuple values
[&](const auto&... _origins) {
    print(_origins..., std::forward<Ts>(args)...);
}
tup);
};
};
```

It works, but it is hard to explain the solution for a simple use-case. C++20 allows us to use the syntax I said is the natural one. Pack expansions in init-captures allow us absolutely perfect forwarding of parameters and captures in case of a lambda. No additional distracting elements are required. This makes lambdas fit even better in the language. We can use them like any other element.

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [..._origins = std::forward<Origins>(origins)](Ts&... args)
    {
        print(_origins..., std::forward<Ts>(args)...);
    };
}
```

We create a new pack in the lambda capture list and move or forward all arguments from the variadic function pack into the lambda. The only difference with the natural code I showed in Listing 7.21 is that we need to tell the compiler that _origins is a pack. To do that, we need to add the ellipsis before the init-capture, making it ..._origins. If you remember that init-captures are implicitly auto variables, you can think of this as writing auto ..._origins, which is consistent with how we use the ellipsis in other places.

```
auto steeringLogger = getNamedLogger("Steering"s);
steeringLogger("angle"s, 90);

auto brakeLogger = getNamedLogger("Brake"s, "Left"s, "Front"s);
```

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
brakeLogger("force", 40);
```

In Listing 7.21 on page 217, we see how we can getNamedLogger. With steeringLogger, we create a logger for the steering and use it below with additional arguments angle and 90. The second logger object is brakeLogger. Here we see multiple parameters passed to getNamedLogger during creation. After that, we can invoke brakeLogger with multiple arguments.

## 7.6 Restricting lambdas with Concepts

Concepts apply to lambdas as well as templates. We have seen that C++20 gives us lambdas with a template-head. Regarding Concepts this means that we have three places where a restriction can appear. A lambda with a template-head can restrict the template parameters by using a concept instead of either typename or class to declare a parameter. As with templates, the requires-clause can appear after the template-head, the same way as for a regular template. And last but not least, a lambda can have a trailing requires-clause.

How does this apply to getNamedLogger? For example, the arguments that are passed when constructing a logger, when getNamedLogger is called, are stored in the lambda. Things get interesting when we look at the life-time of the variables passed to getNamedLogger and getNamedLogger itself. The arguments we pass to getNamedLogger must have a longer life-time than getNamedLogger, otherwise we have UB. However, this only matters if the arguments are pointers or references, or if getNamedLogger stores the arguments as pointers or references.

The implementation of getNamedLogger stores the arguments as they are passed in. Pointers will be stored as pointers, and so on. To reduce the risk of UB due to pointers or references, we can disallow them as arguments to getNamedLogger. We can put this restriction at getNamedLogger itself or at the lambda. Here, we put it in the most narrow scope, the lambda itself. More specifically, we like to restrict Origins in the trailing requires-clause of the lambda. The type-trait to check is is_pointer. In this case, Origins is a pack, so we need to apply the check to each parameter in the pack. Therefore, we can use std::disjunction, a type-trait available since C++17. It performs a logical OR on all the arguments passed to it.

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [..._origins = std::forward<Origins>(origins)]
    <typename... Ts>(Ts &... args)
    // A Trailing requires with disjunction and is_pointer to limit Origins to no pointers
    requires(
    not std::disjunction_v<std::is_pointer<Origins>...>)
    {
    print(_origins..., std::forward<Ts>(args)...);
    };
}
```

Logging usually has to be fast, however, formatting floating-point number usually isn't. For this reason, let's limit getNamedLogger to accept only arguments which are not floating-point numbers. The difference is that this time the restriction must apply to the arguments passed to the lambda when it is invoked, namely to Ts. This time we also must put the restriction on the lambda, as the arguments to it are unknown at creation time. This still leaves us with two options. Let's not forget, it is C++ we are talking about. We can either constraint Ts with a type-constraint or use a requires-clause.

```
return [..._origins = std::forward<Origins>(origins)]
<typename... Ts>
// A Requires-clause with disjunction of is_floating_point to limit Ts
requires(not std::disjunction_v<
std::is_floating_point<Ts>...>) (
Ts&... args)
// B Trailing requires with disjunction and is_pointer to limit Origins to no pointers
requires(not std::disjunction_v<std::is_pointer<Origins>...>)
{
print(_origins..., std::forward<Ts>(args)...);
};
```

The alternative, using a type-constraint, is possible too. There is a concept floating_point available with the STL, which is nearly what we want. Sadly, we need a not_floating_point concept. Let's create one and call it NotFloatingPoint. We can use the concept floating_point and negate it, or the is_floating_point we previously used in the requires-clause. However, this time using the concept is simpler. The concept applies to each parameter in the pack automatically, so we need not do ourselves and can drop std::disjunction.

```
template<typename T>
concept NotFloatingPoint = not std::is_floating_point_v<T>;
```

All that is left to do once we have the NotFloatingPoint concept is to replace typename in the lambda template-head with the concept, and we are done.

```
return [..._origins = std::forward<Origins>(origins)]
// Type-constraint NotFloatingPoint to restrict all arguments not to be floats
<NotFloatingPoint... Ts>(Ts & ... args) requires(
not std::disjunction_v<std::is_pointer<Origins>...>)
{
print(_origins..., std::forward<Ts>(args)...);
};
```

As you can see, we can apply Concepts to lambdas as to a normal template. With them, we constrain the lambda, disallowing floating-point types and disallowing pointers as arguments as well. Thanks to Concepts, we do not need to commit to one single type or a base class.

C++20 makes lambdas even more powerful. Some restrictions were lifted, which makes lambdas appear more and more as first-class citizens. Captures were refined and Concepts integrate well with them. Table 7.1 on page 221 summarizes the possible captures and in which standard they were introduced.

## Table 7.1: Lambda Captures

| Capture | Description | 11 | 14 | 17 | 20 |
|---|---|---|---|---|---|
| `[]` | Empty lambda | ✓ | ✓ | ✓ | ✓ |
| `[foo]` | Copy foo | ✓ | ✓ | ✓ | ✓ |
| `[&foo]` | foo as reference | ✓ | ✓ | ✓ | ✓ |
| `[=]` | Copy all variables used in the lambda body | ✓ | ✓ | ✓ | ✓ |
| `[&]` | All variables used in the lambda body as references | ✓ | ✓ | ✓ | ✓ |
| `[this]` | Data and members of the surrounding class as references | ✓ | ✓ | ✓ | ✓ |
| `[*this]` | Data and members of the surrounding class as deep copy | | ✓ | ✓ | |
| `[=, *this]` | Copy all variables used in the lambda body, this as deep copy | | ✓ | ✓ | |
| `[&, this]` | Copy all variables used in the lambda body, this by reference | | | ✓ | |
| `[y = x]` | Create y as new variable initialized by x | ✓ | ✓ | ✓ | |
| `[&y = x]` | Create y as new reference variable initialized by x | ✓ | ✓ | ✓ | |
| `[...y = pack]` | Create y as new pack, initialized by a pack | | | | ✓ |

## Cliff notes

- C++20 makes lambdas blend into the language even more.
- Perfect forwarding of lambda arguments is clean, thanks to lambdas with template-head.
- With pack-expansions allowed in lambda init-captures, even capture packs can be perfectly forwarded.
- Lambdas interact with Concepts in the same manner as does every other element of C++.

```
return [... origins = std::forward<Origins>(origins)]
<typename... Ts>
Requires-conjunction with disjunction of is_floating_point to limit Ts
requires(not std::disjunction_v<
    std::is_floating_point<Ts>...>) (
Ts&&... args)
Trailing requires with disjunction and is_pointer to limit Origins to
no pointers
requires(not std::disjunction_v<std::is_pointer<Origins>...>)
{
    print(origins..., std::forward<Ts>(args)...);
};
```

The alternative, using a type-constraint, is possible too. There is a concept floating_point available with the STL, which is nearly what we want. Sadly, we need a not_floating_point concept. Let’s create one and call it NotFloatingPoint. We can use the concept floating_point and negate it or the is_floating_point we previously used in the requires-clause. However, this time using the concept is simpler. The concept applies to each parameter in the pack automatically. We need not do it ourselves and can drop std::disjunction.

```
template<typename T>
concept NotFloatingPoint = not std::is_floating_point_v<T>;
```

All that is left to do once we have the NotFloatingPoint concept is to replace typename in the lambda template-head with the concept, and we are done.

```
return [... origins = std::forward<Origins>(origins)]
Type-constraint NotFloatingPoint to restrict all parameters not to be floats
<NotFloatingPoint... Ts>(Ts &&... args) requires(
not std::disjunction_v<std::is_pointer<Origins>...>)
{
    print(origins..., std::forward<Ts>(args)...);
};
```
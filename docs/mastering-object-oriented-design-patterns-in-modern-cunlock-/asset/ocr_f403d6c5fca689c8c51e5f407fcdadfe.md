Another powerful meta-programming technique is the manipulation of variadic template parameter packs. Meta-functions operating on parameter packs can perform operations analogous to functional programming, like mapping and folding. An example is the creation of a meta-function that computes the logical conjunction (∧) over a series of boolean type traits:

```
template<typename... Traits>
struct Conjunction;
```

```
template<>
struct Conjunction<> : TrueType { };
```

```
template<typename Trait, typename... Traits>
struct Conjunction<Trait, Traits...> :
    std::conditional_t<Trait::value, Conjunction<Traits...>, FalseType> { };
```

```
static_assert(Conjunction<std::is_integral<short>, std::is_signed<short>>::va
lue);
static_assert(!Conjunction<std::is_integral<short>, std::is_floating_point<sh
ort>::value);
```

In this example, Conjunction recursively evaluates a series of boolean constants. The recursion terminates with an empty parameter pack yielding TrueType. This pattern is generalizable; similar constructs can be defined for disjunction or even more complex predicates.

Type transformations are another focal point of meta-functions. One often needs to map one type to another based on specific transformations. A canonical case is reintroducing cv-qualifiers and reference semantics after certain computations have been performed on a type. Consider a meta-function that reattaches the constness of one type to another:

```
template<typename Source, typename Target>
struct ReapplyConst {
    using type = Target;
};
```

```
template<typename Source, typename Target>
struct ReapplyConst<const Source, Target> {
    using type = const Target;
};
```

```
static_assert(std::is_same_v<ReapplyConst<const int, double>::type, const dou
```

~optional() = default;

There is more. This solution now is easily extendable by another destructor. By now, optional handles classes with Release but which are trivially wrong. Such a class results in calling the defaulted destructor, but then Release is never called. Think about the long requires-clause we would have to write with the type-trait version from the beginning. We would need to say that this fourth destructor is only for trivially destructible types that have a Release method. Certainly doable, but this approach starts blowing up. With the concept version we have so far, we can simply add a new destructor that has the HasRelease<T> constraint, and we are done.

```
  Only if not trivially destructible
~optional() requires NotTriviallyDestructible<T>;

  If not trivially destructible and has Release method
~optional() requires NotTriviallyDestructible<T> and
     HasRelease<T>;

  Trivial and has Release method
~optional() requires HasRelease<T>

{
     if(has_value) { value.as()->Release(); }
}

~optional() = default;
```

To summarize, prefer named concepts over ad hoc constraints or type-traits. This specifically is true for more complex concept-based overloading of methods if you want to benefit from concept subsumption.

## 1.13.1 Subsumption rule details

With the rules so far, we are good to go. Nevertheless, from time to time we need to know more details. Subsumption rules of concepts can get very complex. Before, we concluded to prefer named concepts over, well, everything else in a requires-clause. Now, let's dig into more details. Consider the AreSame concept we developed before for the variadic add example. This time we simplify the concept to IsSame, comparing only two types.

For the purpose of illustration, we create another concept AlwaysTrue, which has its value set to true. The only purpose of this concept is to have a second, different concept to IsSame. We re-use the add function from before and limit it to two template arguments. We use this function and create two methods. Both are called add, with identical arguments and template-head. Only one is more constrained than the other, due to the AlwaysTrue concept, while before having the IsSame concept as well.

```
template<typename V, typename W>
concept IsSame = std::is_same_v<V, W>;

template<typename T>
concept AlwaysTrue = true;

template<typename T, typename U>
requires IsSame<T, U>
auto add(const T& t, const U& u)
{
    return t + u;
}

template<typename T, typename U>
requires IsSame<T, U> and AlwaysTrue<T>
auto add(const T& t, const U& u)
{
    return t + u;
}
```

This code is then invoked with two variables a and b, both of type int. The values themselves do not matter at this point. The focus is on subsumption, which is about types, and not values.

```
int a = 1;
int b = 2;
```

```
const auto res = add(a, b);
```

The code as shown compiles and produces the correct result so far. The second add function is selected because this one is the more constrained one. So far, this is the same as we saw with the multiple destructors of optional before. How about swapping T and U for the first add functions IsSame constraint? IsSame still yields true, as all arguments are of type int. Both functions use only concepts, so can possibly go wrong?

```
template<typename T, typename U>
// The arguments are swapped T, U vs U, T
requires IsSame<U, T>
auto add(const T& t, const U& u)
{
    return t + u;
}

template<typename T, typename U>
// The arguments remain unchanged
requires IsSame<T, U> && AlwaysTrue<T>
auto add(const T& t, const U& u)
{
    return t + u;
}
```

Well, if you try this and your code looks like the one in Listing 1.36, where the first add has swapped arguments for IsSame 1 and the second remains untouched 2, our friend the compiler tells us the following:

```
error: call to 'add' is ambiguous
const auto res = add(a, b);
~~~~^~~
note: candidate function [with T = int, U = int]
auto add(const T& t, const U& u)
^
```

```
IsSame<U, T>                          IsSame<U, T> => AlwaysTrue<T>
IsSame<U, T>                          IsSame<T, U>
|-> is_same_v<U, T>                   |-> is_same_v<T, U>
      ^                                   ^
      |                                   |
is_same_v<U, T> != is_same_v<T, U>
```

Figure 1.5: Two is_same_v differ in their argument order, and with that, are considered different by the compiler.

```
note: candidate function [with T = int, U = int]
auto add(const T& t, const U& u)
^
1 error generated.
```

Interesting, now the call to add is ambiguous. That implies that after this little argument swap, the compiler can no longer detect which of the two add functions is more constrained. That is probably a bit unexpected. Let's get an understanding of how the compiler approaches this.

The compiler sees the template arguments in this case as the textual values we use, not the types after or during instantiation. With that, we have IsSame<U, T> vs. IsSame<T, U>. To evaluate whether both concepts are the same, the compiler looks into their definition, which is is_same_v<U, T> and is_same_v<T, U>. Once again, the textual names are kept, no types are involved. So far, IsSame is seen as different by the compiler. A deep look into the concept definition reveals the trait is_same_v. This is once again treated with the textual names leading to two different is_same_v components in the eyes of the compiler. They are not the same, so they are not the same concept, and with that, the compiler cannot treat IsSame from both add functions as the same and use AlwaysTrue for finding the most constrained function. This little textual change lets the compiler think the two concepts are different. The compiler looks at ambiguity here. Figure 1.5 shows a more visual explanation.

To make multi-parameter concepts work regardless of the argument order, we need to add a concept that does that swapping. In this case, IsSameHelper, which calls std::is_same_v as before. The difference is that IsSame makes two calls to IsSameHelper, one with the argument order <V, W> and another with <W, V>.

![](img/803936c2944ddb5f3b4ce388d7d44814_54_0.png)

Figure 1.6: IsSame concept with a helper to make swapped arguments work.

```
template<typename V, typename W>
concept IsSameHelper = std::is_same_v<V, W>;

template<typename V, typename W>
concept IsSame = IsSameHelper<V, W> and IsSameHelper<W, V>;
```

By introducing this helper, we add the argument swapping in IsSame with the help of IsSameHelper. The latter one is a concept. Remember that only concepts can take part in subsumption. We also call IsSameHelper in IsSame with both forms. With that, the compiler can eliminate IsSame as before. This elimination leaves the second add function with AlwaysTrue. This function is now the most constrained one and subsumes the add definition without AlwaysTrue. No ambiguities any more.

We conclude here that using an indirection helper concept to make swapped arguments yields the same result for multi-parameter concepts.

## 1.13.2 One more thing, never say not

In the last part, we learned that the compiler treats concepts during subsumption evaluation differently from usual. Subsumption evaluation is more textual-driven. There is another part to consider, this time when applying concepts.

Let's assume we'd like an add function that has the requirement opposite of what we had before. The two arguments must not be of the same type. Modifying the last example is easy. We change IsSame<T, U> into not IsSame<T, U>. Doing this is indeed simple, but only to create a compile error again. The message is more or less the same as before, except that this time we use int and double as arguments to add. What I described is shown in the code below.

```
template<typename T, typename U>
// Inverting IsSame with not
requires(not IsSame<T, U>) auto add(const T& t, const U& u)
{
    return t + u;
}
template<typename T, typename U>
// Inverting IsSame with not
requires((not IsSame<T, U>) and AlwaysTrue<T>) auto add(
    const T& t,
    const U& u)
{
    return t + u;
}
```

For completeness, here is the add and the arguments it is invoked with:

```
int a = 1;
double b = 2;

// Call to add is again ambiguous
// const auto res = add(a, b);
```

With the code as shown in Listing 1.40 and the arguments applied to it, we get the following error message from the compiler:

```
error: call to 'add' is ambiguous
const auto res = add(a, b);
^~~
note: candidate function [with T = int, U = double]
auto add(const T& t, const U& u)
^
```

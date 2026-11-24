

```
}
Next, sort street_no ascending
return rhs.street_no <=> street_no;
}
The default should be good enough here
bool operator==(const Address&) const = default;
};
```

Thanks to the availability of the spaceship operator in the STL containers, we can invoke them for `std::string` A. By combining it with C++17 if-with-init, we can declare the comparison result in the head of the `if` head and directly use it as the `if`-condition. In case the result is not equal, we have our ordering and return the former obtained value comp.

After we've done this for the two `std::string` members, we can sort the street name in ascending instead of descending order. As B shows, this is achieved by swapping the arguments to `<=>`. You can further see that the spaceship operator is also defined for built-in types.

This is one case where it is okay to default `operator==` C, as it does not depend on the order criteria we changed.

## 6.9 Spaceship-operation interaction with existing code

Suppose you have a legacy struct from pre-C++20 times. It consists of some members and the equality and less-than operators. Such a struct may look like this:

```
struct Legacy {
int a;
These define a weak order
bool operator==(const Legacy&) const;
bool operator<(const Legacy&) const;
};
```

The two operators ① define a weak order. However, as it was written before C++20, it doesn't have a spaceship operator. Which, at times, was totally fine. Now, if we have to write a new class ShinyCpp20Class, which has a field of type Legacy. It should be ordering comparable, preferably by using the spaceship operator. The question is, how do we do that? What is the most efficient and painless way to write it? We can implement a spaceship operator who does the three-way comparison for each of the struct's fields. This is writing boilerplate code. Thanks to a last-minute update to the standard, we can just default the spaceship operator:

```
class ShinyCpp20Class {
Legacy mA;
Legacy mB;

public:
ShinyCpp20Class(int a, int b);

std::weak_ordering ①
operator<=>(const ShinyCpp20Class&) const = default;
};
```

The only special thing is that we must be specific about the return type of operator<=>. We cannot just say auto. ① shows that in this case we apply weak_ordering as the return type. This is what Legacy allows us. This allows us to incorporate pre-C++20 code into new code and apply the spaceship operator there.

### A word about upgrading to C++20

When we say consistent comparisons, we mean it. This is a marvelous thing. Consistent comparisons make the language stronger and reduce the places where we can make mistakes. C++20 does clean up some bad code we could have written before C++20, sadly leading to some interesting situations. Have a look at the following code:

```
struct A {
    bool operator==(B&) const { return true; } ①
};

struct B {
    bool operator==(const A&) const { return false; } ②
};
```

The piece of code in Listing 6.19 is questionable, not because of the silly return of true and false. Have a look at the parameter signatures ① takes a non-const parameter, which is quite questionable. On the other hand, ② looks like a signature as it ought to be. Despite the missing const on ③, this code works just fine as long as it is not invoked with a const object of type B. What are the odds for that? The code stops compiling if there is a const ④ object. Assuming that it compiled in C++17, it implies that it worked correctly in C++17, missing const or not. Remember that in C++20, we have consistent comparisons? They are consistent even without the spaceship operator. Why? Because the equality operators allow the compiler to reverse the arguments. When it does this with the code in Listing 6.19, ⑤ becomes the better match in the overload set because it does not have the const. Using ⑥ requires an internal const-cast of the compiler for object A. These additional actions make ⑦ the better match, as now is required. Now, the code has worked in C++17, but for the wrong reasons. There are more corner-case examples like this. All of them reveal inconsistencies. The compiler will point out all these inconsistencies by upgrading your code to C++20. The assumption is that such things happen only very, very rarely.

## Cliff notes

- Consistent comparisons are a valuable feature that can take a lot of boilerplate code from our plate. At the same time, it ensures that our comparisons are heterogeneous and with that consistent.
- The compiler may reverse every comparison of the form a.operator@(b): the compiler may change it to b.operator@(a), if this is the best match.
- For that reason, you no longer need the friend-trick. Just declare your comparison operators as member functions.
- The compiler also performs rewrites where a.operator != (b) can be rewritten to !a.operator == (b).
- We can =default all comparison operators who take the class itself as an argument.
- constexpr can be added or removed when using =default.
- Remember that =default performs a member-wise comparison. This is the same meaning for the comparison operators as for the special member functions like the copy constructor.
- Member-wise comparison goes through all members in declaration order from top to bottom.
- When defaulting comparison operators, prefer the primary operators. This is all you need since they provide the full complement of all comparisons, and the compiler can rewrite them.
- When you default operator<=>, you automatically also get the equality comparison operators. However, if you provide your own operator<=> implementation, also provide your own operator== version. Refrain from defaulting operator== in this case, as it still defaults to member-wise comparison.
- You need to include the <compare> header to get the new std-types.
- Invoke <=> when you ask for comparison, use == when you ask for equality.

## Chapter 7

## Lambdas in C++20: New features

Since lambdas were first introduced into C++ with C++11, they have improved with every successive standard since then. C++20 is no exception. There are several changes therein to make lambdas even more powerful.

### 7.1 [=, this] as a lambda capture

One of the brilliant things about lambdas is that a lambda can capture values from the surrounding context. Lambdas are handy helpers whenever we need to create a new type with only a subset of values and a specific action. The correct and/or best capture way is a complex topic. Some of you prefer to list each variable used inside of the lambda and its capture form explicitly. This ensures that the lambda captures only intended variables. As soon as someone uses an additional variable that is not part of the explicit capture list, this results in an error, and the compilation terminates. This strategy contains the risk that if we ask the compiler to capture something, it will be captured, regardless of whether we use it in the end. We can end up with unused variables in the lambda, which creates pressure on the system because they are expensive to copy.

The other strategy is to use capture-defaults, = or &, and let the compiler figure out the variables used in the lambda's body. That way, there are no unused, probably expensive variables. However, the downside is that variables that shouldn't be captured may end up being captured.

The capture-defaults come with another worry. We need not only to know that = stands for capture-by-copy, while & denotes to capture by-reference, but we also need to know what capture-by-copy exactly means. In this simple case, it means that a particular variable c is copied into the lambda and, with that, an independent exact copy of the original c.

Let's see a simple example to prepare the way for what might go wrong with capture-by-copy. Here is a lambda twice, which multiplies the value of c by two.

```cpp
int c{3};
auto twice = [=] { return c * 2; };
```

There is nothing to question here. But what if lambda is inside a class method and c is a class member? What does it actually capture if we write the same twice lambda with the same capture? Such a scenario might look like this:

```cpp
class SomeClass {
int c{3};

public:
void SomeCleverMethod()
{
auto twice = [] {
// Implicitly capturing this here instead of just c
return c * 2;
};

// ...
const auto v = twice();
}
};
```


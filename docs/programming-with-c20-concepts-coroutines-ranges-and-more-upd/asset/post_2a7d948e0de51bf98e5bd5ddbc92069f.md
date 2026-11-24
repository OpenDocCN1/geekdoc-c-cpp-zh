
Stub& operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && validReturnType)
{
    return *this;
}

// Operator plus with invalid return type
int operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && not validReturnType)
{
    return {};
}

// Create the different stubs from the class template
using NoAdd = Stub<true, false, true>;
using ValidClass = Stub<true, true, true>;
using NotNoexcept = Stub<false, true, true>;
using DifferentReturnType = Stub<true, true, false>;

Here, Stub is a class template with three NTTPs. The first one, nexcept, controls whether the implementation of operator+ in Stub is noexcept. The second parameter, operatorPlus, uses a trailing requires clause on operator+ in Stub to enable or disable the operator. Last, validReturnType decides whether the return type of operator+ is Stub, and by that, valid according to our requirements for Addable, or int. The choice for int is arbitrary. All that's needed is something different than Stub.

At the bottom of Listing 1.12 on page 32 at D, you can see more meaningful using aliases for the different combinations of Stub. For example, I cannot easily recall what Stub<true, false, true> does. Still, I understand that ValidClass implies that this type should be accepted by Addable.

Well, that's it, at least at the mocking part. With that we have everything we need to start writing tests, which Listing 1.13 shows.

```cpp
// Assert that mixed types are not allowed
static_assert(not Addable<int, double>);

// Assert that Add is used with at least two parameters
static_assert(not Addable<int>);

// Assert that type has operator+
static_assert(Addable<int, int>);
static_assert(Addable<ValidClass, ValidClass>);
static_assert(not Addable<NoAdd, NoAdd>);

// Assert that operator+ is noexcept
static_assert(not Addable<NoNoexcept, NotNoexcept>);

// Assert that operator+ returns the same type
static_assert(
not Addable<DifferentReturnType, DifferentReturnType>);
```

Here static_assert is used to test all the various combinations of valid and invalid types for Addable. Fantastic, isn't it? All in our favorite language, all without macros, all without any external testing framework.

## 1.9 Abbreviated function template with auto as a generic parameter

We have seen the three places where we can use a concept in a function template to constrain a template parameter. C++20 opened the door for GP to look more like regular programming. We can use a concept in the so-called abbreviated function template syntax. This syntax comes without a template-head, making the function terse. Instead, we declare what looks like a regular function, using the concept as a parameter type, together with auto.

### 1.9.1 What does such a construct do?

In the background, the compiler creates a function template for us. Each concept parameter becomes an individual template parameter, to which the associated concept is applied as a constraint. This makes this syntax a shorthand for writing function templates. The abbreviated function template syntax makes function templates less scary and looks more like regular programming. The auto in such a function’s signature indicates that we are looking at a template.

The abbreviated function template syntax can be a little terser. The constraining concept is optional. We can indeed declare a function with only auto parameters. This way, C++20 allows us to create a function template very comprehensively.

### 1.9.2 Exemplary use case: Requiring a parameter type to be an invocable

The abbreviated syntax, together with Concepts, enables us to write less but more precise code. Assume a system in which certain operations must acquire a lock before performing an operation. An example is a file system operation with multiple processes trying to write data onto the file system. As only one can write at a time because of control structures that have to be maintained, such a write operation is often locked by a mutex or a spinlock. Thanks to C++11's lambdas, we can write a DoLocked function template that takes a lambda as an argument. In its body, DoLocked first acquires a global mutex `globalIoMutex`, using a `std::lock_guard` to release the mutex after leaving the scope. Then, in the next line, the lambda itself is executed, safely locked, without each user needing to know which mutex to use. Plus, the scope is limited, and thanks to `std::lock_guard`, the mutex is automatically released. Deadlocks should no longer happen.

```cpp
template<typename T>
void DoLocked(T&& f)
{
    std::lock_guard lck{globalIoMutex};
    f();
}
```

I have used this pattern in different variations in many places, but there is one thing that I have always disliked. Can you guess what? Correct, typename T. It is not obvious to a user that DoLocked requires some kind of callable, a lambda, a function object, or a function. Plus, for some reason, in this particular case, the template-head added some boilerplate code I did not like.

With a combination of the new C++20 features, Concepts and abbreviated function templates, we can eliminate the entire template-head. As the parameter of this function, we use the abbreviated syntax together with the concept `std::invocable`. The function's requirements are clearly visible now.

```cpp
void DoLocked(std::invocable auto&& f)
{
    std::lock_guard lk{globalIoMutex};

    f();
}
```

This is just one example showing how abbreviated templates reduce the code to the necessary part. Thanks to Concepts, the type is limited as necessary. I often claim that this is much more understandable than the previous version, especially for starters. Thinking of a bigger picture with a more complex example, this syntax is also useful for experts as well. Clarity is key here.

> **Even more terse**
>
> In earlier proposals of the Concepts feature, the abbreviated function template syntax was even terser, without auto, using just the concept as type. However, some people claim that new features must be expressive and type-intensive before users later complain about all the overhead they have to type. Maybe, in a future standard, we can write the terse syntax, without auto.

## 1.10 Using a constexpr function in a concept

When it comes to requirements of Concepts, constexpr functions come to mind, and the question is, Can we use them, or better yet, their result as a part of a requirement in Concept? The answer is yes, but only if the function does not use a parameter created in a requires expression or if we play tricks. Sounds complicated, right? It is. Listing 1.16 provides an example.

```cpp
// A helper function with a default parameter
constexpr auto GetSize(const auto& t = {})
{
    return t.size(); // Call the size function of the container
}

// A concept which uses T.size
template<typename T, size_t N>
concept SizeCheck = (GetSize<T>() == N);

// A function that uses SizeCheck
void SendOnePing(const SizeCheck<1> auto& cont);
```

In 8, we see a constexpr function template or, more precisely, an abbreviated function template. It takes a single parameter and assumes that the type behind it is default constructible. In its body, GetSize calls t.size() 10. The default parameter is key here. But let's first see the full picture.

With SizeCheck in 9, we see a concept that uses GetSize and compares its return value to N. There, we see two interesting things. First, SizeCheck is a concept taking a type and a NTTP. The order is also important, as we will see later. In its requirements, SizeCheck calls GetSize, explicitly instantiating it with T, the type parameter of the concept. The result is compared to N, the NTTP of SizeCheck.

10 illustrates a sample usage. The function SendOnePing uses SizeCheck with 1 as NTTP to ensure that whatever container gets passed has a size of exactly 1. I hope that SendOnePing, being an abbreviated function template, is not the most interesting part here, but the way SizeCheck is called. The compiler is smart enough to deduce the type of the function's parameter and passes it as the first argument to the concept SizeCheck. The second parameter is specified explicitly by us. Cool, right?

Listing 1.17 shows that SendOnePing can be called with a std::array of int with a size of one. No other size is allowed by the concept.

```cpp
std::array<int, 1> a{};
SendOnePing(a);
```

The trick we had to play was to make T of the concept a part of the constexpr function used inside the concept. We cannot use

```
requires(T t) { requires t.size() == N; };
```

because t is evaluated, and the parameter of a requires expression must be unevaluated. Hence, the trampoline jump with a default function parameter.

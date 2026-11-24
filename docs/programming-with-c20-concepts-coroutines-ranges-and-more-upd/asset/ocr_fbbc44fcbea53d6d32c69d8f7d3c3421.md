```
Assert that type has operator+
static_assert(Addable<int, int>);
static_assert(Addable<ValidClass, ValidClass>);
static_assert(not Addable<NoAdd, NoAdd>);

Assert that operator+ is noexcept
static_assert(not Addable<NoNoexcept, NotNoexcept>);

Assert that operator+ returns the same type
static_assert(
not Addable<DifferentReturnType, DifferentReturnType>);
```

Here static_assert is used to test all the various combinations of valid and invalid types for Addable. Fantastic, isn't it? All in our favorite language, all without macros, all without any external testing framework.

# 1.9 Abbreviated function template with auto as a generic parameter

We have seen the three places where we can use a concept in a function template to constrain a template parameter. C++20 opened the door for GP to look more like regular programming. We can use a concept in the so-called abbreviated function template syntax. This syntax comes without a template-head, making the function terse. Instead, we declare what looks like a regular function, using the concept as a parameter type, together with auto.

# 1.9.1 What does such a construct do?

In the background, the compiler creates a function template for us. Each concept parameter becomes an individual template parameter, to which the associated concept is applied as a constraint. This makes this syntax a shorthand for writing function templates. The abbreviated function template syntax makes function templates less scary and looks more like regular programming. The auto in such a function’s signature indicates that we are looking at a template.
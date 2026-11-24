

public:
    __lambda_8_18(SomeClass* _this)
    : _this(_this)
    {
    }
};

__lambda_8_18 twice = __lambda_8_18(this);  // Passing this
const int v     = twice.operator()();
};
};

This implicit capture of the this-pointer can be a problem, for instance, if we accidentally return this lambda and the class itself goes out of scope. The data to which this points is no longer valid. The lambda then is a ticking time bomb. As soon as one accesses the contents of the lambda, it is UB. C++17 gave us a mitigation for this case by adding a new capture variant *this, which stands for capturing the dereferenced this. The lambda contains a deep copy of this, and not just a duplication of the pointer. This makes the intention clear and provides us with a way to capture an actual copy of this, which is great. However, there is now an asymmetry. Consider a code-review situation and you are about to review the code with the lambda in a class. You cannot be sure that the code does what we intend it to. As a programmer, you have no way to express, Yes I like to copy only this this pointer and not the entire object. The review is easier, if there is the *this capture present. Then we can assume that the author knew what they were doing. The absence itself doesn't come with the same clear meaning.

C++20 adds this missing piece by adding an additional capture option this. Now we can express whether the capture of this is just the pointer or a deep copy. In the example before, we need to update the capture clause from [= to [=, this] to ensure that we can use the variable c and that this is captured as pointer.

```cpp
auto twice = [=, this]  // Explicit capture this as pointer
{ return c * 2; };
```

The behavior that = implies an implicit capture of this is deprecated with C++20. This is for compatibility reasons to give users time to upgrade their code without breaking it directly. The chances are high that the implicit this capture will be removed with, say, C++23. Upgrading now not just spares you a break later, it also makes code like this more precise and meaningful.

## 7.2 Default-constructible lambdas

Now let's consider default-constructible lambdas and how they can improve our code. Lambdas are considered default-constructible, if they have no captures.

Let's say we have to write an application for a book publisher. A very simple one. We have books, which have a title and an International Standard Book Number (ISBN). Then we have two prices, a normal price of 34.95 and a reduced price of 24.95. Book and price are two independent structs in our code. We are asked to create a map between books and the related price. This map should be sorted by the ISBN. The application will probably use this map multiple times. We create a using-alias called MapBookSortedByIsbn. This alias defines the key type as Book. A user must supply only the value's type to allow more than just mapping a book to a price.

To make this std::map work, we need to define a custom compare function, or provide a spaceship-operator, for Book. As we possibly wish to have different ways of sorting books, we use a custom compare function. This is essentially a one-liner, so we go for a lambda and name it cmp. To make std::map work with a custom compare function, we need to define it first and then tell std::map its type in the template argument list. We can use decltype to get the type of cmp. Here is a possible implementation list:

```cpp
struct Book {
    std::string title;
    std::string isbn;
};

struct Price {
    double amount;
};

auto cmp = [](const Book& a, const Book& b) {
    return a.isbn > b.isbn;
};
```

```cpp
template<typename VALUE>
using MapBookSortedByIsbn =
std::map<Book,
VALUE,
decltype(cmp)
>;
```

The idea of the using-alias which creates MapBookSortedByIsbn is that a potential user has to type less and we can provide a consistent element that acts like a type. But how easy is MapBookSortedByIsbn to use? We first have to pass the value type to the map, in this case Price, to create the type. Then can add some items by using an initializer list. The tricky part is that we need to pass the cmp-function as an argument during construction of the map. Not only that, a user needs to pass cmp as a constructor argument, so they also need to know the name of the function. The initial concept of having a type that says “I’m a map of books sorted by ISBN” implies that a user need not know the name of the sort function. Passing a different function than cmp will lead to a compiler error in this case. If we had chosen a function instead of a lambda, passing an entirely different function would be possible. Only the function’s signature has to match. With that, it would break the promise of the type’s name. Luckily we chose the lambda enabling the compiler to tell a user about the mistake.

Here is an example which uses two books, a normal and a reduced price. In the creation of the map A, we add the two books B, but then have to know and pass the compare function C.

```cpp
const Book effectiveCpp("Effective C++", "978-3-16-148410-0");
const Book fpCpp("Functional Programming in C++",
"978-3-20-148410-8");

const Price normal(34.95);
const Price reduced(24.95);
```

```cpp
MapBookSortedByIsbn<Price> book2Price{
{{effectiveCpp, reduced},
{fpCpp, normal}}, // Add some items to it
cmp // Sadly we have to know and pass the cmp function
};
```

The question is, why does this have to be so hard? Why do we need to pass cmp not only as a type to the std::map but also as a constructor argument? We should be able to skip the constructor argument, as std::map should be able to create an object of type cmp. The answer is that std::map can default construct an object of the compare-type, if we provide no custom compare function. Now, here is the but, in C++17 and before, lambdas are not default-constructible. This restriction is lifted in C++20. We can drop naming the compare function from the constructor’s argument list. With that, users no longer need to know the name of the compare function and don’t have to type it. This enables us to drop from the former example. The improved version is shown below.

```cpp
MapBookSortedByIsbn<Price> book2Price{
{{effectiveCpp, reduced},
{fpCpp, normal}}
// cmp is gone
};
```

We now have a clean map, for which a user needs to supply only their data.

## 7.3 Captureless lambdas in unevaluated contexts

What do you think about the previous example, is there something else to improve? I think yes. The compare function cmp, or more precisely lambda. By now, we created a callable, but what did we do with it? We used decltype to pass its type to std::map. So we never needed a callable, all we needed was a type of a lambda and to store it in cmp. As a result, we have a variable in the scope with the name cmp. What can we do about this? There are two different solutions that come to mind. First, and probably most obviously, instead of creating a variable cmp, move the lambda's definition directly into the decltype-expression when defining the alias.

```cpp
template<typename VALUE>
using MapBookSortedByIsbn =
    std::map<Book,
             VALUE,
             decltype([](const Book& a, const Book& b) {
                 return a.isbn > b.isbn;
             })>;
```

This seems to be the cleanest way. The compare definition is now inside of MapBookSortedByIsbn with no additional symbol. It is not contained in the surrounding scope. Whenever we need the compare definition only once, this is the cleanest approach.

There is an alternative, say that we need the type of cmp more than once. We said before that we need the type. With the help of using-alias and the use of decltype, we can create a type and use it later as a template argument for the std::map:

```cpp
// Define a using alias with the compare lambda which can be reused
using cmp = decltype([](const Book& a, const Book& b) {
    return a.isbn > b.isbn;
});

template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<KEY,
                                VALUE,
                                cmp>; // Use the using-alias cmp
```

Both approaches seem natural solutions to the question. However, before C++20, they were not allowed because we could not define lambdas in unevaluated contexts. This is another restriction C++20 lifts, and by that makes lambdas first-class citizens.

Please note that lambdas in a decltype expression, or in an unevaluated context in general, only work with captureless lambdas. Lambdas with captures need argu-


The note mentions std::cmp::PartialOrd, which is a trait. We’ll talk about traits in “Traits: Defining Shared Behavior” on page 182. For now, this error states that the body of largest won’t work for all possible types that T could be. Because we want to compare values of type T in the body, we can only use types whose values can be ordered. To enable comparisons, the standard library has the std::cmp::PartialOrd trait that you can implement on types (see Appendix C for more on this trait). You’ll learn how to specify that a generic type has a particular trait in “Traits as Parameters” on page 186, but let’s first explore other ways of using generic type parameters.

# In Struct Definitions

We can also define structs to use a generic type parameter in one or more fields using the <T> syntax. Listing 10-6 shows how to define a Point<T> struct to hold x and y coordinate values of any type.

```
src/main.rs
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```

Listing 10-6: A `Point<T>` struct that holds x and y values of type T

The syntax for using generics in struct definitions is similar to that used in function definitions. First, we declare the name of the type parameter inside angle brackets just after the name of the struct 1. Then we can use the generic type in the struct definition where we would otherwise specify concrete data types 2.

Note that because we’ve used only one generic type to define Point<T>, this note says that the Point<T> struct is generic over some type T, and the fields x and y are both that same type, whatever that type may be. If we create an instance of a Point<T> that has values of different types, as in Listing 10-7, our code won’t compile.

```
src/main.rs
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let wont_work = Point { x: 5, y: 4.0 };
}
```

Listing 10-7: The fields x and y must be the same type because both have the same generic data type T.
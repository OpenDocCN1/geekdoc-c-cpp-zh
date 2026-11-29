Here, even though we've specified a lifetime parameter 'a for the return type, this implementation will fail to compile because the return value lifetime is not related to the lifetime of the parameters at all. Here is the error message we get:

```
~~~
error[E0597]: `result` does not live long enough
  --> src/main.rs:3:5
   |
3  |     result.as_str()
   |     ^^^^^^ does not live long enough
4  | }
   | - borrowed value only lives until here
   |
note: borrowed value must be valid for the lifetime 'a as defined on the
function body at 1:1...
  --> src/main.rs:1:1
   |
1  | / fn longest<'a>(x: &str, y: &str) -> &'a str {
2  | |     let result = String::from("really long string");
3  | |     result.as_str()
4  | | }
   | |_^
~~~
```

The problem is that result goes out of scope and gets cleaned up at the end of the longest function. We're also trying to return a reference to result from the function. There is no way we can specify lifetime parameters that would change the dangling reference, and Rust won't let us create a dangling reference. In this case, the best fix would be to return an owned data type rather than a reference so the calling function is then responsible for cleaning up the value.

Ultimately, lifetime syntax is about connecting the lifetimes of various parameters and return values of functions. Once they're connected, Rust has enough information to allow memory-safe operations and disallow operations that would create dangling pointers or otherwise violate memory safety.

# **Lifetime Annotations in Struct Definitions**

So far, we've only defined structs to hold owned types. It's possible for structs to hold references, but in that case we would need to add a lifetime annotation on every reference in the struct's definition. Listing 10-25 has a struct named ImportantExcerpt that holds a string slice.

```
~~~
src/main.rs
❶ struct ImportantExcerpt<'a> {
    ❷ part: &'a str,
}

fn main() {
    ❶ let novel = String::from("Call me Ishmael. Some years ago...");
    ❷ let first_sentence = novel.split('.')
        .next()
        .expect("Could not find a '.'");
}
~~~
```
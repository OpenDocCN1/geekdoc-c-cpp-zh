# CALLING RUST FUNCTIONS FROM OTHER LANGUAGES

We can also use extern to create an interface that allows other languages to call Rust functions. Instead of an extern block, we add the extern keyword and specify the ABI to use just before the fn keyword. We also need to add a #\[no\_mangle\] annotation to tell the Rust compiler not to mangle the name of this function. Mangling is when a compiler changes the name we've given a function to a different name that contains more information for other parts of the compilation process to consume but is less human readable. Every programming language compiler mangles names slightly differently, so for a Rust function to be nameable by other languages, we must disable the Rust compiler's name mangling.

In the following example, we make the call\_from\_c function accessible from C code, after it's compiled to a shared library and linked from C:

```
```rust
#[no_mangle]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```
```

This usage of extern does not require unsafe.

# ### Accessing or Modifying a Mutable Static Variable

Until now, we've not talked about *global variables*, which Rust does support but can be problematic with Rust's ownership rules. If two threads are accessing the same mutable global variable, a data race can result.

In Rust, global variables are called *static variables*. Listing 19-9 shows an example declaration and use of a static variable with a string slice as a value.

```
```rust
src/main.rs

static HELLO_WORLD: &str = "Hello, world!";

fn main() {
    println!("name is: {}", HELLO_WORLD);
}
```
```

> *Listing 19-9: Defining and using an immutable static variable*

Static variables are similar to constants, which we discussed in “Differences Between Variables and Constants” on page 34. The names of static variables are in SCREAMING\_SNAKE\_CASE by convention, and we *must* annotate the variable's type, which is &'static str in this example. Static variables can only store references with the 'static lifetime, which means the Rust compiler can figure out the lifetime; we don't need to annotate it explicitly. Accessing an immutable static variable is safe.

Constants and immutable static variables might seem similar, but a subtle difference is that values in a static variable have a fixed address
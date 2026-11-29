Here’s the compiler error:

```
```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:18:5
  |
16 |     let word = first_word(&s);
   |                ---- immutable borrow occurs here
17 |
18 |     s.clear(); // error!
   |     ^^^^^^^ mutable borrow occurs here
19 |
20 |     println!("the first word is: {}", word);
   |                                       ---- immutable borrow later used here
```
```

Recall from the borrowing rules that if we have an immutable reference to something, we cannot also take a mutable reference. Because clear needs to truncate the String, it tries to take a mutable reference, which fails. Not only has Rust made our API easier to use, but it has also eliminated an entire class of errors at compile time!

# **String Literals Are Slices**

Recall that we talked about string literals being stored inside the binary. Now that we know about slices, we can properly understand string literals:

```
```rust
let s = "Hello, world!";
```
```

The type of `s` here is `&str`: it’s a slice pointing to that specific point of the binary. This is also why string literals are immutable; `&str` is an immutable reference.

# **String Slices as Parameters**

Knowing that you can take slices of literals and `String` values leads us to one more improvement on `first_word`, and that’s its signature:

```
```rust
fn first_word(s: &String) -> &str {
```
```

A more experienced Rustacean would write the signature shown in Listing 4-9 instead because it allows us to use the same function on both `String` and `&str` values.

```
```rust
fn first_word(s: &str) -> &str {
```
```

*Listing 4-9: Improving the `first_word` function by using a string slice for the type of the `s` parameter*
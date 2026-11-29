to be more specific if you really need to use indices to create string slices. To be more specific in your indexing and indicate that you want a string slice, rather than indexing using [] with a single number, you can use [] with a range to create a string slice containing particular bytes:

```
```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```
```

Here, s will be a &str that contains the first 4 bytes of the string. Earlier, we mentioned that each of these characters was 2 bytes, which means s will be Зд.

What would happen if we used &hello[0..1]? The answer: Rust would panic at runtime in the same way as if an invalid index were accessed in a vector:

```
```text
thread 'main' panicked at 'byte index 1 is not a char boundary; it is inside 'З' (bytes 0..2) of `Здравствуйте`', src/libcore/str/mod.rs:2188:4
```
```

You should use ranges to create string slices with caution, because doing so can crash your program.

# ### Methods for Iterating over Strings

Fortunately, you can access elements in a string in other ways.

If you need to perform operations on individual Unicode scalar values, the best way to do so is to use the chars method. Calling chars on "नमस्ते" separates out and returns six values of type char, and you can iterate over the result to access each element:

```
```rust
for c in "नमस्ते".chars() {
    println!("{}", c);
}
```
```

This code will print the following:

```
```text
न
म
स
्
त
े
```
```

The bytes method returns each raw byte, which might be appropriate for your domain:

```
```rust
for b in "नमस्ते".bytes() {
    println!("{}", b);
}
```
```
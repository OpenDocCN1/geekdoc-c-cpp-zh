This function, first_word, has a &String as a parameter. We don't want ownership, so this is fine. But what should we return? We don't really have a way to talk about part of a string. However, we could return the index of the end of the word. Let's try that, as shown in Listing 4-7.

src/main.rs

```
```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }

    s.len()
}
```
```

Listing 4-7. The first_word function that returns a byte index value into the String parameter

Because we need to go through the String element by element and check whether a value is a space, we'll convert our String to an array of bytes using the as_bytes method ❶. Next, we create an iterator over the array of bytes using the iter method ❷.

We'll discuss iterators in more detail in Chapter 13. For now, know that iter is a method that returns each element in a collection and that enumerate wraps the result of iter and returns each element as part of a tuple instead. The first element of the tuple returned from enumerate is the index, and the second element is a reference to the element. This is a bit more convenient than calculating the index ourselves.

Because the enumerate method returns a tuple, we can use patterns to destructure that tuple, just like everywhere else in Rust. So in the for loop, we specify a pattern that has i for the index in the tuple and &item for the single byte in the tuple ❸. Because we get a reference to the element from .iter().enumerate(), we use & in the pattern.

Inside the for loop, we search for the byte that represents the space by using the byte literal syntax ❹. If we find a space, we return the position. Otherwise, we return the length of the string by using s.len() ❺.

We now have a way to find out the index of the end of the first word in the string, but there's a problem. We're returning a usize on its own, but it's only a meaningful number in the context of the &String. In other words, because it's a separate value from the String, there's no guarantee that it will still be valid in the future. Consider the program in Listing 4-8 that uses the first_word function from Listing 4-7.

src/main.rs

```
```rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s); // word will get the value 5
```
```
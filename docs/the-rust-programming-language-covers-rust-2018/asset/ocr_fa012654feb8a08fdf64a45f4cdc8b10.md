```
```
Please input your guess.
5
You guessed: 5
```
```

You should get different random numbers, and they should all be numbers between 1 and 100. Great job!

# ## Comparing the Guess to the Secret Number

Now that we have user input and a random number, we can compare them. That step is shown in Listing 2-4. Note that this code won’t compile quite yet, as we will explain.

```
`src/main.rs`
```

```
```rust
use std::io;
❶ use std::cmp::Ordering;
use rand::Rng;

fn main() {
    // --snip--

    println!("You guessed: {}", guess);

    match ❷ guess.cmp(&secret_number) ❸ {
        Ordering::Less => println!("Too small!"),
        Ordering::Greater => println!("Too big!"),
        Ordering::Equal => println!("You win!"),
    }
}
```
```

*Listing 2-4: Handling the possible return values of comparing two numbers*

The first new bit here is another use statement ❶, bringing a type called std::cmp::Ordering into scope from the standard library. Like Result, Ordering is another enum, but the variants for Ordering are Less, Greater, and Equal. These are the three outcomes that are possible when you compare two values.

Then we add five new lines at the bottom that use the Ordering type. The cmp method ❷ compares two values and can be called on anything that can be compared. It takes a reference to whatever you want to compare with: here it’s comparing the guess to the secret_number. Then it returns a variant of the Ordering enum we brought into scope with the use statement. We use a match expression ❸ to decide what to do next based on which variant of Ordering was returned from the call to cmp with the values in guess and secret_number.

A match expression is made up of arms. An arm consists of a pattern and the code that should run if the value given to the beginning of the match expression fits that arm’s pattern. Rust takes the value given to match and looks through each arm’s pattern in turn. The match construct and patterns are powerful features in Rust that let you express a variety
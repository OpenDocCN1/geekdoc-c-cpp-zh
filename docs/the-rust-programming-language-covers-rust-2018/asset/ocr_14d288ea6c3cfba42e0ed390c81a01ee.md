is an `Ok` value, `expect` will take the return value that `Ok` is holding and return just that value to you so you can use it. In this case, that value is the number of bytes in what the user entered into standard input.
If you don’t call `expect`, the program will compile, but you’ll get a warning:

```
    $ cargo build
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    warning: unused `std::result::Result` which must be used
      --> src/main.rs:10:5
       |
    10 |     io::stdin().read_line(&mut guess);
       |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
       |
       = note: `#[warn(unused_must_use)]` on by default
```

Rust warns that you haven’t used the `Result` value returned from `read_line`, indicating that the program hasn’t handled a possible error.
The right way to suppress the warning is to actually write error handling, but because you just want to crash this program when a problem occurs, you can use `expect`. You’ll learn about recovering from errors in Chapter 9.

# ### Printing Values with println! Placeholders

Aside from the closing curly brackets, there’s only one more line to discuss in the code added so far, which is the following:

```
    println!("You guessed: {}", guess);
```

This line prints the string we saved the user’s input in. The set of curly brackets, `{}`, is a placeholder: think of `{}` as little crab pincers that hold a value in place. You can print more than one value using curly brackets: the first set of curly brackets holds the first value listed after the format string, the second set holds the second value, and so on. Printing multiple values in one call to `println!` would look like this:

```
    let x = 5;
    let y = 10;

    println!("x = {} and y = {}", x, y);
```

This code would print `x = 5` and `y = 10`.

# ### Testing the First Part

Let’s test the first part of the guessing game. Run it using `cargo run`:

```
    $ cargo run
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
        Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
         Running `target/debug/guessing_game`
    Guess the number!
```
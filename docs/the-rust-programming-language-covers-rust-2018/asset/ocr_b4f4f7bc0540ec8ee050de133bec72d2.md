# ## Writing and Running a Rust Program

Next, make a new source file and call it *main.rs*. Rust files always end with the *.rs* extension. If you’re using more than one word in your filename, use an underscore to separate them. For example, use *hello_world.rs* rather than *helloworld.rs*.

Now open the *main.rs* file you just created and enter the code in Listing 1-1.

```
`main.rs`
```

```
```
fn main() {
    println!("Hello, world!");
}
```
```

*Listing 1-1: A program that prints Hello, world!*

Save the file and go back to your terminal window. On Linux or macOS, enter the following commands to compile and run the file:

```
```
$ rustc main.rs
$ ./main
Hello, world!
```
```

On Windows, enter the command `.\main.exe` instead of `./main`:

```
```
> rustc main.rs
> .\main.exe
Hello, world!
```
```

Regardless of your operating system, the string `Hello, world!` should print to the terminal. If you don’t see this output, refer to “Troubleshooting” on page 3 for ways to get help.

If `Hello, world!` did print, congratulations! You’ve officially written a Rust program. That makes you a Rust programmer—welcome!

# ## Anatomy of a Rust Program

Let’s review in detail what just happened in your `Hello, world!` program. Here’s the first piece of the puzzle:

```
```
fn main() {
}
```
```

These lines define a function in Rust. The `main` function is special: it is always the first code that runs in every executable Rust program. The first line declares a function named `main` that has no parameters and returns nothing. If there were parameters, they would go inside the parentheses, `()`.

Also, note that the function body is wrapped in curly brackets, `{}`. Rust requires these around all function bodies. It’s good style to place the opening curly bracket on the same line as the function declaration, adding one space in between.

## Comments

All programmers strive to make their code easy to understand, but sometimes extra explanation is warranted. In these cases, programmers leave notes, or *comments*, in their source code that the compiler will ignore but people reading the source code may find useful.

Here’s a simple comment:

```rust
// hello, world
```

In Rust, comments must start with two slashes and continue until the end of the line. For comments that extend beyond a single line, you’ll need to include `//` on each line, like this:

```rust
// So we’re doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what’s going on.
```

Comments can also be placed at the end of lines containing code:

`src/main.rs`

```rust
fn main() {
    let lucky_number = 7; // I’m feeling lucky today
}
```

But you’ll more often see them used in this format, with the comment on a separate line above the code it’s annotating:

`src/main.rs`

```rust
fn main() {
    // I’m feeling lucky today
    let lucky_number = 7;
}
```

Rust also has another kind of comment, documentation comments, which we’ll discuss in “Publishing a Crate to *Crates.io*” on page 293.

## Control Flow

Deciding whether or not to run some code depending on whether a condition is true and deciding to run some code repeatedly while a condition is true are basic building blocks in most programming languages. The most common constructs that let you control the flow of execution of Rust code are *if* expressions and loops.

### If Expressions

An *if* expression allows you to branch your code depending on conditions. You provide a condition and then state, “If this condition is met, run this block of code. If the condition is not met, do not run this block of code.”

Create a new project called *branches* in your *projects* directory to explore the *if* expression. In the *src/main.rs* file, input the following:

```rust
// src/main.rs
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

All *if* expressions start with the keyword *if*, which is followed by a condition. In this case, the condition checks whether or not the variable *number* has a value less than 5. The block of code we want to execute if the condition is true is placed immediately after the condition inside curly brackets. Blocks of code associated with the conditions in *if* expressions are sometimes called *arms*, just like the arms in *match* expressions that we discussed in “Comparing the Guess to the Secret Number” on page 23.

Optionally, we can also include an *else* expression, which we chose to do here, to give the program an alternative block of code to execute should the condition evaluate to false. If you don’t provide an *else* expression and the condition is false, the program will just skip the *if* block and move on to the next bit of code.

Try running this code; you should see the following output:

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
condition was true
```

Let’s try changing the value of *number* to a value that makes the condition false to see what happens:

```rust
let number = 7;
```

Run the program again, and look at the output:

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
condition was false
```

It’s also worth noting that the condition in this code *must* be a bool. If the condition isn’t a bool, we’ll get an error. For example, try running the following code:

```
src/main.rs

fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```

The *if* condition evaluates to a value of *3* this time, and Rust throws an error:

```text
error[E0308]: mismatched types
 --> src/main.rs:4:8
4 |     if number {
  |        ^^^^^^ expected bool, found integral variable

 = note: expected type `bool`
           found type `{integer}`
```

The error indicates that Rust expected a *bool* but got an integer. Unlike languages such as Ruby and JavaScript, Rust will not automatically try to convert non-Boolean types to a Boolean. You must be explicit and always provide *if* with a Boolean as its condition. If we want the *if* code block to run only when a number is not equal to 0, for example, we can change the *if* expression to the following:

```
src/main.rs

fn main() {
    let number = 3;

    if number != 0 {
        println!("number was something other than zero");
    }
}
```

Running this code will print `number was something other than zero`.

### Handling Multiple Conditions with `else if`

You can have multiple conditions by combining *if* and *else* in an *else if* expression. For example:

```
src/main.rs

fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }
}
```

This program has four possible paths it can take. After running it, you should see the following output:

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
number is divisible by 3
```

When this program executes, it checks each if expression in turn and executes the first body for which the condition holds true. Note that even though 6 is divisible by 2, we don't see the output number is divisible by 2, nor do we see the number is not divisible by 4, 3, or 2 text from the else block. That's because Rust only executes the block for the first true condition, and once it finds one, it doesn't even check the rest.

Using too many else if expressions can clutter your code, so if you have more than one, you might want to refactor your code. Chapter 6 describes a powerful Rust branching construct called match for these cases.

### Using if in a `let` Statement

Because if is an expression, we can use it on the right side of a let statement, as in Listing 3-2.

```
src/main.rs
fn main() {
    let condition = true;
    let number = if condition {
        5
    } else {
        6
    };

    println!("The value of number is: {}", number);
}
```

Listing 3-2: Assigning the result of an if expression to a variable

The number variable will be bound to a value based on the outcome of the if expression. Run this code to see what happens:

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
```

Let's create a new library project called adder:

```
```console
$ cargo new adder --lib
    Created library `adder` project
$ cd adder
```
```

The contents of the *src/lib.rs* file in your adder library should look like Listing 11-1.

*src/lib.rs*

```
```rust
#[cfg(test)]
mod tests {
    #[test] ❶
    fn it_works() {
        assert_eq!(2 + 2, 4); ❷
    }
}
```
```

*Listing 11-1: The test module and function generated automatically by cargo new*

For now, let's ignore the top two lines and focus on the function to see how it works. Note the `#[test]` annotation ❶: this attribute indicates this is a test function, so the test runner knows to treat this function as a test. We could also have non-test functions in the tests module to help set up common scenarios or perform common operations, so we need to indicate which functions are tests by using the `#[test]` attribute.

The function body uses the `assert_eq!` macro ❷ to assert that 2 + 2 equals 4. This assertion serves as an example of the format for a typical test. Let's run it to see that this test passes.

The `cargo test` command runs all tests in our project, as shown in Listing 11-2.

```
```console
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.22 secs
     Running target/debug/deps/adder-ce99bcc2479f4607

❶ running 1 test
❷ test tests::it_works ... ok

❸ test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

❹ Doc-tests adder

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```
```

*Listing 11-2: The output from running the automatically generated test*

Cargo compiled and ran the test. After the *Compiling*, *Finished*, and *Running* lines is the line running 1 test ❶. The next line shows the name of the generated test function, called *it_works*, and the result of running that
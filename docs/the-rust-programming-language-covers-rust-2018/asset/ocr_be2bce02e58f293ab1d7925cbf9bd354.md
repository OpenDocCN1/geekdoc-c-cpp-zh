The integration tests section starts with the line `Running target/debug/deps/integration_test-ce99bc2479f4607` ❶ (the hash at the end of your output will be different). Next, there is a line for each test function in that integration test ❷ and a summary line for the results of the integration test ❸ just before the Doc-tests adder section starts.

Similarly to how adding more unit test functions adds more result lines to the unit tests section, adding more test functions to the integration test file adds more result lines to this integration test file’s section. Each integration test file has its own section, so if we add more files in the `tests` directory, there will be more integration test sections.

We can still run a particular integration test function by specifying the test function’s name as an argument to `cargo test`. To run all the tests in a particular integration test file, use the `--test` argument of `cargo test` followed by the name of the file:

```
```rust
$ cargo test --test integration_test
   Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
    Running target/debug/integration_test-952a27e0126bb565

running 1 test
test it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```
```

This command runs only the tests in the `tests/integration_test.rs` file.

# Submodules in Integration Tests

As you add more integration tests, you might want to make more than one file in the `tests` directory to help organize them; for example, you can group the test functions by the functionality they’re testing. As mentioned earlier, each file in the `tests` directory is compiled as its own separate crate.

Treating each integration test file as its own crate is useful to create separate scopes that are more like the way end users will be using your crate. However, this means files in the `tests` directory don’t share the same behavior as files in `src` do, as you learned in Chapter 7 regarding how to separate code into modules and files.

The different behavior of files in the `tests` directory is most noticeable when you have a set of helper functions that would be useful in multiple integration test files and you try to follow the steps in “Separating Modules into Different Files” on page 127 to extract them into a common module. For example, if we create `tests/common.rs` and place a function named `setup` in it, we can add some code to `setup` that we want to call from multiple test functions in multiple test files:

`tests/common.rs`

```
```rust
pub fn setup() {
    // setup code specific to your library's tests would go here
}
```
```
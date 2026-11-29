

section. 另一种情况是构建借用检查器无法理解的安全抽象。我们将介绍不安全函数，然后看一个使用不安全代码的安全抽象示例。

## 调用不安全函数或方法

需要不安全块的第二种操作类型是调用不安全函数。不安全函数和方法看起来与常规函数和方法完全一样，但它们在定义的其余部分前有一个额外的 *不安全*。在此上下文中，*不安全* 关键字表示该函数在调用时我们需要遵守的要求，因为 Rust 无法保证我们已满足这些要求。通过在 *不安全* 块中调用不安全函数，我们表示我们已阅读该函数的文档，并承担遵守该函数契约的责任。

Here is an unsafe function named *dangerous* that doesn't do anything in its body:

```
unsafe fn dangerous() {}
```

```
unsafe {
    dangerous();
}
```

We must call the *dangerous* function within a separate *unsafe* block. If we try to call *dangerous* without the *unsafe* block, we'll get an error:

```
error[E0133]: call to unsafe function requires unsafe function or block
 -->
4 |	    dangerous();
  |	    ^^^^^^^^^ call to unsafe function
```

By inserting the *unsafe* block around our call to *dangerous*, we're asserting to Rust that we've read the function's documentation, we understand how to use it properly, and we've verified that we're fulfilling the contract of the function.

Bodies of unsafe functions are effectively *unsafe* blocks, so to perform other unsafe operations within an unsafe function, we don't need to add another *unsafe* block.

## 在不安全代码之上创建安全抽象

Just because a function contains unsafe code doesn't mean we need to mark the entire function as unsafe. In fact, wrapping unsafe code in a safe function is a common abstraction. As an example, let's study a function from the standard library, *split_at_mut*, that requires some unsafe code and explore how we might implement it. This safe method is defined on mutable slices: it takes one slice and makes it two by splitting the slice at the index given as an argument. Listing 19-4 shows how to use *split_at_mut*.

```
let mut v = vec![1, 2, 3, 4, 5, 6];

let r = &mut v[..];

let (a, b) = r.split_at_mut(3);

assert_eq!(a, &mut [1, 2, 3]);
assert_eq!(b, &mut [4, 5, 6]);
```

### *Listing 19-4: Using the safe split_at_mut function*

We can't implement this function using only safe Rust. An attempt might look something like Listing 19-5, which won't compile. For simplicity, we'll implement split_at_mut as a function rather than a method and only for slices of i32 values rather than for a generic type T.

```
fn split_at_mut(slice: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    let len = slice.len();

    assert!(mid <= len);

    (&mut slice[..mid],
     &mut slice[mid..])
}
```

### *Listing 19-5: An attempted implementation of split_at_mut using only safe Rust*

This function first gets the total length of the slice. Then it asserts that the index given as a parameter is within the slice by checking whether it's less than or equal to the length. The assertion means that if we pass an index that is greater than the index to split the slice at, the function will panic before it attempts to use that index.

Then we return two mutable slices in a tuple: one from the start of the original slice to the mid index and another from mid to the end of the slice. When we try to compile the code in Listing 19-5, we'll get an error:

```
error[E0499]: cannot borrow `*slice` as mutable more than once at a time
 -->
 6 |         (&mut slice[..mid],
  |          -^^^ first mutable borrow occurs here
 7 |         &mut slice[mid..])
  |          ^^^^ second mutable borrow occurs here
 8 |     }
  |     - first borrow ends here
```

Rust's borrow checker can't understand that we're borrowing different parts of the slice; it only knows that we're borrowing from the same slice twice. Borrowing different parts of a slice is fundamentally okay because the two slices aren't overlapping, but Rust isn't smart enough to know this. When we know code is okay, but Rust doesn't, it's time to reach for unsafe code.

### *Listing 19-6: Using unsafe code in the implementation of the split_at_mut function*

```
use std::slice;

fn split_at_mut(slice: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    1 let len = slice.len();
    2 let ptr = slice.as_mut_ptr();

    3 assert!(mid <= len);

    4 unsafe {
        5 (slice::from_raw_parts_mut(ptr, mid),
        6  slice::from_raw_parts_mut(ptr.offset(mid as isize), len - mid))
    }
}
```

Recall from “The Slice Type” on page 75 that slices are a pointer to some data and the length of the slice. We use the `len` method to get the length of a slice **1** and the `as_mut_ptr` method to access the raw pointer of a slice **2**. In this case, because we have a mutable slice to i32 values, `as_mut_ptr` returns a raw pointer with the type `*mut i32`, which we've stored in the variable `ptr`.

We keep the assertion that the `mid` index is within the slice **3**. Then we get to the unsafe code **4**: the `slice::from_raw_parts_mut` function takes a raw pointer and a length, and it creates a slice. We use this function to create a slice that starts from `ptr` and is `mid` items long **5**. Then we call the `offset` method on `ptr` with `mid` as an argument to get a raw pointer that starts at `mid`, and we create a slice using that pointer and the remaining number of items after `mid` as the length **6**.

The function `slice::from_raw_parts_mut` is unsafe because it takes a raw pointer and must trust that this pointer is valid. The `offset` method on raw pointers is also unsafe, because it must trust that the offset location is also a valid pointer. Therefore, we had to put an unsafe block around our calls to `slice::from_raw_parts_mut` and offset so we could call them. By looking at the code and by adding the assertion that `mid` must be less than or equal to `len`, we can tell that all the raw pointers used within the unsafe block will be valid pointers to data within the slice. This is an acceptable and appropriate use of unsafe.

Note that we don't need to mark the resulting `split_at_mut` function as unsafe, and we can call this function from safe Rust. We've created a safe abstraction to the unsafe code with an implementation of the function that uses unsafe code in a safe way, because it creates only valid pointers from the data this function has access to.

In contrast, the use of `slice::from_raw_parts_mut` in Listing 19-7 would likely crash when the slice is used. This code takes an arbitrary memory location and creates a slice 10,000 items long.

```
use std::slice;
let address = 0x012345usize;
let r = address as *mut i32;
let slice: &[i32] = unsafe {
    slice::from_raw_parts_mut(r, 10000)
};
```

Listing 19-7: Creating a slice from an arbitrary memory location

We don't own the memory at this arbitrary location, and there is no guarantee that the slice this code creates contains valid i32 values. Attempting to use slice as though it's a valid slice results in undefined behavior.

## 使用 extern 函数调用外部代码

Sometimes, your Rust code might need to interact with code written in another language. For this, Rust has a keyword, `extern`, that facilitates the creation and use of a Foreign Function Interface (FFI). An FFI is a way for a programming language to define functions and enable a different (foreign) programming language to call those functions.

Listing 19-8 demonstrates how to set up an integration with the abs function from the C standard library. Functions declared within `extern` blocks are always unsafe to call from Rust code. The reason is that other languages don't enforce Rust's rules and guarantees, and Rust can't check them, so responsibility falls on the programmer to ensure safety.

```
extern "C" {
    fn abs(input: i32) -> i32;
}
fn main() {
    unsafe {
        println!("Absolute value of -3 according to C: {}", abs(-3));
    }
}
```

Listing 19-8: Declaring and calling an extern function defined in another language

Within the `extern "C"` block, we list the names and signatures of external functions from another language we want to call. The `"C"` part defines which application binary interface (ABI) the external function uses; the ABI defines how to call the function at the assembly level. The `"C"` ABI is the most common and follows the C programming language's ABI.


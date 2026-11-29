Note that this let statement means expensive_closure contains the defﬁ- *nition* of an anonymous function, not the *resulting value* of calling the anony- mous function. Recall that we’re using a closure because we want to deﬁne the code to call at one point, store that code, and call it at a later point; the code we want to call is now stored in expensive_closure.

With the closure deﬁned, we can change the code in the if blocks to call the closure to execute the code and get the resulting value. We call a closure like we do a function: we specify the variable name that holds the closure deﬁnition and follow it with parentheses containing the argument values we want to use, as shown in Listing 13-6.

```
```
src/main.rs

fn generate_workout(intensity: u32, random_number: u32) {
    let expensive_closure = |num| {
        println!("calculating slowly…");
        thread::sleep(Duration::from_secs(2));
        num
    };

    if intensity < 25 {
        println!(
            "Today, do {} pushups!" ,
            expensive_closure(intensity)
        );
        println!(
            "Next, do {} situps!",
            expensive_closure(intensity)
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!" ,
                expensive_closure(intensity)
            );
        }
    }
}
```
```

> *Listing 13-6: Calling the expensive_closure we’ve deﬁned*

Now the expensive calculation is called in only one place, and we’re only executing that code where we need the results.

However, we’ve reintroduced one of the problems from Listing 13-3: we’re still calling the closure twice in the ﬁrst if block, which will call the expensive code twice and make the user wait twice as long as they need to. We could ﬁx this problem by creating a variable local to that if block to hold the result of calling the closure, but closures provide us with another solution. We’ll talk about that solution in a bit. But ﬁrst let’s talk about why there aren’t type annotations in the closure deﬁnition and the traits involved with closures.
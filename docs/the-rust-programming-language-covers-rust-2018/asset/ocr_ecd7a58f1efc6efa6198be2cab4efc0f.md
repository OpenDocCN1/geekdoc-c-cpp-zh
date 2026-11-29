match expression, in which we can express only one value to compare with the patterns. Also, the conditions in a series of if let, else if, and else if let arms aren’t required to relate to each other.

The code in Listing 18-1 shows a series of checks for several conditions that decide what the background color should be. For this example, we’ve created variables with hardcoded values that a real program might receive from user input.

```
src/main.rs
```rust
fn main() {
    let favorite_color: Option<&str> = None;
    let is_tuesday = false;
    let age: Result<u8, _> = "34".parse();
    if let Some(color) = favorite_color {
        println!("Using your favorite color, {}, as the background", color);
    } else if is_tuesday {
        println!("Tuesday is green day!");
    } else if let Ok(age) = age {
        if age > 30 {
            println!("Using purple as the background color");
        } else {
            println!("Using orange as the background color");
        }
    } else {
        println!("Using blue as the background color");
    }
}
```
Listing 18-1: Mixing if let, else if, else if let, and else
```

If the user specifies a favorite color ❶, that color is the background color ②. If today is Tuesday ③, the background color is green ④. If the user specifies their age as a string and we can parse it as a number successfully ⑤, the color is either purple ⑦ or orange ⑧ depending on the value of the number ⑥. If none of these conditions apply ⑩, the background color is blue ⑪. This conditional structure lets us support complex requirements. With the hardcoded values we have here, this example will print Using purple as the background color.

You can see that if let can also introduce shadowed variables in the same way that match arms can: the line if let Ok(age) = age ⑤ introduces a new shadowed age variable that contains the value inside the Ok variant. This means we need to place the if age > 30 condition ⑥ within that block: we can’t combine these two conditions into if let Ok(age) = age && age > 30. The shadowed age we want to compare to 30 isn’t valid until the new scope starts with the curly bracket.

The downside of using if let expressions is that the compiler doesn’t check exhaustiveness, whereas with match expressions it does. If we omitted the last else block ⑩ and therefore missed handling some cases, the compiler would not alert us to the possible logic bug.
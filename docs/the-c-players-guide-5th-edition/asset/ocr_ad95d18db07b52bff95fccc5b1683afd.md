```
int downButton = 0b00000010;
int controllerState = 0b01000001; // Up and Start
int isDownPressed = controllerState & downButton; // 0b00000000
```

Using & like this results in one of two possibilities: all 0's or the down button pattern. That means we could use the following to see if some controller state has a specific button pressed:

```
int downButton = 0b00000010;
int controllerState = 0b01000010; // Down and Start
bool isDownPressed = (controllerState & downButton) == downButton;
```

This result is a bool, not a bit pattern.

Finally, we can turn off a specific bit by using the & and ~ operators:

```
controllerState = controllerState & ~downButton;
```

The ~ operator will produce the inverse bit pattern, so ~downButton becomes 11111101. When combined with any other inverse, it will produce a result where most bits remain what they were but force the single bit to 0, turning it off.

All six bit-based operators have compound assignment operators: <<=, >>=, &=, |=, ^=, and ^=. These work just like += and the other compound assignment operators.

# Flags Enumerations

Remember, enumerations are integers behind the scenes but with better names for each number. Our controller problem could be well suited to an enumeration:

```
[Flags]
public enum Buttons : byte
{
    Up = 1 << 0, // 00000001
    Down = 1 << 1, // 00000010
    Left = 1 << 2, // 00000100
    Right = 1 << 3, // 00001000
    A = 1 << 4, // 00010000
    B = 1 << 5, // 00100000
    Start = 1 << 6, // 01000000
    Select = 1 << 7 // 10000000
}
```

This code uses two advanced features of enumerations: assigning numbers to each member and choosing byte as the underlying type. The first ensures that each button is correctly assigned to its specific bit. The second keeps the size to a single byte.

This code also added the [Flags] attribute, which gives enumeration values a slick ToString() representation while also stating that these values are specifically meant to be one item per bit. When single bits are used to represent bool values, they are frequently referred to as flags, and programmers will talk about bits being set or raised if it is a 1 or unset or lowered if it is a 0. With this enumeration defined, we can do stuff like this:

```
Buttons state = Buttons.Up | Buttons.A; // Indicates that Up and A are pressed.
```

With the [Flags] attribute, you can call state.ToString() and get the following output:

```
Up, A
```
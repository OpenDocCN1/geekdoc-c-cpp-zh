![](bbox=[0.285, 0.088, 0.715, 0.445])

# Figure 6.15: The Axis Mappings

The next step is to create the callback functions – functions passed as arguments to other code that is expected to call them at a given time – which we will bind to these mappings. The mappings we need functions for are MoveForward and MoveRight .

# The MoveForward and MoveRight Functions

Let's create functions for these action mappings. For simplicity's sake, we'll name the functions MoveForward and MoveRight , respectively. In FirstPawn.h , just under the line void ShiftKey(float Value); , add:

```
/** Called for forwards/backward input */
void MoveForward(float Value);

/** Called for side to side input */
void MoveRight(float Value);
```

These functions need definitions, so in FirstPawn.cpp , just under the ShiftKey function, add:
just declare a pointer, as you need to also declare and associate the variable you want it to point to. When a pointer is created, it points at a random location in memory; if you try and write something to it, you can cause all sorts of errors up to and including crashing the computer completely! Always make sure your pointers are pointing at something before doing anything with them.

```
pi@raspberry: ~ $ gcc -o myprog point.c
pi@raspberry: ~ $ ./myprog
The value of a is 5
The value of a is 6
The value of ptr_to_a is 2128327648
It stores the value 6
The address of a is 2128327648
pi@raspberry: ~ $ 
```

Above The example code shows clearly the relationship between a pointer and the actual address in memory of a variable - note that the address ofa is identical to the value of the pointer. (The actual address will probably be different when you run the code, but the pointer and the address will still have the same value.)

# Void pointers and casting

You can also define a pointer without saying what type of variable it's pointing to; this is a void pointer, written as void *. If you think about it, this makes sense; a pointer is just an address in memory, so we don't necessarily need to know what is at that memory. To use a void pointer, you need to cast
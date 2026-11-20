# 8.9.9 Bits in Numbers

Remember that we're still dealing with numbers, not just bits. Being numbers, we can use this to check for odd or even numbers with a simple & operator. Odd numbers always have a 1 in them, but even numbers do not. What does that mean? We can use `bool even = (number & 1) == 0;` to check if a value is odd or even.

This system has the same result as checking `number % 2 == 0`.

```
int number = 758;
bool even = (number & 1) == 0;
Debug.Log("number:" + number + " is even:" + even);

bool evenMod = number % 2 == 0;
Debug.Log("number:" + number + " is even:" + evenMod);
```

This returns true, quick and easy. In addition, performing checks like this happens very quickly on most CPUs. We'll want to keep this in mind for some later math tricks in C#.

# 8.9.10 Bit Shifting >> and <<

Our enum was written in the form `farmer = 0x00`, `fighter = 0x01`, through `archer = 0x08`, and so on. However, if you had many different classes, we might easily miscalculate one of the numbers. It's not too easy to remember what 37^2 is; your higher numbers turn into—rather difficult to remember—power of two values. Therefore, again bitwise operators can help here as well. We can add the `>>` and the `<<` between numbers to indicate a movement of bits.

```
enum Alignments
{
    Neutral        = 0,
    CrazyNeutral   = 1 << 0,
    NormalNeutral  = 1 << 1,
    CrazyGood      = 1 << 2,
    NormalGood     = 1 << 3,
    ReallyGood     = 1 << 4,
    CrazyEvil      = 1 << 5,
    NormalEvil     = 1 << 6,
    ReallyEvil     = 1 << 7,
    Unknown        = 1 << 8 //is this valid?
}
```

The above code is simply numbered 0–8, and if we need a ninth class, we simply add `monk = 1<<9` at the end. What does the `<<` do? It's taking the value of 1 and moving it over to the right the number of digits indicated by the number following the operator. Therefore, in the bits we start off as 1000, which is 1. Then if we look at fighter, we shift the bits 0 places, and we still get 1.

The opposite works in a similar way: `0111` or 3 turns into something else altogether when shifted one space. Looking at 3 or `011 << 1 = 0110`, which is 6. Then, `6 << 1 = 12` or `1100`, so there is a pattern! This is the same as multiplying by 2—although another useful math operation that can be done by shifting bits!

Of course, we're just looking at the little end of the value range of a 32-bit int; it's just as simple as writing out `0011 0000 0000 0000 0000 0000 0000 0000` to show 12. Shifting the values `<<` can happen many times before we run out of digits.
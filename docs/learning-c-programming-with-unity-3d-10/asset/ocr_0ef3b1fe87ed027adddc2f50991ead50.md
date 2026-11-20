This simply checks if the flag is present, and if it is then our return is true; otherwise it’s false. This can be used to check if a character, given its characterClass, can be allowed to fire a bow or pick a lock. This changes the nature of the enum that is usually intended to be fixed at a single value. Of course, it would be easy to store these as boolean values, but where’s the fun in that?

# ## 8.9.8 Bitwise Shortcuts | = and ^ =

When assigning these enums, we can shorten some of the assignments by using the same operators. If we want to assign a = a | b; we can use a |= b;. You can imagine that this is similar to a = a + b; and a += b; from Section 5.6. The same goes for a = a ^ b;, which can be replaced with a ^= b;.

# ## 8.9.9 Bits in Numbers

Remember that we’re still dealing with numbers, not just bits. Being numbers we can use this to check for odd or even numbers with a simple & operator. Odd numbers always have a 1 in them, but even numbers do not. What does that mean? We can use bool even = (number & 1) == 0 ? true : false; to check if a value is odd or even.

```
int number = 758;
bool even = (number & 1) == 0 ? true : false;
Debug.Log(even);
```

This returns true, quick and easy. In addition, performing checks like this happens very quickly on most CPUs. We’ll want to keep this in mind for some later math tricks in C#.

# ## 8.9.10 Bit Shifting >> and <<

Our enum was written in the form farmer = 0, fighter = 1, through archer = 8, and so on. However, if you had many different classes, we might easily miscalculate one of the numbers. Off the cuff, it’s not too easy to remember what 37^2 is; your higher numbers turn into rather difficult to remember the power of two values. Therefore, again bitwise operators can help here as well. We can add the >> and the << between numbers to indicate a movement of bits.

```
public enum characterClass{
	farmer = 0,
	fighter = 1<<0,/1
	bit = 1<<1,/2
	wizard = 1<<2,/4
	archer = 1<<3 //8
}
```

The above code is simply numbered 0–3, and if we need a fifth class, we simply add monk = 1<<4 at the end. What does the << do? It’s taking the value of 1 and moving it over to the right the number of digits indicated by the number following the operator. Therefore, in the bits we start off at 1000, which is 1. Then if we look at Fighter, we shift the bits 0 places, and we still get 1.

```
public enum characterClass{
	farmer = 0,//correct
	fighter = 1<<0,/1
	bit = 1<<1,/2
	wizard = 1<<2,/4
	archer = 1<<3,/8
	monk = 1<<4,//16
}
```

The opposite works in a similar way: 0011 or 3 turns into something else altogether when shifted one space. Looking at 3 or 0011 << 1 = 0110, which is 6. Then, 6 << 1 = 12 or 1100, so there
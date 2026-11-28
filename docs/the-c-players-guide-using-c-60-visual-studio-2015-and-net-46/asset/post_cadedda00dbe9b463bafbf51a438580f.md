
```
Book book = new Book("There and Back Again") {
    Author = "Bilbo Baggins", Pages = 118, WordCount = 54386 };
Console.WriteLine(nameof(Book));
Console.WriteLine(nameof(book));
Console.WriteLine(nameof(Book.Pages));
```

This results in the following output:

```
Book
book
Pages
```

Look carefully at how that works. Microsoft has gone out of its way to make sure it works in an intuitive way. For a type, it gives you the name of the type without the namespace. For the name of a variable, it gives you the name of the variable. When you access a property like Book.Pages, you get the name of the property. That syntax is special because you normally can't access a class's properties like that unless they're static properties (which this isn't).

If we update our ToString override from earlier in this section to use the nameof operator, we can make it much more resilient to changes in our code:

```
public override string ToString()
{
    return $"[{nameof(Book)}] {nameof(Title)}={Title} {nameof(Author)}={Author} " +
        $"[{nameof(Pages)}]={Pages} {nameof(WordCount)}={WordCount}]";
}
```

Now any changes to variable, property, or class names will be reflected correctly in this code.

## Bit Fields

We usually work with variables at a relatively high level, thinking of them as containers for numbers, strings, or complicated classes. Behind the scenes, though, they are essentially little containers to store a pile of bits. Every type of data that we've talked about is represented as bits.

To illustrate, let's briefly look at how a byte stores its values. Remember, a byte can hold the values 0 to 255 in a single byte, with 8 bits. These values are stored using binary counting. So the number 0 is stored with the bits 00000000, the number 1 is stored with the bits 00000001, the number 2 is stored with the bits 00000010, and so on.

There's a lot to know about counting in binary, and if you haven't had any exposure to it before, it is probably worth taking some time to learn how it works.

There are a few cases where we actually want to sort of fall back down to that low of a level, and work with individual bits and bytes. In fact, you may use this extensively in certain types of projects.

One of the popular ways of using the raw bits of data is a bit field. Let's start our discussion with a brief explanation of why people are even interested in bit fields. Let's say you're creating an online discussion board or a forum. You'll have lots of users, each with different permissions and abilities. Some people may be able to delete posts, edit posts, add comments, etc., while others may not.

Knowing what we've discussed before, we can easily imagine storing each of these values as a bool. And that gets the job done. But each bool variable takes up 1 full byte, and if you have dozens of settings per user, and millions of users, that adds up very quickly.

One popular solution to this is to have multiple Boolean values be packed into a single byte, or a single int. In one single byte, you can store eight Boolean values, with one in each bit. For each bit, a 1 represents a true value, and 0 represents a false value. Something like this:

| 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
|---|---|---|---|---|---|---|---|---|
| (Not used) | Account Suspended | Create threads | Delete others' posts | Edit others' posts | Vote on posts | Edit own posts | Create posts | |

Doing this kind of trick is actually very widespread, especially if you're talking about things like very large data sets, operating systems, and sending things across the network.

Even though we're treating our byte as a pile of Boolean values here, it is worth pointing out that as you're working with this byte, C# is going to want to present it to you as the **byte** type, or the **int** type with a specific, single value for the entire collection. The bit field above will be shown to you as the number 35. Of course, since we don't care about it as a complete number, but as a collection of Boolean values or Boolean flags, we'll need some tools to help us work with the raw bits in a bit field. Fortunately, C# has those tools built in for us, which we'll now discuss briefly.

### Bit Shift Operators

There are two operators that will take the bits in a **byte** or other integral type, and move them over a certain number of slots. These two operators are called bit shift operators. The left bit shift operator is two less than signs together (<<) while the right bit shift operator is two greater than signs together (>>). These operators look like little arrows that tell you which way the bits will be shifted.

To use the bit shift operators, you would do something like this:

```
int result = 5 >> 2; // You'd usually use the contents of a variable, instead of '5'.
```

This takes the number five, which when written in binary, looks like 00000101, and shifts all of the bits to the right by two. This results in 00000001, which is 1. Notice that as things are shifted, some bits drop off one end, which just goes away, and 0s are added to fill in empty spots on the other end.

The left bit shift operator works the same way:

```
int result = 5 << 2; // 00000101 turns into 00101000, or 20.
```

### Bitwise Logical Operators

Think back to when we first discussed the logical && and || operators. Remember that && evaluates to true if and only if both sides are true, and || evaluates to true if either side is true. There are a couple of related operators that work on bits themselves, and do a similar thing. As we look at this, think of 1 as being true, and 0 as being false.

The bitwise **and** operator is a single ampersand (&) and the bitwise **or** operator is a single vertical bar (|). These operators go down the bits, one at a time, and do an **and** or **or** operation on each bit. This will probably make more sense with an example. Imagine the two binary numbers:

```
01010101
11111111
```

If you use the bitwise **and** operator, the program will look at the first bit in each number. The top number has a 0, while the bottom one has a 1. That's like having a false and a true, which if they are combined together with **and** result in false, or a 0.

```
01010101
01111111
0
```

Then you look at the next value in each number. They are both 1, which is like having a true and a true, which when combined with `and`, would result in true, or a 1.

```
01010101
01111111
01
```

You continue down the entire sequence, doing this for each bit:

```
01010101
11111111
01010101
```

The bitwise `or` operator does the same thing, but combines the two numbers with `or` instead.

In code, these two operators look like this:

```
int a = 5; // 00000101
int b = 3; // 00000011
int combinedWithAnd = a & b; // results in 00000001, or 1.
int combinedWithOr = a | b; // results in 00000111, or 7.
```

There's a third bitwise operator that is the `exclusive or` operator. (This is sometimes called `xor`, pronounced "ex-or.") The "normal" `or` operator returns true if either of the two parts are true. This still applies where both are true. The `exclusive or` operator is only true if `exactly one` is true. If they are both true, then it evaluates to false. The exclusive or operator is the caret symbol (`^`).

Continuing on with the last code snippet, this would look like this:

```
int combinedWithXor = a ^ b; // results in 00000110, or 6.
```

One final, similar operator is the bitwise complement operator (`~`), which is a little like the `!` operator we saw when we first looked at logical operators. This takes each bit and changes it to the opposite:

```
int number = 200; // 11001000
int bitwiseComplement = ~number; // 00110111, or 55.
```

There is a compound assignment operator that you can use for all of these:

```
int number = 8;
number <<= 1; // equivalent to number = number << 1;
number >>= 1; // number = number >> 1;
number &= 32; // number = number & 32;
number |= 32; // number = number | 32;
number ^= 32; // number = number ^ 32;
```

### Enumeration Flags

While it is possible to work with the `byte`, `int`, or another type to accomplish what we've seen in this section, this kind of stuff is typically done with an enumeration in C#, to make the whole thing more readable. (Enumerations were introduced in Chapter 14.) Before we can use an enumeration for this, we must add the `Flags` attribute and assign the right values to each member of the enumeration:

```
[Flags]
public enum ForumPrivileges
```

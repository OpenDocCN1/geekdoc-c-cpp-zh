
- 2. **Don't abbreviate or remove letters.** You spend more time reading code than you do writing it, and if you must decode every variable name you encounter, you're doing yourself a disservice. What did **plrscr** (or worse, plain **ps**) stand for again? Plural scar? Plastic Scrabble? No, just *player score*. Common acronyms like *html* or *dvd* are an exception to this rule.

- 3. **Don't fret over long names.** It is better to use a descriptive name than “save characters.” With any half-decent IDE, you can use features like AutoComplete to finish long names after typing just a few letters anyway, and skipping the meaningful parts of names makes it harder to remember what it does.

- 4. **Names ending in numbers are a sign of poor names.** With a few exceptions, variables named *number1*, *number2*, and *number3*, do not distinguish one from another well enough. (If they are part of a set that ought to go together, they should be packaged that way; see Level 12.)

- 5. **Avoid generic catch-all names.** Names like *item*, *data*, *text*, and *number* are too vague to be helpful in most cases.

- 6. **Make the boundaries between multi-word names clear.** A name like *playerScore* is easier to read than *playerscore*. Two conventions among C# programmers are *camelCase* (or *lowerCamelCase*), and *PascalCase* (or *UpperCamelCase*), which are illustrated by the way their names are written. In the first, every word but the first starts with a capital letter. In the second, *all* words begin with a capital letter. The big capital letter in the middle of the word makes it look like a camel’s hump, which is why it has this name. Most C# programmers use *lowerCamelCase* for variables and *UpperCamelCase* for other things. I recommend sticking with that convention as you get started, but the choice is yours.

Picking good variable names doesn’t guarantee readable code, but it goes a long way.

| ? | Knowledge Check | Variables | 25 XP |
|---|---|---|---|

Check your knowledge with the following questions:

- 1. Name the three things all variables have.

- 2. **True/False**. Variables must always be declared before being used.

- 3. Can you redeclare a variable?

- 4. Which of the following are legal C# variable names? *answer*, *1stValue*, *value1*, *$message*, *delete-me*, *delete_me*, *PI*.

**Answers:** (1) name, type, value. (2) **True**. (3) No. (4) *answer*, *value1*, *delete_me*, *PI*.

## LEVEL 6

## THE C# TYPE SYSTEM

### Speedrun

- Types of variables and values matter in C#. They are not interchangeable.

- There are eight integer types for storing integers of differing sizes and ranges: `int`, `short`, `long`, `byte`, `sbyte`, `uint`, `ushort`, and `ulong`.

- The `char` type stores single characters.

- The `string` type stores longer text.

- There are three types for storing real numbers: `float`, `double`, and `decimal`.

- The `bool` type stores truth values (true and false) used in logic.

- These types are the building blocks of a much larger type system.

- Using `var` for a variable's type tells the compiler to infer its type from the surrounding code, so you do not have to type it out. (But it still has a specific type.)

- The `Convert` class helps convert one type to another.

In C#, types of variables and values matter (and must match), but we only know about two types so far. In this level, we will introduce a diverse set of types we can use in our programs. These types are called *built-in* or *primitive types*. They are building blocks for more complex types that we will see later.

## REPRESENTING DATA IN BINARY

### Why do types matter so much?

Every piece of data you want to represent in your programs must be stored in the computer’s circuitry, limited to only the 1’s and 0’s of binary. If we’re going to store a number, we need a scheme for using `bits` (a single 1 or 0) and `bytes` (a group of 8 bits and the standard grouping size of bits) to represent the range of possible numbers we want to store. If we’re going to represent a word, we need some scheme for using the bits and bytes to represent both letters and sequences (strings) of letters. More broadly, *anything* we want to represent in a program requires a scheme for expressing it in binary.

Each type defines its own rules for representing values in binary, and different types are not interchangeable. You cannot take bits and bytes meant to represent an integer and reinterpret those bits and bytes as a string and expect to get meaning out of it. Nor can you take bits and bytes meant to represent text and reinterpret them as an integer and expect it to be meaningful. They are not the same. There’s no getting around it.

That doesn’t mean that each type is a world unto itself that can never interact with the other worlds. We can and will convert from one type to another frequently. But the costs associated with conversion are not free, so we do it conscientiously rather than accidentally.

Notably, C# does not invent entirely new schemes and rules for most of its types. The computing world has developed schemes for common types like numbers and letters, and C# reuses these schemes when possible. The physical hardware of the computer also uses these same schemes. Since it is baked into the circuitry, it can be fast.

The specifics of these schemes are beyond this book’s scope, but let’s do a couple of thought experiments to explore.

Suppose we want to represent the numbers 0 through 10. We need to invent a way to describe each of these numbers with only 0’s and 1’s. Step 1 is to decide how many bits to use. One bit can store two possible states (0 and 1), and each bit you add after that doubles the total possibilities. We have 11 possible states, so we will need at least 4 bits to represent all of them. Step 2 is to figure out which bit patterns to assign to each number. 0 can be 0000. 1 can be 0001. Now it gets a little more complicated. 2 is 0010, and 3 is 0011. (We’re counting in binary if that happens to be familiar to you.) We’ve used up all possible combinations of the two bits on the right and need to use the third bit. 4 is 0100. 5 is 0101, and so on, all the way to 10, which is 1010. We have some unused bit patterns. 1011 isn’t anything yet. We could go all the way up to 15 without needing any more bits.

We have one problem: the computer doesn’t deal well with anything smaller than full bytes. Not a big deal; we’ll just use a full byte of eight bits.

If we want to represent letters, we can do a similar thing. We could assign the letter A to 01000001, B to 01000010, and so on. (C# actually uses two bytes for every character.)

If we want to represent text (a string), we can use our letters as a building block. Perhaps we could use a full byte to represent how many letters long our text is and then use two bytes for each letter in the word. This is tricky because short words need to use fewer bytes than longer words, and our system has to account for that. But this would be a workable scheme.

We don’t have to invent these schemes for types ourselves, fortunately. The C# language has taken care of them for us. But hopefully, this illustrates why we can’t magically treat an integer and a string as the same thing. (Though we will be able to convert from one type to another.)

## INTEGER TYPES

Let’s explore the basic types available in a C# program, starting with the types used to represent integers. While we used the int type in the previous level, there are eight different types for working with integers. These eight types are called integer types or integral types. Each uses a different number of bytes, which allow you to store bigger numbers using more memory or store smaller numbers while conserving memory.

The int type uses 4 bytes and can represent numbers between roughly -2 billion and +2 billion. (The specific numbers are in the table below.)

In contrast, the **short** type uses 2 bytes and can represent numbers between about -32,000 and +32,000. The **long** type uses 8 bytes and can represent numbers between about -9 quintillion and +9 quintillion (a quintillion is a billion billion).

Their sizes and ranges tell you when you might choose **short** or **long** over **int**. If memory is tight and a **short**'s range is sufficient, you can use a **short**. If you need to represent numbers larger than an **int** can handle, you need to move up to a **long**, even at the cost of more bytes.

The **short**, **int**, and **long** types are *signed* types; they include a positive or negative sign and store positive and negative values. If you only need positive numbers, you could imagine shifting these ranges upward to exclude negative values but twice as many positive values. This is what the *unsigned* types are for: **ushort**, **uint**, and **ulong**. Each of these uses the same number of bytes as their signed counterpart, cannot store negative numbers, but can store twice as many positive numbers. Thus **ushort**'s range is 0 to about 65,000, **uint**'s range is 0 to about 4 billion, and **ulong**'s range is 0 to about 18 quintillion.

The last two integer types are a bit different. The first is the **byte** type, using a single byte to represent values from 0 to 255 (unsigned). While integer-like, the **byte** type is more often used to express a byte or collection of bytes with no specific structure (or none known to the program). The **byte** type has a signed counterpart, **sbyte**, representing values in the range -128 to +127. The **byte** type is not used very often but makes the set complete.

The table below summarizes this information.

| Name | Bytes | Allow Negatives | Minimum | Maximum |
| :--- | :--- | :--- | :--- | :--- |
| **byte** | 1 | No | 0 | 255 |
| **short** | 2 | Yes | -32,768 | 32,767 |
| **int** | 4 | Yes | -2,147,483,648 | 2,147,483,647 |
| **long** | 8 | Yes | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| **sbyte** | 1 | Yes | -128 | 127 |
| **ushort** | 2 | No | 0 | 65,535 |
| **uint** | 4 | No | 0 | 4,294,967,295 |
| **ulong** | 8 | No | 0 | 18,446,744,073,709,551,615 |

## Declaring and Using Variables with Integer Types

Declaring variables of these other types is as simple as using their type names instead of **int** or **string**, as we have done before:

```
byte aSingleByte = 34;
aSingleByte = 17;

short aNumber = 5039;
aNumber = -4354;

long aVeryBigNumber = 395948428569;
aVeryBigNumber = 13;
```

In the past, we saw that writing out a number directly in our code creates an **int** literal. But this brings up an interesting question. How do we create a literal that is a **byte** literal or a **ulong** literal?

For things smaller than an **int**, nothing special is needed to create a literal of that type:

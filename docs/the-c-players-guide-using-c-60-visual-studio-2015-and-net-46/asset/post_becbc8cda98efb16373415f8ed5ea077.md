
![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_52_0.png)

We then use the assignment operator to take the value inside of a and copy it to b:

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_52_1.png)

Finally, on the last line we assign a completely new value to a:

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_52_2.png)

If we printed out a and b, we would see that a is -3 and b is 5 by the time this code is finished.

## How Data is Stored

Before we move into a discussion about the C# type system, we need to understand a little about how information is stored on a computer. This is a key part of what drives the need for types in the first place. It is important to remember that computers only work with 1's and 0's. (Technically, they're tiny electric pulses or magnetic fields that can be in one of two states which we label 1 and 0, but you don't need to worry too much about that unless you want to make hardware.)

A single 1 or 0 is called a bit, and a grouping of eight of them is called a byte. If we do the math, this means that a single byte can store up to a total of 256 different states.

To get more states than this, we need to put multiple bytes together. For instance, two bytes can store 65,536 possible states. Four bytes can store over 4 billion states, and eight bytes combined can store over 18 quintillion possible states.

But we need a way to take all of these states and make sense out of them. This is what the type system is for. It defines how many bytes we need to store different things, and how those bits and bytes will be interpreted by the computer, and ultimately, the user.

For example, let's say we want to store letters. Modern systems tend to use two bytes to store letters. Programmers have assigned each letter a specific pattern of bits. For instance, we assign the capital letter 'A' to the bit pattern 00000000 01000001. 'B' is one up from that: 00000000 01000010. Because we're using two bytes, we have 65,536 different possibilities. That's enough to store every symbol in every language that is currently spoken on Earth, including many ancient languages, and still have room for a plethora of random extra characters.

For different types of data, we interpret the underlying bits and bytes in a different way. The int type that we were using earlier works like this. The int type uses four bytes. For brevity, in this discussion, I'm leaving off the first three bytes, which contain all zeros. The value 0 is represented with the bit pattern 00000000. The value 1 is represented with the bit pattern 00000001. 2 is represented with 00000010. 3 is 00000011. This is basically counting in a base two numbering system. (If you don't already know about counting in base two, often called binary, it is worth taking a detour to the Internet to check it out.)

Other types will use their bits and bytes in other ways. We won't get into the specifics about how they all work, as that's really beyond the scope of this book. I'll just point out that the way C# interprets bits and bytes fits in with the standard methods of storing information that nearly every programming language and computer use.

## Good Variable Names

Before we wrap up here, I want to take a minute and explain some things about naming variables. There's a lot of debate in the programming world about the specifics of what makes a variable name good. Not everyone agrees. But I'm going to give you the rules I try to follow, which you'll discover is pretty typical, and not too far off from what most experienced programmers do.

The purpose of a variable name is to give a human-readable label for the box that you intend to put stuff in. It should make it obvious so that anyone who stumbles across the variable can instantly know what information it's supposed to contain.

It's easy to write code. It's hard to write code that you can actually go back and read and understand. Like comments, good variable names are an absolutely critical part of writing readable code, and it's not something that can be ignored.

- **Rule #1: Meet C#'s Requirements.** C# has a few requirements for variable names. All variable names have to start with a letter (a-z or A-Z) or the underscore ( '_' ) character, and can then contain any number of other letters, numbers, or the underscore character. You also cannot name a variable the same thing as one of the reserved keywords that C# defines. These keywords are highlighted in blue in Visual Studio, but includes things like namespace, int, and public. If you don't, your program won't compile, so this rule is mandatory.

- **Rule #2: Variable names should describe the stuff you intend on putting in it.** If you are putting a player's score in it, call it score, or playerScore, or even plrscr if you have to, but don't call it jambalaya, p, or monkey. But speaking of plrscr...

- **Rule #3: Don't abbreviate or remove letters.** Looking at the example of plrscr, you can tell that it resembles 'player score.' But if you didn't already know, you'd have to sit there and try to fill in the missing letters. Is it 'plural scar,' or 'plastic scrabble'? Nope, it is 'player score.' You just have to sit there and study it. The one exception to this rule, and that is with common abbreviations or acronyms. HTML is fine.

- **Rule #4: A good name will usually be kind of long.** In math, we usually use single letters for variable names. In programming, you usually need more than that to accurately describe what you're trying to do. In most cases, you'll probably have at least three letters. Often, it is 8 to 16. Don't be afraid if it gets longer than that. It's better to be descriptive than to 'save letters.'

- Rule #5: If your variables end with a number, you probably need a better name. If you've got count1 and count2, there's probably a better name for them. (Or perhaps an array, which we'll talk about later.)

- Rule #6: "data", "text", "number", and "item" are usually not descriptive enough. For some reason, people seem to fall back to these all the time. They're OK, but they're just not very descriptive. It's best to come up with something more precise in any situation where you can.

- Rule #7: Make the words of the variable name stand out from each other. This is so it is easier to read a variable name that is composed of multiple words. playerScore (with a capital 'S') and player_score are both more readable than playerscore. My personal preference is the first, but both work.

## Try It Out!

Variables Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

- 1. Name the three things all variables have.
- 2. True/False. You can use a variable before it is declared.
- 3. How many times must a variable be declared?
- 4. Out of the following, which are legal variable names? answer, 1stValue, value1, $message, delete-me, delete_me, PI.

Answers: (1) name, type, value. (2) False. (3) 1. (4) answer, value1, delete_me, PI.

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_55_0.png)

## The C# Type System

> **In a Nutshell**
> - It is important to understand the C# type system. There are several built-in types that are discussed here, including:
>   - Integral types (**int**, **short**, **long**, **byte**, **sbyte**, **uint**, **ushort**, **ulong**, and **char**) which store integers with various ranges.
>   - Floating point types (**float**, **double**, **decimal**) that store floating point numbers with various levels of precision and range.
>   - The **bool** type which stores truth values (**true**/**false**).
>   - The **string** type which stores text.
>   - Other types will be discussed in future chapters.

## An Introduction to the Type System

Now that we understand a bit about how the computer stores information and how raw bits and bytes are interpreted, we can begin to look at the *C#* type system from a broader perspective.

In *C#*, there are tons of types that have been defined for you. In addition, as you go through this book, you'll see that *C#* gives you the option to create and use your own types.

In this introduction to types, we will cover all of the *primitive types*, or *built-in types*. These are types that the *C#* compiler knows a whole lot about. The language itself makes it easy to work with these types because they are so common. We're going to cover a lot of ground, so as you read this, remember that you don't need to master it all in one reading. Get a feel for what types are available, and come back for the details later.

## The int Type

We already saw the **int** type in the last chapter, but it is worth a little more detail here to start off our discussion on types. The **int** type uses 4 bytes (32 bits) to keep track of integers. In the math world,

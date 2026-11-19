
The space between the 5 and the . is required here because without it Scala thinks you want a Double. Instead of spacing this out, you can put the 5 in parentheses.

So when you type in 5+6, Scala sees a call to the method + on the object 5 with one argument of 6. We get to use the short form simply because Scala allows both the dot and the parentheses to be optional in cases like this.

## 3.3 Other Basic Types

Not everything in Scala is a number. There are other non-numeric types in Scala which also have literals. We will start simple and move up in complexity. Perhaps the simplest type in Scala is the Boolean type. Objects of the Boolean type are either true or false and those are also valid literals for Booleans.

```scala
scala> true
res9: Boolean = true
```

```scala
scala> false
res10: Boolean = false
```

We will see a lot more on Booleans and what we can do with them in chapter 4 when we introduce Boolean logic.

Another type that is not explicitly numeric is the Char type. This type is used to represent single characters. We can make character literals by placing the character inside single quotes like we see here.

```scala
scala> 'a'
res1: Char = a
```

The way that computers work, all character data is really numbers and different numbers correspond to different characters. We can find out what numeric value is associated with a given character by using the toInt method. As you can see from the line below, the lowercase "a" has a numeric value of 97.

```scala
scala> 'a'.toInt
res1: Int = 97
```

Because characters have numeric values associated with them, we can also do math with them. When we do this, Scala will convert the character to its numeric value as an Int and then do the math with the Int. The result will be an Int, as seen in this example.

```scala
scala> 'a'+1
res12: Int = 98
```

In the last section you might have noticed that the Int type has a method called toChar. We can use that to get back from an integer value to a character. You can see from the following example that when you add 1 to 'a' you get the logical result of 'b'.

```scala
scala> ('a'+1).toChar
res13: Char = b
```

An object of the Char type can only be a single character. If you try to put more than one character inside of single quotes you will get an error. It is also an error to try to make a Char with empty single quotes. However, there are lots of situations when you want to be able to represent many characters, or even zero characters. This includes words, sentences, and many other things. For this there is a different type called a String. String literals are formed by putting zero or more characters inside of double quotes like we see in this example.

```scala
scala> "Scala is a programming language"
res14: java.lang.String = Scala is a programming language
```

Notice that the type is listed as java.lang.String. Scala integrates closely with Java and uses some of the Java library elements in standard code. It also allows you to freely call code from the Java libraries. The type String has a full name of java.lang.String, but Scala will automatically provide the java.lang part so we will generally leave it out.

Certain operations that look like mathematical operations are supported for Strings. For example, when you use + with Strings, it does string concatenation. That is to say it gives back a new string that is the combined characters of the two that are being put together as shown here:

```scala
scala> "abc"+"def"
res15: java.lang.String = abcdef
```

This type of operation works with other types as well. This example shows what happens when we concatenate a String with an Int. The Int is converted to a String, using the toString method, and normal string concatenation is performed.

```scala
scala> "abc"+123
res16: java.lang.String = abc123
```

This works whether the String is the first or second argument of the +.

```scala
scala> 123+"abc"
res17: java.lang.String = 123abc
```

In addition to concatenation, you can multiply a string by an integer and you will get back a new string that has the original string repeated the specified number of times.

```scala
scala> "abc"*6
res18: String = abcabcabcabcabcabc
```

This can be helpful for things such as padding values with the proper number of spaces to make a string a specific length. You can do this by "multiplying" the string " " by the number of spaces you need.

There are other types that are worth noting before we move on. One is the type Unit. The Unit type in Scala basically represents a non-value or a meaningless value. The equivalent in many other languages is called void. We have actually seen an example of code that uses Unit. The first program we saw in chapter 2 used a function called println. When we called println Scala did something, but did not give us back a value. This is what happens when we type in an expression that gives us back a value of Unit in the REPL.

The last type in Scala that we will deal with here is a grouping of different types called a TUPLE. A tuple is a sequence of a specified number of specific types. It is basically, a collection of values that is strict about how many and what type of values it has. We can make tuples in Scala by simply putting values in parentheses and separating them with commas as seen in the following examples.

```scala
scala> (5,6,7)
res19: (Int, Int, Int) = (5,6,7)
```

```scala
scala> ("book",200)
res20: (java.lang.String, Int) = (book,200)
```

```scala
scala> (5,7,8,'f',"a string")
res21: (Double, Int, Char, java.lang.String) = (5.7,8,f,a string)
```

The tuples in Scala provide a simple way of dealing with multiple values in a single package and they will come up occasionally through the book. Note that the way we express a tuple type in Scala is to put the types of the values of the tuple in parentheses with commas between them, just like we do with the values to make a tuple object.

Tuples with only two elements can have special meanings in some parts of Scala. For that reason, there is an alternate syntax you can use to define these. If you put the token -> between two values, it will produce a 2-tuple with those values. Consider the following example.

```scala
scala> 3 -> "three"
res22: (Int, java.lang.String) = (3,three)
```

The -> will only produce tuples with two elements though. If you try using it with more than two elements you can get interesting results.

```scala
scala> 4 -> 5 -> 6
res23: ((Int, Int), Int) = ((4,5),6)
```

So if you want tuples with more than two elements, stick with the parentheses and comma notation.

Once you have a tuple, there are two ways to get things out of them. The first is to use methods named .1, .2, .3, etc. So using res21 from above we can do the following.

```scala
scala> res21._1
res24: Double = 5.7
```

```scala
scala> res21._3
res25: Char = f
```

The challenge with this method is that method names like .1 are not very informative and can make code difficult to read. We will see an alternative approach in section 3.7 that requires a bit more typing, but can produce more readable code.

## 3.4 Back to the Numbers

Depending on how much you played around with the topics in section 3.1 you might or might not have found some interesting surprises where things behaved in ways that you were not expecting. Consider the following:

```scala
scala> 1500000000+1500000000
res0: Int = -1294967296
```

Mathematicians would consider this to be an error. It is actually a reflection of the way that numbers are implemented on computers. The details of this implementation can impact how your programs work, so it is worth taking a bit of time to discuss it.

At a fundamental level, all information on computers is represented with numbers. We saw this with the characters being numbers. On modern computers all these numbers are represented in BINARY, or base two. The electronics in the computer alternate between two states that represent 1 or 0 or on or off. Collections of these represented numbers. A single value of either a 0 or a 1 is called a BIT. It is a single digit in a binary number. The term BYTE refers to a grouping of 8 bits, which can represent 256 different numbers. In Scala these will be between -128 and 127. To understand this, we need to do a little review of how binary numbers work.

You have likely spent your life working with decimal numbers, or base ten. In this system, there are ten possible values for each digit: 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9. Digits in different positions represent different powers of ten. So the number 365 is really 3×10²+6×10¹+5×10⁰. There is nothing particularly unique about the base ten other than perhaps it relates well to the number of digits on human hands. You can just as well use other bases in which case you need an appropriate number of symbols for each digit and each position represents a power of that base.

Binary uses a base of two. For this we only need two different digits: 0 and 1. This is convenient on computers where the electronics can efficiently represent two states. The different positions represent powers of two: 1, 2, 4, 8, 16, 32, ... So the number 110101=32+16+4+1=53. This example shows how you can convert from binary to decimal. Simply add together the powers of two for which the bits are one. A byte stores eight bits that would represent powers of two from 128 down to 1. The word "would" is used here because there is a significant nuance to this dealing with negative numbers that we will discuss shortly.

There are two basic approaches to converting from decimal to binary. One involves repeated subtraction of powers of two while the other involves repeated division by two. We will start with the first one and use the value 296 in decimal for the conversion. We start by finding the largest power of 2 that is smaller than our value. In this case it is 256 = 2⁸. So we will have a one in the 2⁸ position or the 9ᵗʰ digit.¹ Now we subtract and get 296 − 256 = 40 and repeat. The largest power of 2 smaller than 40 is 32 = 2⁵. So the digits for 2⁷ and 2⁶ are 0. Subtract again to get 40 − 32 = 8. We now have 8 = 2³ so the final number in binary is 100101000. This procedure is written out the way you might actually do it in figure 3.1.

The other approach is a bit more algorithmic in nature and is probably less prone to error. It works based on the fact that in binary, multiplying and dividing by 2 moves the "binary point" the same way that multiplying or dividing by 10 moves the decimal point in the decimal number system. The way it works is you look at the number and if it is odd you write a 1. If it is even you write a 0. Then you divide the number by 2, throwing away any remainder or fractional part, and repeat with each new digit written to the left of those before it. Do this until you get to 0. You can also think of this as just dividing by two repeatedly and writing the remainder as a bit in the number with the quotient being what you keep working with.

The number 296 is even so we start off by writing a 0 and divide by 2 to get 148. That is also even so write another 0. Divide to get 74. This is also even so write another 0. Divide to get 37. This is odd so write a 1. Divide to get 18, which is even so you write a

¹Remember that the first digit is 2⁰ = 1.

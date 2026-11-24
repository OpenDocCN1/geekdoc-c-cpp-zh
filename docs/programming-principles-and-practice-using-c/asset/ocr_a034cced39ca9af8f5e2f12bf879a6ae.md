man
panama
plan

We didn't like the repetition, so we eliminated it using that test. What does the test do? It looks to see if the previous word we printed is different from the one we are about to print (words[i-1]!=words[i]) and if so, we print that word; otherwise, we do not. Obviously, we can't talk about a previous word when we are about to print the first word (i==0), so we first test for that and combine those two tests using the || (or) operator:

```
if (i==0 || words[i-1]!=words[i]) // is this a new word?
```

Note that we can compare strings. We use != (not equals) here; == (equals), < (less than), <= (less than or equal), > (greater than), and >= (greater than or equal) also work for strings. The <, >, etc. operators use the usual lexicographical ordering, so "Ape" comes before "Apple" and "Chimpanzee".

# TRY THIS

Write a program that "bleeps" out words that you don't like; that is, you read in words using cin and print them again on cout. If a word is among a few you have defined, you write out BLEEP instead of that word. Start with one "disliked word" such as

```
string disliked = "Broccoli";
```

When that works, add a few more.

# 4.7 Language features

The temperature and dictionary programs used most of the fundamental language features we presented in this chapter: iteration (the for-statement and the while-statement), selection (the if-statement), simple arithmetic (the ++ and += operators, comparisons and logical operators (the ==, ==, and || operators), variables, and functions (e.g., main(), sort(), and size()). In addition, we used standard library facilities, such as vector (a container of elements), cout (an output stream), and sort() (an algorithm).

If you count, you'll find that we actually achieved quite a lot with rather few features. That's the ideal: Each programming language feature exists to express a fundamental idea, and we can combine them in a huge (really, infinite) number of ways


```
Token t2; // t2 is another Token
t2.kind = '8'; // we use the digit 8 as the "kind" for numbers
t2.value = 3.14;
```

We use the member access notation, object_name.member_name, to access a member. You can read t1.kind as "t1's kind" and t2.value as "t2's value." We can copy Tokens just as we can copy ints:

```
Token tt = t1; // copy initialization
if (tt.kind != t1.kind) error("impossible!");
t = t2; // assignment
cout << t.value; // will print 3.14
```

Given Token, we can represent the expression (1.5+4)*11 using seven tokens like this:

| ( | 8 | + | 8 | ) | * | 8 |
|---|---|---|---|---|---|---|
| 1.5 | | | 4 | | | 11 |

Note that for simple tokens, such as +, we don't need its value, so we don't use its value member. We needed a character to mean "number" and picked '8' just because '8' obviously isn't an operator or a punctuation character. Using '8' to mean "number" is a bit cryptic, but it'll do for now.

Token is an example of a C++ user-defined type. A user-defined type can have member functions (operations) as well as data members. For Token, we don't need to define functions because default ways of reading and writing members of a simple user-defined type are provided.

```
class Token {
public:
char kind; // what kind of token
double value; // for numbers: a value
};
```

We can now initialize ("construct") Token objects. For example:

```
Token t1 ('+'); // initialize t1 so that t1.kind = '+'
Token t2 ('8', 11.5); // initialize t2 so that t2.kind = '8' and t2.value = 11.5
```

For more about initializing class objects, see §9.4.2 and §9.7.

## 6.3.4 Using tokens

So, maybe now we can complete our calculator! However, maybe a small amount of planning ahead would be worthwhile. How would we use Tokens in the calculator? We can read input into a vector of Tokens:

```
Token get_token(); // function to read a token from cin
vector<Token> tok; // we'll put the tokens here

int main()
{
    while (cin) {
        Token t = get_token();
        tok.push_back(t);
    } // ...
}
```

Now we can read an expression first and evaluate later. For example, for 11*12, we get

| '8' | '*' | '8' |
|---|---|---|
| 11 | | 12 |

We can look at that to find the multiplication and its operands. Having done that, we can easily perform the multiplication because the numbers 11 and 12 are stored as numeric values and not as strings.

Now let's look at more complex expressions. Given 1+2*3, tok will contain five Tokens:

| '8' | '+' | '8' | '*' | '8' |
|---|---|---|---|---|
| 1 | | 2 | | 3 |

Now we could find the multiply by a simple loop:

```
for (int i= 0; i<tok.size(); ++i) {
    if (tok[i].kind=="*") { // if we found a multiply!
        double d = tok[i-1].value*tok[i+1].value; // now what?
    }
}
```

Yes, but now what? What do we do with that product d? How do we decide in which order to evaluate the sub-expressions? Well, + comes before * so we can’t just evaluate from left to right. We could try right-to-left evaluation! That wouldn’t work for 1+2*3 but not for 1*2+3. Worse still, consider 1+2*3+4. This example has to be evaluated “inside out”, 1+(2+3)*4. And how will we handle parentheses, as we eventually will have to do? We seem to have hit a dead end. We need to back off, stop programming for a while, and think about how we read and understand an input string and evaluate it as an arithmetic expression.

So, this first enthusiastic attempt to solve the problem (writing a calculator) ran out of steam. That’s not uncommon for first tries, and it serves the important role of helping us understand the problem. In this case, it even gave us the useful notion of a token, which itself is an example of the notion of a <name,value> pair that we will encounter again and again. However, we must always make sure that such relatively thoughtful and unplanned “coding” doesn’t steal too much time. We should do very little programming before we have done at least a bit of analysis (understanding the problem) and design (deciding on an overall structure of a solution).

## TRY THIS

On the other hand, why shouldn’t we be able to find a simple solution to this problem? It doesn’t seem to be all that difficult. If nothing else, trying would give us a better appreciation of the problem and the eventual solution. Consider what you might do right away. For example, look at the input 12.5+42. We could tokenize that, decide that the expression was simple, and compute the answer. That may be a bit messy, but straightforward, so maybe we could proceed in this direction and find something that’s good enough! Consider what to do if we found both a + and a * in the line 2+3*4. That too can be handled by “brute force.” How would we deal with a complicated expression, such as 1+2*3*4*5+6*(7–8))? And how would we deal with errors, such as 2+*3 and 2&3? Consider this for a while, maybe doodling a bit on a piece of paper trying to outline possible solutions and interesting or important input expressions.

## 6.3.5 Back to the drawing board

Now, we will look at the problem again and try not to dash ahead with another half-baked solution. One thing that we did discover was that having the program (calculator) evaluate only a single expression was tedious. We would like to be able to compute several expressions in a single invocation of our program; that is,

```
while (not_finished) {
    read_a_line
    calculate     // do the work
    write_result
}
```

Clearly this is a complication, but when we think about how we use calculators, we realize that doing several calculations is very common. Could we let the user invoke our program several times to do several calculations? We could, but program startup is unfortunately (and unreasonably) slow on many modern operating systems, so we'd better not rely on that.

As we look at this pseudo code, our early attempts at solutions, and our examples of use, several questions – some with tentative answers – arise:

- 1. If we type in 45+5/7, how do we find the individual parts 45, +, 5, /, and 7 in the input? (Tokenize!)
- 2. What terminates an input expression? A newline, of course! (Always be suspicious of "of course": "of course" is not a reason.)
- 3. How do we represent 45+5/7 as data so that we can evaluate it? Before doing the addition we must somehow turn the characters 4 and 5 into the integer value 45 (i.e., 4*10+5). (So tokenizing is part of the solution.)
- 4. How do we make sure that 45+5/7 is evaluated as 45+(5/7) and not as (45+5)/7?
- 5. What's the value of 5/?? About .71, but that's not an integer. Based on experience with calculators, we know that people would expect a floating-point result. Should we also allow floating-point inputs? Sure!
- 6. Can we have variables? For example, could we write
    ```
    v=7
    m=9
    v*m
    ```

Good idea, but let's wait until later. Let's first get the basics working.

Possibly the most important decision here is the answer to question 6. In §7.8, you'll see that if we had said yes we'd have almost doubled the size of the initial project. That would have more than doubled the time needed to get the initial version running. Our guess is that if you really are a novice, it would have at least quadrupled the effort needed and most likely pushed the project beyond your patience. It is most important to avoid “feature creep” early in a project. Instead, always first build a simple version, implementing the essential features only. Once you have something running, you can get more ambitious. It is far easier to build a program in stages than all at once. Saying yes to question 6 would have had yet another bad effect: it would have made it hard to resist the temptation to add further “neat features” along the line. How about adding the usual mathematical functions? How about adding loops? Once we start adding “neat mathematics” it is hard to stop.

From a programmer’s point of view, questions 1, 3, and 4 are the most bothersome. They are also related, because once we have found a 45 or a +, what do we do with them? That is, how do we store them in our program? Obviously, tokenizing is part of the solution, but only part.

What would an experienced programmer do? When we are faced with a tricky technical question, there often is a standard answer. We know that people have been writing calculator programs for at least as long as there have been computers taking symbolic input from a keyboard. That is at least for 50 years. There has to be a standard answer! In such a situation, the experienced programmer consults colleagues and/or the literature. It would be silly to barge on, hoping to beat 50 years of experience in a morning.

## 6.4 Grammars

There is a standard answer to the question of how to make sense of expressions: first input characters are read and assembled into tokens (as we discovered). So if you type in

```
45+11.5/7
```

the program should produce a list of tokens representing

- 45
- +
- 11.5
- /
- 7

A token is a sequence of characters that represents something we consider a unit, such as a number or an operator.

After tokens have been produced, the program must ensure that complete expressions are understood correctly. For example, we know that 45+11.5/7 means


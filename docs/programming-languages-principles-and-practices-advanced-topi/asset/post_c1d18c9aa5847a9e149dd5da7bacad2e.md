
Similarly, by rules 15, 9, 5, 17, and 16,

```
<b := a * 4 | { a = 5 } => <>b := 5 * 4 | { a = 5 } =>>
<>b := 20 | { a = 5 }=> >{a = 5} & (b = 20) = {a = 5, b = 20}>
```

Thus, by rule 18,

```
<b := a * 4; a := b - 5 | { a = 5 } =>>
<=a := b - 5 | { a = 5, b = 20}>
```

Finally, by a similar application of the rules, we get:

```
<a := b - 5 | { a = 5, b = 20} =>>
<= := 20 - 5 | { a = 5, b = 20} =>>
<=a := 15 | { a = 5, b = 20} =>>
{a = 5, b = 20} & {a = 15, b = 20}
```

and the program reduces to the environment {a = 15, b = 20}.

### 12.2.4 Control

It remains to add the if- and while statements to our sample language, with the following abstract syntax:

```
S -> "if" E "then" L1 "else" L2 "fi"
|"while" E "do" L "od"
```

Reduction rules for if statements are the following:

```
(20)
<E | Env => <>E | Env>
---------------------------------------
<if E then L1 else L2 fi | Env =>>
<if E then L1 else L2 fi | Env>
```

```
(21)
V > 0
---------------------------------------
<if V then L1 else L2 fi | Env => <>L1 | Env>
```

```
(22)
V <= 0
---------------------------------------
<if V then L1 else L2 fi | Env => <>L2 | Env>
```

Reduction rules for while statements are as follows:

```
(23)
<E | Env => <>V | Env>, V <= 0
---------------------------------------
<while E do L od | Env => Env>
```

```
(24)
<E | Env => <>V | Env>, V > 0
---------------------------------------
<while E do L od | Env => <>L; while E do L od | Env>
```

Note that the last rule is recursive. It states that if, given environment Env, the expression E evaluates to a positive value, then execution of the while-loop under Env reduces to an execution of L, followed by the execution of the same while-loop all over again.

As an example, let us reduce the while statement of the program

```
n := 0 - 3;
if n then i := n else i := 0 - n fi;
fact := 1;
while i do
  fact := fact * i;
  i := i - 1
od
```

to its environment value. The environment at the start of the while-loop is {n = -3, i = 3, fact = 1}. Since << {n = -3, i = 3, fact = 1} >> <3| {n = -3, i = 3, fact = 1} |> and 3 > 0, rule 24 applies, so by rule 18 we must compute the environment resulting from the application of the body of the loop to the environment {n = -3, i = 3, fact = 1}:

```
<fact := fact * i| {n = -3, i = 3, fact = 1}> =>
<fact := 1 * i| {n = -3, i = 3, fact = 1}> =>
<fact := 1 * 3| {n = -3, i = 3, fact = 1}> =>
<fact := 3| {n = -3, i = 3, fact = 1}> =>
{n = -3, i = 3, fact = 3}
```

and

```
<i:= i - 1| {n = -3, i = 3, fact = 1}> =>
<i:= 3 - 1| {n = -3, i = 3, fact = 3}> =>
<i:= 2| {n = -3, i = 3, fact = 3}> =>
{n = -3, i = 2, fact = 3}
```

so

```
<while i do ... od| {n = -3, i = 3, fact = 1}> =>
<fact := fact * i; i:= i - 1; while i do ... od| {n = -3, i = 3, fact = 1}> =>
<i:= i - 1, while i do ... od| {n = -3, i = 3, fact = 3}> =>
<while i do ... od| {n = -3, i = 2, fact = 3}>
```

Continuing in this way, we get:

```
<while i do ... od| {n = -3, i = 2, fact = 3}> =>
<while i do ... od| {n = -3, i = 1, fact = 6}> =>
<while i do ... od| {n = -3, i = 0, fact = 6}> =>
{n = -3, i = 0, fact = 6}
```

so the final environment is {n = -3, i = 0, fact = 6}.

## 12.3 Denotational Semantics

Denotational semantics use functions to describe the semantics of a programming language. A function describes semantics by associating semantic values to syntactically correct constructs. A simple example of such a function is a function that maps an integer arithmetic expression to its value, which we could call the Val function:

```
Val : Expression -> Integer
```

For example, Val(2 + 3 * 4) = 14 and Val((2 + 3) * 4) = 20. The domain of such a semantic function such as Val is a syntactic domain. In the case of Val, it is the set of all syntactically correct integer arithmetic expressions. The range of a semantic function is a semantic domain, which is a mathematical structure. In the case of Val, the set of integers is the semantic domain. Since Val maps the syntactic construct 2 + 3 * 4 to the semantic value 14, 2 + 3 * 4 is said to denote the value 14. This is the origin of the name denotational semantics.

A second example may be useful before we give denotational semantics for our sample language from Section 12.1. In many programming languages a program can be viewed as something that receives input and produces output. Thus, the semantics of a program can be represented by a function from input to output, and a semantic function for programs would look like this:

P : Program → (Input → Output)

The semantic domain to which P maps programs is a set of functions, namely, the functions from Input to Output, which we represent by Input → Output, and the semantic value of a program is a function. For example, if P represents the C program

```
main()
{
    int x;
    scanf("%d",&x);
    printf("%d\n",x);
    return 0;
}
```

that inputs an integer and outputs the same integer, then P denotes the identity function f from integers to integers: P(p) = f, where f: Integer → Integer is given by f(x) = x.

Very often semantic domains in denotational descriptions will be function domains, and values of semantic functions will be functions themselves. To simplify the notation of these domains, we will often assume that the function symbol “→” is right associative and leave off the parentheses from domain descriptions. Thus,

P : Program → (Input → Output)

becomes:

P : Program → Input → Output

In the following, we will give a brief overview of a denotational definition of the semantics of a programming language and then proceed with a denotational definition of our sample language from Section 12.1. A denotational definition of a programming language consists of three parts:

- 1. A definition of the syntactic domains, such as the sets Program and Expression, on which the semantic functions act
- 2. A definition of the semantic domains consisting of the values of the semantic functions, such as the sets Integer and Integer → Integer
- 3. A definition of the semantic functions themselves (sometimes called valuation functions)

We will consider each of these parts of the denotational definition in turn.

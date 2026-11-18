```
for (i = 0; i < 5; ++i) {
```

# **Answer 91: The problem is that with the statement:**

```
result=result/*divisor; /* Do divide */;
```

the first /* (the one in the middle of the statement) starts a comment; it does not do a divide. So this statement is:

```
result = result /* a very big comment */;
```

# **Avoidance 34: Put spaces around operators. It not only avoids problems but also makes the program easier to read.**

```
result=result /*divisor; /* Do divide */;
```

# **Answer 92: The problem is that a thread switch can occur at any time.**

The writer will remove a character from the buffer when count > 0. The reader performs the two steps:

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

But a thread switch can occur between these two steps.

Therefore, the following can happen:

```
reader:++count; // We've got a new character
thread switch to writer
writer: check count > 0 -- it is
writer: Get the character
thread switch to reader
reader: Put the character in the buffer AFTER writer has already read it.
```

A solution is to change the sequence of the steps

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

to

```
*in_ptr = ch;// Store the character
++count; // We've got a new character
```

Depending on the sequence of instructions to protect shared data is difficult and tricky.
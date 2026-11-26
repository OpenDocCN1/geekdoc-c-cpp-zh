In any case, we expect to see at least a part of the messages to be printed on screen (i: 0-). On some systems, this may not occur, causing the programmer to erroneously search for the problem in the statements preceding line 5. This happens because I/O operations are generally slower than memory operations. This is why the operating system does not immediately execute the printing operations. The characters to be printed are instead sent to a memory buffer, i.e., a reserved area of the operating system where these characters are temporarily stored. The buffer is emptied when full or when certain characters are to be printed. Emptying the buffer coincides with the effective printing of the messages. The fflush(0) statement enforces the buffer to be emptied. We do not discuss this function in detail as it requires some of the notions described in Section 6.7. For now, we are only interested in knowing that if we insert the statement

```
fflush(0);
```

after line 5, the printf function is executed completely (i.e., the characters are actually printed on screen).

If the block of statements needs to be executed at least once, the do-while construct might be more appropriate. This control structure has the following form :

```
do statement while (expression) ;
```

In this way, the statement is executed at least a first time in any case, before the truth value of the condition represented by the expression is evaluated. If it results to be true, the statement is repeated, and otherwise the successive statements are executed next. Note that, as usual, the statement must end with a semicolon. If curly brackets are used, the statement is, apart from safer, also more comprehensible:

```
do {
    statement
} while (expression) ;
```

The do-while construct may serve to check whether the input supplied by a user during operation is valid. Let us consider once more the program of Listing 4.2. If the user inserts an undefined option (e.g. 3) the program interprets it as a request to proceed with the conversion from degrees Celsius to degrees Fahrenheit. To avoid this and, in case this error does occur, to offer the user at the same time the possibility to insert his choice again, we could use the code shown in Listing 4.4.
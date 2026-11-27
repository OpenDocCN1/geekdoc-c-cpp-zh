# Booleans

A boolean is another primitive type that works much as they do in most of the other infix notation languages in this book. These are equal and not-equal expressions, returning booleans:

```
Prelude> (4 + 5) == 9
True
Prelude> (5 + 5) /= 10
False
```

Try an if/then statement:

```
Prelude> if (5 == 5) then "true"
<interactive>:1:23: parse error (possibly incorrect indentation)
```

That's the first major departure from other languages in there book. In Haskell, indentation is significant. Haskell is guessing that there's a follow-up line that is not indented correctly. We'll see some indented structures later. We won't talk about layouts, which control indentation patterns; follow predictable indentation strategies that mimic what you see here, and you will be OK. Let's do a full if/then/else statement:

```
Prelude> if (5 == 5) then "true" else "false"
"true"
```

In Haskell, if is a function, not a control structure, meaning it returns a value just like any other function. Let's try a few true/false values:

```
Prelude> if 1 then "true" else "false"
<interactive>:1:13:
    No instance for (Num Bool)
    arising from a literal `1' at <interactive>:1:3
    ...
```

Haskell is strongly typed. if takes strictly boolean types. Let's try to force another type collision:

```
Prelude> "one" + 1
<interactive>:1:10:
    No instance for (Num [Char])
    arising from a use of `+' at <interactive>:1:0-8
    ...
```

This error message gives us the first glimpse into Haskell's type system. It says "There is no function called + that takes a Num argument followed by [Char], a list of characters." Notice that we haven't told Haskell what types things are. The language is inferring types based on clues. At any point, you
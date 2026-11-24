
## Exercise 7.2

A date consists of a day, month and year. Legitimate operations on a date include: creating a date, checking whether a date is earlier or later than another date, adding a day to a date to give a new date, subtracting two dates to give a number of days, and checking if the date is within a leap year. Provide an abstract type declaration for a date.

The fact that the date abstract type can be declared on its own, demonstrates that a programmer does not necessarily have to worry about implementation at the same time as determining requirements. Coding the interface functions can be deferred or left to another programmer. Notice in this case, the declaration assumes that the date will be converted from a three number tuple, but makes no assumption concerning the type of a day or of a date itself.

```
abstype date
with
makeDate :: (num,num,num) -> date
lessDate :: date -> date -> bool
greaterDate :: date -> date -> bool
adday :: day -> date -> date
diffDate :: date -> date -> day
isleapyear :: date -> bool
```

## Exercise 7.3

Complete the implementation for the sequence abstract type.

The completed implementation requires some code reuse for the left-to-right operations, and employing the built-in function reverse to cater for right-to-left operations:

```
seqHdL = hd
seqHdR = hd . reverse
seqTlL = tl
seqTlR = reverse . tl . reverse
seqAppend = (++)
```

## Exercise 7.4

Provide a show function for the sequence abstract type.

Because sequence is a polymorphic abstract type, its corresponding show function requires a 'dummy' parameter. The showsequence implementation takes the first element in the underlying list, applies the dummy function f to it, and then concatenates the result to the recursive application on the rest of the list. The identity element is the empty list.

```
abstype sequence *
with
...
seqDisplay :: (sequence *) -> [*]
showsequence :: (* -> [char]) -> sequence * -> [char]

sequence * == [*]

...
seqDisplay s = s
...

showsequence f s = foldr ((++) . f) [] s
```

Notice that it is not possible to take the following approach:

```
showsequence f s = s
```

It is necessary to apply the dummy function to _every_ component of the data structure. However, the definition for seqDisplay is perfectly acceptable because seqDisplay is not a _show_ function.

## Exercise 7.5

Assuming that the underlying type for an abstract date type is a three number tuple (day, month, year), provide functions to display the day and month in US format (month, day), UK format (day, month) and to display the month as a string such as "Jan" or "Feb". This exercise demonstrates that "showing" an abstract type is rather arbitrary. More often than not, what is needed is to show some property of the type:

```
abstype date
with
makeDate :: (num,num,num) -> date
...
displayUK :: date -> (num,num)
displayUS :: date -> (num,num)
displayMonth :: date -> [char]
```

```
date = (num,num,num)

displayUK (day, month, year) = (month, day)
displayUS (day, month, year) = (day, month)
displayMonth (day, month, year)
 = ["Jan","Feb","March","April","May","June",
   "July","Aug","Sept","Oct","Nov","Dec"] ! (month - 1)
|| remember list indexing starts at 0
```

## Exercise 7.6

An alternative representation of the Atree would be:

```
abstype other_tree *
with
|| declarations
ordering * == * -> * -> bool
other_tree * ::= Anil (ordering *)
| Atree (ordering *) (other_tree *) (other_tree *)
```

What would be the consequences for the abstract type implementation?

The ordering function would be contained at each node in the other_tree rather than just once at the highest root in the tree.

## Exercise 7.7

A queue aggregate data structure (Standish, 1980) can be defined as either being empty or as consisting of a queue followed by an element; operations include creating a new queue, inserting an element at the end of a queue and removing the first element in a queue. The following declares a set of primitives for a polymorphic abstract type queue:

```
abstype queue *
with
qisempty = queue * -> bool
qtop = queue * -> *
qinsert = queue * -> * -> queue *
qcreate = queue *
```

Provide an implementation for this abstract type.

Just as with the array examples, there are many possible implementations and, as far as the meaning of a program is concerned, it should not matter which is chosen. The implementation rationale is often determined by algorithmic complexity, based on assumptions about the pattern of accesses and updates; however, this subject is beyond the scope of this book. For this abstype, it is possible to use a simple list as the underlying type, however the following construction shows an equally valid alternative:

```
queue_type * ::= Qnil | Queue (queue *, *)
queue * == queue_type *
qtop Qnil = error "Queue: empty queue"
qtop (Queue (Qnil, qfirst)) = qfirst
qtop (Queue (qrest, qfirst)) = qtop qrest
qisempty aq = (aq = Qnil)
qinsert queue item = Queue (queue, item)
qcreate = Qnil
```

## Solutions for Chapter 8

## Exercise 8.1

Adapt the wordcount program so that it will work for more than one input file.

```
manywordcount :: [[Char]] -> [Char]
manywordcount filenames
  = lay (map f filenames)
    where
      f name = name ++ ":\t" ++ show (wordcount name)
```

This simple solution invokes wordcount for each of the given filenames; each result is formatted so that it is transformed from a three-tuple to a string using show and then appears after the name of the file, a colon and a tab. The result of map is a list of strings, which lay (a function from the Standard Environment) concatenates as a single string using newline delimiters.

The above example does not give the total for all the files, nor does it return the result numerically. A different solution might only return a three-tuple giving the totals across all the files:

```
manywordcount2 :: [[Char]] -> [Char]
manywordcount2 filenames
  = foldr totals (0,0,0) (map f filenames)
    where
      f name = (wordcount name)
      totals (a,b,c) (t1,t2,t3) = (a+t1, b+t2, c+t3)
```

## Exercise 8.2

Explain why the following code is incorrect:

```
wrongsplit infile
  = first second
    where first = hd inlist
          second = tl inlist
          inlist = readvals infile
```

The code is wrong because Miranda does not know the type of the contents of infile, and so readvals cannot work. Furthermore, because there is no concrete representation of a function, there is no possible way that readvals could create a list of values such that the first item could be treated as a function.

## Exercise 8.3

Provide the functions readbool and dropbool which, respectively, will read and discard a Boolean value from the start of an input file.

These answers use the function readword as defined in the text of Chapter 8. They expect the input to be a string representing a Boolean; this is checked and either the appropriate action is taken or an error message is given:

```
readbool :: [char] -> bool
readbool infile
= check (readword infile)
where
check "True" = True
check "False" = False
check other = error "readbool"

dropbool :: [char] -> [char]
dropbool infile
= check (readword infile)
where
check "True" = dropword infile
check "False" = dropword infile
check other = error "dropbool"
```

## Exercise 8.4

Explain why the following attempt at vend is incorrect:

```
vend = (System "clear") : wrongdialogue
wrongdialogue ip = [Stdout welcome] ++ quit, if sel = 4
= [Stdout welcome] ++ (next sel), otherwise
where
(sel : rest) = ip
next 1 = confirm "tea" ++ wrongdialogue rest
next 2 = confirm "coffee" ++ wrongdialogue rest
next 3 = confirm "soup" ++ wrongdialogue rest
next 4 = quit
```

In the above code, the guard if sel = 4 requires the value of sel and therefore causes the input to be scanned before the welcome message is printed to the screen.

## Exercise 8.5

Why is it necessary for check to have a where block, and why is confirm repeatedly applied within acknowledge?

The definition of dialogue is given as:

```
dialogue :: [num] -> [sys_message]
dialogue ip
  = [Stdout welcome] ++ next ++ (check rest2)
  where
    (sel : rest) = ip
    (next, rest2)
      = ([tea, coffee, soup] ! (sel - 1)) rest
    check xip = [Stdout menu3] ++ xcheck xip
      where
        xcheck (1:rest3) = quit rest3
        xcheck (2:rest3) = dialogue rest3
        xcheck any       = quit any
```

The function check must have a where block because menu3 must be output to the screen before the user's response xip is evaluated. In the expression [Stdout menu3] ++ xcheck xip, the evaluation of xcheck only occurs after the left operand of ++ has been output.

The definition of acknowledge is given as:

```
acknowledge :: [char] -> num -> [sys_message]
acknowledge d 1 = confirm (d ++ " with Milk & Sugar")
acknowledge d 2 = confirm (d ++ " with Milk")
acknowledge d 3 = confirm (d ++ " with Sugar")
acknowledge d 4 = confirm d
```

An alternative definition does not use confirm repeatedly:

```
wrongacknowledge :: [char] -> num -> [sys_message]
wrongacknowledge d x = confirm (d ++ (msg x))
  where
    msg 1 = " with Milk & Sugar"
    msg 2 = " with Milk"
    msg 3 = " with Sugar"
    msg 4 = []
```

Unfortunately, this (wrong) version has the undesirable effect that the phrase “Thank you for choosing” is printed before the user has entered a number. This becomes obvious when the definition of confirm is given:

```
confirm :: [char] -> [sys_message]
confirm choice = [ Stdout ("\nThank you for choosing "
      ++ choice ++ ".\n")]
```

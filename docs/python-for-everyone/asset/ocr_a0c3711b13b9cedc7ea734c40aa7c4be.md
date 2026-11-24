24. It is very easy to replace the space with any character.

```
##
# @param string any string
# @param ch a character whose occurrences
# should be counted
# @return the number of times that ch occurs
# in string
def countSpaces(string, ch) :
    count = 0
    for char in string :
        if char == ch :
            count = count + 1
    return count
```

This is useful if you want to count other characters. For example, count(input, " ") counts the commas in the input.

25. Change line 18 to

```
name = (name + digitName(part // 100) + "hundred")
```

In line 16, add the statement

```
if part >= 1000 :
    name = digitName(part // 1000) + "thousand"
    part = part % 1000
```

In line 10, change 1000 to 10000 in the comment.

26. In the case of “teens”, we already have the last digit as part of the name.

27. Nothing is printed. One way of dealing with this case is to add the following statement before line 14.

```
if number == 0 : return "zero"
```

28. Here is the approximate trace:

| part | name |
| :--- | :--- |
| 72 | "seventy-" |
| 2 | "seventy two" |

Note that the string starts with a blank space. Exercise P5.13 asks you to eliminate it.

29. Here is one possible solution. Break up the task print table into print header and print body. The print header task calls print separator, prints the header cells, and calls print separator

again. The print body task repeatedly calls print row and then calls print separator.

30. Lines 10–12.

31. Lines 8–13.

32. The variables x defined in lines 4 and 8.

33. Line 1.

34. The main function accesses the local variable s of the mystery function. Assuming that the main function intended to print the last value of s before the function returned, it should simply print the return value that is stored in its local variable x.

35. [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]

36. 4 + 3 + 2 + 1 + 0 = 10

37. mystery(10) + 1 = mystery(5) + 2 = mystery(2) + 3 = mystery(1) + 4 + mystery(0) + 5 = 5

38. The idea is to print one [], then print n – 1 of them.

```
def printBoxes(n) :
    if n == 0 : return
    print("[]", end="")
    printBoxes(n - 1)
```

39. Simply add the following to the beginning of the function:

```
if part >= 1000 :
    return (intName(part // 1000) + " thousand "
    + intName(part % 1000))
```
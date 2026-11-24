32. 60: The outer loop is executed 10 times, and the inner loop 6 times.

33. 123
234
345

```
for i in range(3) :
    for j in range(4) :
        print("i", end="")
    print()
```

```
numFound = 0
position = 0
while (numFound != 2 and position
    < len(string)) :
    if string[position].isupper() :
        numFound = numFound + 1
        position = position + 1
```

```
for i in range(len(string)) :
    if string[i] in "?,.;:" :
        print(string[i], i)
```

37. Add the statements
elif string[position] == "" and position != 5 :
    valid = False
after the test for the right parenthesis and
change the position of the dash to 9.

```
valid = True
lastSeen = string[0]
i = 1
while valid and i < len(string) :
    if lastSeen == "x" :
        if string[i] == "o" :
            lastSeen = "o"
    else :
        valid = False
    if string[i] == "x" :
        lastSeen = "x"
    else :
        valid = False
    i = i + 1
```

```
valid = True
i = 0
while valid and i < len(string) :
    if (string[i] == "-" or string[i] == "+")
        and i == 0 :
        valid = False
    elif not string[i].isdigit() :
        valid = False
    else :
        valid = False
    i = i + 1
```

40. Compute int(random() * 2), and use 0 for heads, 1 for tails, or the other way around.

41. Compute randint(1, 4) and associate the numbers 1...4 with the four suits. Then compute randint(1, 13) and associate the numbers 1...13 with Ace, 2 ... 10, Jack, Queen, and King.

42. We need to call it once for each die. If we always printed the same value twice, the die tosses would not be independent.

43. The call will produce a value between 2 and 12, but all values have the same probability. When throwing a pair of dice, the number 7 is six times as likely as the number 2. The correct formula is
sum = randint(1, 6) + randint(1, 6)

```
random() * 100.0
```
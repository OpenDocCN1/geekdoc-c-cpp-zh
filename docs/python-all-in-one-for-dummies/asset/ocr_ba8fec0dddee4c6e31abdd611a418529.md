Here is the same code, but the third item in the list is blank, as indicated by "", which is an empty string:

```
answers = ["A", "C", "", "D"]
for answer in answers:
    if answer == "":
        print("Incomplete")
        break
    print(answer)
print("Loop is done")
```

Here is the output of running that code:

```
A
C
Incomplete
Loop is done
```

So the logic is, as long as some answer is provided, the if code is not executed and the loop runs to completion. However, if the loop encounters a blank answer, it prints Incomplete and also "breaks" the loop, jumping down to the first statement outside the loop (the final un-indented statement), which prints Loop is done.

# Looping with continue

You can also use a continue statement in a loop, which is kind of the opposite of break. Whereas break makes code execution jump past the end of the loop and stop looping, continue makes it jump back to the top of the loop and continue with the next item (that is, after the item that triggered the continue). So here is the same code as the preceding example, but instead of executing a break when execution hits a blank answer, it continues with the next item in the list:

```
answers = ["A", "C", "", "D"]
for answer in answers:
    if answer == "":
        print("Incomplete")
        continue
    print(answer)
print("Loop is done")
```
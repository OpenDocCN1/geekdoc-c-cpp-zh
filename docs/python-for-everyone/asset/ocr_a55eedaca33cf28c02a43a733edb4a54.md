The total time is the time for traversing both segments. The time to traverse the first segment is simply the length of the segment divided by the speed: 6 km divided by 5 km/h, or 1.2 hours.

![](bbox=[0.37, 0.13, 0.76, 0.29])

To compute the time for the second segment, we first need to know its length. It is the hypotenuse of a right triangle with side lengths 3 and 4.

Therefore, its length is \(\sqrt{3^2 + 4^2} = 5\). At 2 km/h, it takes 2.5 hours to traverse it. That makes the total travel time 3.7 hours.

This computation gives us enough information to devise an algorithm for the total travel time with arbitrary arguments:

+   Time for segment 1 + l1 / s1
+   Length of segment 2 = square root of (dx - l1)^2 + dy^2
+   Time for segment 2 = length of segment 2 / s2
+   Total time = time for segment 1 + time for segment 2

Translated into Python, the computations are

```
segment1Time = segment1Length / segment1Speed
segment2Length = sqrt((xDistance - segment1Length) ** 2 + yDistance ** 2)
segment2Time = segment2Length / segment2Speed
totalTime = segment1Time + segment2Time
```

Note that we use variable names that are longer and more descriptive than \(dx\) or \(s_1\). When you do hand calculations, it is convenient to use the shorter names, but you should change them to descriptive names in your program.

# ## 2.4 Strings

Strings are sequences of characters.

Many programs process text, not numbers. Text consists of characters: letters, numbers, punctuation, spaces, and so on. A string is a sequence of characters. For example, the string "Hello" is a sequence of five characters.

![](bbox=[0.63, 0.69, 0.9, 0.8])

# ### 2.4.1 The String Type

You have already seen strings in print statements such as print("Hello")

A string can be stored in a variable
greeting = "Hello"
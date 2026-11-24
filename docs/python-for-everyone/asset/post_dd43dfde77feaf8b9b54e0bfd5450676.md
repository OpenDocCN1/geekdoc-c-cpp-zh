
## Special Topic 11.1

### Recursion with Objects

If you find it confusing that a function can call itself, you may find the following object-oriented variation helpful. Let's implement a Triangle class with a getArea method:

```
class Triangle
    def __init__(self, sideLength):
        self._sideLength = sideLength
    ...
    def getArea(self):
        ...
```

We take care of the base case first:

```
def getArea(self):
    if self._sideLength == 1:
        return 1
    ...
```

Now on to the general case. Suppose the area of the smaller triangle was known. Then it would be easy to compute the area of the larger triangle as smallerArea + self._sideLength.

![](img/750b92790cdabe8df976962ba8bc905d_583_0.png)

How can we get the smaller area? Just ask the smaller triangle!

```
smallerTriangle = Triangle(self._sideLength - 1)
smallerArea = smallerTriangle.getArea()
area = smallerArea + self._sideLength
```

Here, we call the getArea method on a different object. To many people, the recursion is less surprising in this setting.

The code for this example is in ch11/triangle.py and ch11/triangleTester.py.

## 11.2 Problem Solving: Thinking Recursively

How To 5.2 in Chapter 5 tells you how to solve a problem recursively by pretending that “someone else” will solve the problem for simpler inputs and by focusing on how to turn the simpler solutions into a solution for the whole problem.

In this section, we walk through these steps with a more complex problem: testing whether a sentence is a palindrome—a string that is equal to itself when you reverse all characters. Typical examples are

- A man, a plan, a canal—Panama!
- Go hang a salami, I'm a lasagna hog and, of course, the oldest palindrome of all:
- Madam, I'm Adam

![](img/750b92790cdabe8df976962ba8bc905d_583_1.png)

Thinking recursively is easy if you can recognize a subtask that is similar to the original task.

When testing for a palindrome, we ignore the difference between upper- and lower-case letters, as well as spaces and punctuation marks.

We want to implement the following isPalindrome function:

```
# Tests whether a string is a palindrome.
# @param text a string that is being checked
# @return True if text is a palindrome, False otherwise
def isPalindrome(text):
...
```

### Step 1 Consider various ways to simplify inputs.

In your mind, focus on a particular input or set of inputs for the problem that you want to solve. Think how you can simplify the inputs in such a way that the same problem can be applied to the simpler input.

When you consider simpler inputs, you may want to remove just a little bit from the original input—maybe remove one or two characters from a string, or remove a small portion of a geometric shape. But sometimes it is more useful to cut the input in half and then see what it means to solve the problem for both halves.

In the palindrome test problem, the input is the string that we need to test. How can you simplify the input? Here are several possibilities:

- Remove the first character.
- Remove the last character.
- Remove both the first and last characters.
- Remove a character from the middle.
- Cut the string into two halves.

These simpler inputs are all potential inputs for the palindrome test.

### Step 2 Combine solutions with simpler inputs into a solution of the original problem.

In your mind, consider the solutions for the simpler inputs that you have discovered in Step 1. Don't worry how those solutions are obtained. Simply have faith that the solutions are readily available. Just say to yourself: These are simpler inputs, so someone else will solve the problem for me.

Now think how you can turn the solution for the simpler inputs into a solution for the input that you are currently thinking about. Maybe you need to add a small quantity, perhaps related to the quantity that you lopped off to arrive at the simpler input. Maybe you cut the original input in half and have solutions for each half. Then you may need to add both solutions to arrive at a solution for the whole.

Consider the methods for simplifying the inputs for the palindrome test. Cutting the string in half doesn't seem like a good idea. If you cut

> "Madam, I'm Adam"

in half, you get two strings:

> "Madam, I"

and

> "m Adam"

The first string isn't a palindrome. Cutting the input in half and testing whether the halves are palindromes seems a dead end.

The most promising simplification is to remove the first *and* last characters. Removing the m at the front and the a at the back yields

```
"adam, I'm Ada"
```

Suppose you can verify that the shorter string is a palindrome. Then *of course* the original string is a palindrome—we put the same letter in the front and the back. That's extremely promising. A word is a palindrome if

- The first and last letters match (ignoring letter case),
  and
- The word obtained by removing the first and last letters is a palindrome.

Again, don't worry how the test works for the shorter string. It just works.

There is one other case to consider. What if the first or last letter of the word is not a letter? For example, the string

```
"a man, a plan, a canal, Panama!"
```

ends in a ! character, which does not match the a in the front. But we should ignore non-letters when testing for palindromes. Thus, when the last character is not a letter but the first one is a letter, it doesn't make sense to remove both the first and the last characters. That's not a problem. Remove only the last character. If the shorter string is a palindrome, then it stays a palindrome when you attach a nonletter. The same argument applies if the first character is not a letter. Now we have a complete set of cases.

- If the first and last characters are both letters, then check whether they match. If so, remove both and test the shorter string.
- Otherwise, if the last character isn't a letter, remove it and test the shorter string.
- Otherwise, the first character isn't a letter. Remove it and test the shorter string.

In all three cases, you can use the solution to the simpler problem to arrive at a solution to your problem.

### Step 3 Find solutions to the simplest inputs.

A recursive computation keeps simplifying its inputs. Eventually it arrives at very simple inputs. To make sure that the recursion comes to a stop, you must deal with the simplest inputs separately. Come up with special solutions for them, which is usually very easy.

However, sometimes you get into philosophical questions dealing with *degenerate* inputs: empty strings, shapes with no area, and so on. Then you may want to investigate a slightly larger input that gets reduced to such a trivial input and see what value you should attach to the degenerate inputs so that the simpler value, when used according to the rules you discovered in Step 2, yields the correct answer.

Let's look at the simplest strings for the palindrome test:

- Strings with two characters
- Strings with a single character
- The empty string

We don't have to come up with a special solution for strings with two characters. Step 2 still applies to those strings—either or both of the characters are removed. But we do need to worry about strings of length 0 and 1. In those cases, Step 2 can't apply. There aren't two characters to remove.

The empty string is a palindrome—it's the same string when you read it backwards. If you find that too artificial, consider a string "m". According to the rule discovered in Step 2, this string is a palindrome if the first and last characters match and the remainder—that is, the empty string—is also a palindrome. Therefore, it makes sense to consider the empty string a palindrome.

A string with a single letter, such as "I", is a palindrome. How about the case in which the character is not a letter, such as "!"? Removing the ! yields the empty string, which is a palindrome. Thus, we conclude that all strings of length 0 or 1 are palindromes.

### Step 4 Implement the solution by combining the simple cases and the reduction step.

Now you are ready to implement the solution. Make separate cases for the simple inputs that you considered in Step 3. If the input isn't one of the simplest cases, then implement the logic you discovered in Step 2.

Here is the isPalindrome function:

```
def isPalindrome(text):
    length = len(text)

    # Separate case for shortest strings.
    if length < 1:
        return True
    else:
        # Get first and last characters, converted to lowercase.
        first = text[0].lower()
        last = text[length - 1].lower()

        if first.isalpha() and last.isalpha():
            # Both are letters.
            if first == last:
                # Remove both first and last character.
                shorter = text[1 : length - 1]
                return isPalindrome(shorter)
            else:
                return False
        elif not last.isalpha():
            # Remove last character.
            shorter = text[0 : length - 1]
            return isPalindrome(shorter)
        else:
            # Remove first character.
            shorter = text[1 : length]
            return isPalindrome(shorter)
```

![](img/750b92790cdabe8df976962ba8bc905d_586_0.png)

- 6. Consider the task of removing all punctuation marks from a string. How can we break the string into smaller strings that can be processed recursively?
- 7. In a recursive function that removes all punctuation marks from a string, we decide to remove the last character, then recursively process the remainder. How do you combine the results?
- 8. How do you find solutions for the simplest inputs when removing punctuation marks from a string?

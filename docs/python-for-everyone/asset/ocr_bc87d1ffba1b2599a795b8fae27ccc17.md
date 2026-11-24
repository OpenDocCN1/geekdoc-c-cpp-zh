do need to worry about strings of length 0 and 1. In those cases, Step 2 can't apply. There aren't two characters to remove.

The empty string is a palindrome—it's the same string when you read it backwards. If you find that too artificial, consider a string "m". According to the rule discovered in Step 2, this string is a palindrome if the first and last characters match and the remainder—that is, the empty string—is also a palindrome. Therefore, it makes sense to consider the empty string a palindrome.

A string with a single letter, such as "I", is a palindrome. How about the case in which the character is not a letter, such as "!"? Removing the ! yields the empty string, which is a palindrome. Thus, we conclude that all strings of length 0 or 1 are palindromes.

# Step 4 Implement the solution by combining the simple cases and the reduction step.

Now you are ready to implement the solution. Make separate cases for the simple inputs that you considered in Step 3. If the input isn't one of the simplest cases, then implement the logic you discovered in Step 2.

Here is the isPalindrome function:

```
def isPalindrome(text):
    length = len(text)

    # Separate case for shortest strings.
    if length < 1 :
        return True
    else :
        # Get first and last characters, converted to lowercase.
        first = text[0].lower()
        last = text[length - 1].lower()

        if first.isalpha() and last.isalpha() :
            # Both are letters.
            if first == last :
                # Remove both first and last character.
                shorter = text[1 : length - 1]
                return isPalindrome(shorter)
            else :
                return False
        elif not last.isalpha() :
            # Remove last character.
            shorter = text[0 : length - 1]
            return isPalindrome(shorter)
        else :
            # Remove first character.
            shorter = text[1 : length]
            return isPalindrome(shorter)
```

![](bbox=[0.1, 0.78, 0.26, 0.86])

+   6. Consider the task of removing all punctuation marks from a string. How can we break the string into smaller strings that can be processed recursively?

+   7. In a recursive function that removes all punctuation marks from a string, we decide to remove the last character, then recursively process the remainder. How do you combine the results?

+   8. How do you find solutions for the simplest inputs when removing punctuation marks from a string?
number of characters in any string. I can calculate the number of letters I need with strlen($theWord) - 1. This new decapitated word is stored in the $restOfWord variable.

# Using strstr() to Search for One String Inside Another

The next task is to determine if the first character of the word is a vowel. You can take a number of approaches to this problem, but perhaps the easiest is a searching function. I created a string with all the vowels ("aeiouAEIOU") and then I searched for the existence of the $firstLetter variable in the vowel string.

The strstr() function is perfect for this task. It takes two parameters: the string you are looking for (given the adorable name haystack in the online documentation) and the string you are searching in (the needle).

To search for the value of the $firstLetter variable in the string constant "aeiouAEIOU", I used the following line:

```
if (strstr("aeiouAEIOU", $firstLetter)){
```

The strstr() function returns the value FALSE if the needle was not found in the haystack. If the needle was found, it returns the position of the needle in the haystack parameter. In this case, I'm really concerned only whether $firstLetter is found in the list of variables. If so, it's a vowel, which changes the way I modify the word.

# Using the Concatenation Operator

Most of the time in PHP you can use string interpolation to combine string values. However, sometimes you need a formal operation to combine strings. The process of combining two strings is called concatenation. (I love it when simple ideas have complicated names.) The period (.) is PHP's concatenation operator.

If a word in Pig Latin begins with a vowel, it should end with the string "way". I used string concatenation to make this work:

```
$newWord = $theWord . "way";
```

When the word begins with a consonant, the formula for creating the new word is slightly more complicated, but is still performed with string concatenation:

```
$newWord = $restOfWord . $firstLetter . "ay";
```

![](bbox=[0.08, 0.86, 0.18, 0.92])

Testing has shown that the concatenation method of building strings is dramatically faster than interpolation. If speed is an issue, you might want to use string concatenation rather than string interpolation.
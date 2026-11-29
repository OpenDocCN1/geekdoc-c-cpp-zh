
## 9.4 Questions and Exercises

Use the following questions to review your grasp of the material, or for discussion with your classmates:

- 1. What does the XQuery Update Facility add to XQuery?
- 2. How can you copy data and insert new data into it or remove and rename portions of it without XQuery Update?
- 3. What is a transform expression? Does it change nodes or just create copies of them? What are the three required clauses in a transform expression?
- 4. How do you use a transform expression to insert, delete, replace, and rename information from an XML node?
- 5. What conveniences does the `transform with` expression provide, compared to the `copy-modify-return` transform expression?
- 6. What is the key difference between updating expressions and transform expressions? (Hint: The answer has to do with side effects.)
- 7. Besides the `fn:put()` function, what expressions are available to us in an updating expression?
- 8. What is the difference between the two variants of the replace expression: `replace` and `replace value of`?
- 9. What are the two types of annotations in XQuery Update, and which one is required? What are the three types of expressions in XQuery Update? Why is it important to know about these when using XQuery Update?
- 10. What is the best way to avoid making mistakes with XQuery Update?

Try these exercises to expand your grasp of the material:

- 1. Check our website to verify whether your XQuery processor supports the recommendation. If not, use the alternative syntax/examples as you proceed.
- 2. Choose a book or a movie you've seen recently, and use these to try out the many examples of the techniques in this chapter for modifying data.
- 3. Take the following lines of Hero's verse from Shakespeare's Much Ado About Nothing,' or a favorite source of your own, and add the proper line numbers in the form of n attributes to each <l> element.

```
<lg xmlns="http://www.tei-c.org/ns/1.0">
<l>Good Margaret, run thee to the parlor.</l>
<l>There shalt thou find my cousin Beatrice.</l>
<l>Proposing with the Prince and Claudio.</l>
<l>Whisper her ear and tell her I and Ursula</l>
<l>Walk in the orchard, and our whole
discourse</l>
<l>Is all of her. Say that thou overheardst
us,</l>
<l>And bid her steal into the pleached bower</l>
<l>Where honeysuckles ripened by the sun</l>
<l>Forbid the sun to enter, like favorites,</l>
<l>Made proud by princes, that advance their
pride</l>
<l>Against that power that bred it. There will
she hide her</l>
<l>To listen our propose. This is thy office.</l>
<l>Bear thee well in it, and leave us alone.</l>
</lg>
```

How would you do this with XQuery Update? How would you do this without XQuery Update?

## CHAPTER 10

## Searching with XQuery Full Text

A goal of learning XQuery is to find and retrieve information in your documents. We’ve already practiced writing both simple and complex XPath expressions to return information from elements and attributes in our documents. However, sometimes XPath comes up short, especially when looking for patterns in unstructured text. This chapter covers an ancillary XQuery standard called “XQuery and XPath Full Text 3.0” (or XQuery Full Text). In this chapter, we’ll look first at querying unstructured text with XPath and then show how XQuery Full Text provides additional, powerful tools for search and retrieval of information.

### 10.1 Finding Patterns with XPath

Let’s begin by reviewing how to search for information within text nodes using standard XPath. The function library for XQuery offers two basic approaches: searching substrings and finding patterns with regular expressions. We’ve used both kinds of functions already in earlier chapters, so these approaches should already seem somewhat familiar. We’ll use this FLWOR expression with the opening line from Dickens’s Oliver Twist to explore these approaches.

```
xquery version "3.1";
let $text := "Among other public buildings in a certain town,
which for many reasons it will be prudent to refrain from
mentioning, and to which I will assign no fictitious name,
there is one anciently common to most towns, great or small:
to wit, a workhouse; and in this workhouse was born; on a day
and date which I need not trouble myself to repeat, inasmuch
as it can be of no possible consequence to the reader, in this
stage of the business at all events; the item of mortality
whose name is prefixed to the head of this chapter."
return $text
```

### 10.1.1 Searching Substrings

Substring searching is the most basic approach to searching text. As the name suggests, this approach looks for the presence of a string within a longer string. Back in chapter four, we learned how to use fn:contains() to identify substrings within text nodes. Recall that its signature is fn:contains($arg1 as xs:string?, $arg2 as xs:string?) as xs:boolean, meaning that it takes two strings and returns a boolean— true() or false()—depending on whether the second string is found within the first string. Using the expression above, we can check whether the opening line contains the word “workhouse” by altering the return clause to read: return fn:contains($text, "workhouse"). Since it does, the expression will return true().

There are also functions to test whether particular strings appear at the beginning or the end of the text node: fn:starts-with() and fn:ends-with(). Like fn:contains(), both of these functions take two strings as arguments and return a boolean. To confirm that the first word of the text is “Among,” we’d change our return clause to read: return fn:starts-with($text, "Among"). Remember that the substring functions are case sensitive! If you check for “among” rather than “Among,” the expression will return false().

To verify that the last phrase is “head of this chapter.” you’d use return fn:ends-with($text, "head of this chapter."). This expression returns true(). Be careful not to leave off the period (.) in your second argument, though. If you do, the result will be `false()`, since the last character is a period.

The limitations of searching texts with substring functions become evident when you are not sure exactly how a particular word or phrase appears in a text. Is the word capitalized or not? Does a phrase contain a slight variation or not? In these cases, it's difficult to use substring searching. You can, of course, write a series of conditional expressions to catch variants. Regular expressions makes handling these contingencies a cinch.

### 10.1.2 Regular Expressions

We've referred to regular expressions several times already in this book. As we have noted, regular expressions is a pattern-matching language. There is no intrinsic connection between regular expressions and XQuery. In fact, the regular expressions syntax in XQuery has been modeled largely on that of a programming language called Perl. XQuery incorporates regular expressions to allow you to search for more complex patterns than substring functions allow. XQuery also lets you perform find and replace operations with regular expressions, as we showed in chapter eight. We'll show you the basics of using regular expressions to search for phrases in XQuery, but within the confines of this book we still cannot do more than scratch the surface of the possibilities of regular expressions syntax. (In this section, we'll occasionally refer to regular expressions by the common shorthand "regex"—pronounced with a soft "g".)

XQuery offers a function called `fn:matches()` that takes a string and, given a regular expression in the form of a string, returns `true()` or `false()` depending on whether the pattern matches or not. Here's what that function looks like: `fn:matches($input as xs:string, $pattern as xs:string) as xs:boolean`. At the simplest level, you can use regular expressions the same way you use substring searching. For instance, if you change the return clause of our example to read `return fn:matches($text, "public")`, it will return `true()`. However, regular expressions allow you to look for more complicated patterns than the substring approach. If we want to look for any occurrence of the word "among" whether in upper or lower case, we could write a single regular expression to handle both instances: `A|among`. The vertical bar (`|`) here

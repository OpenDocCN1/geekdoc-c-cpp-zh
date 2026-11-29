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

# 10.1.1 Searching Substrings

Substring searching is the most basic approach to searching text. As the name suggests, this approach looks for the presence of a string within a longer string. Back in chapter four, we learned how to use fn:contains() to identify substrings within text nodes. Recall that its signature is fn:contains($arg1 as xs:string?, $arg2 as xs:string?) as xs:boolean, meaning that it takes two strings and returns a boolean— true () or false ()—depending on whether the second string is found within the first string. Using the expression above, we can check whether the opening line contains the word “workhouse” by altering the return clause to read: return fn:contains($text, "workhouse"). Since it does, the expression will return true ().

There are also functions to test whether particular strings appear at the beginning or the end of the text node: fn:starts-with() and fn:ends-with(). Like fn:contains(), both of these functions take two strings as arguments and return a boolean. To confirm that the first word of the text is “Among,” we’d change our return clause to read: return fn:starts-with($text, "Among"). Remember that the substring functions are case sensitive! If you check for “among” rather than “Among,” the expression will return false ().

To verify that the last phrase is “head of this chapter.” you’d use return fn:ends-with($text, "head of this chapter."). This expression returns true (). Be careful not to leave off the period (.) in
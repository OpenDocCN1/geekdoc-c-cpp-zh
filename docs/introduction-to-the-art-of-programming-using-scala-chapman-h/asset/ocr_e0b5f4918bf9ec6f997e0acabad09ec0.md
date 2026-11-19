+   \b - Like \b except it forces a non-word boundary.

+   \A - As the first character in a regular expressions it requires the match to start at the beginning of the input.

+   \G - As the last character in a regular expression it requires the match to end at the end of the previous match.

+   \z - As the last character in a regular expression it requires the match to end at the end of the input.

So if you want to match words that have four characters in them you could use the regular expression \b\w{4}\b.

# 30.2.5 Using Regular Expressions in Code

Now that you know the basics of regular expressions we can see how they are used in Scala. We already saw that you can produce a scala.util.matching.Regex by calling the r method on a string and that triple-quote strings are particularly useful for defining regular expressions because they do not handle the backslash as an escape character. The next question is what can you do with one of these Regex objects.

The two most useful methods in the Regex class are def findAllIn(source: CharSequence): MatchIterator and def replaceAllIn(target: CharSequence, replacer: (Match) => String): String. The type CharSequence is a supertype of String that is more flexible. For our examples we will just be using normal strings. The Match and MatchIterator types are declared in the Regex companion object. A Match object defines basic information from a single match of the regular expression to a string. The API can give you full details, but one of the things you will want to do a lot is find the parts of the string that were in the different capturing groups. This can be done with the def group(i: Int): String method. The argument is the number of the group you want the text for. If nothing matched that group then the method returns null.

The MatchIterator extends Iterator[String] with MatchData. It also has a method called matchData that returns an Iterator[Match]. Putting these things together we can take a block of text that has several embedded phone numbers along with the regular expression we made above and pull out just the parts of the phone numbers.

```
scala> val phoneNumbers = """For help you can try to following numbers:
| Main line: (123) 555-4567
| Secondary line: (123) 555-7022
| Fax: (123) 555-5847"""
phoneNumbers: java.lang.String =
For help you can try to following numbers:
Main line: (123) 555-4567
Secondary line: (123) 555-7022
Fax: (123) 555-5847
```

```
scala> val phoneRegex = """((\d{3})) ((\d{3})-(\d{4}))""".r
PhoneRegex: scala.util.matching.Regex = ((\(\d{3}\))) ((\d{3})-(\d{4}))
```

```
scala> for(m <- phoneRegex.findAllIn(phoneNumbers).matchData) {
|   print(m.group(1)+" "+m.group(3)+" "+m.group(4))
| }
123 4567
123 555 7022
```
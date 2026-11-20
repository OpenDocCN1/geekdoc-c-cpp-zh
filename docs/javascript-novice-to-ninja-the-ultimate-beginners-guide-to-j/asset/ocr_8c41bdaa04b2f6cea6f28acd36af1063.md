The multiline property makes the pattern multiline. By default, a pattern will stop at the end of a line.

The following flags can be placed after a regular expression literal to change the default properties:

+   g sets the global property to true

+   i sets the ignoreCase property to true

+   m sets the multiline property to true

For example, the following regular expression will match "JavaScript" or "Javascript" because the ignoreCase property is set to true:

```
pattern = /java/i
<< /java/i

pattern.test('JavaScript');
<< true
```

These properties can be checked using the dot notation, but cannot be updated once the regular expression has been created, as can be seen in the following example:

```
pattern = /java/i
<< /java/i

pattern.ignoreCase // checking it is true
<< true

pattern.ignoreCase = false // this won't work
<< false

pattern.ignoreCase // has it changed? Nope!
<< true
```
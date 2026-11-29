+   6. Type and run this script, which includes a block comment inside another block comment:

```
```javascript
/* A comment /* inside */ a comment. */
alert("Done!");
```
```

What happens (or doesn't happen)? Hazard a guess as to why JavaScript behaved in this manner.

+   7. Type and run this script, which uses the + operator to combine two expressions:

```
```javascript
alert(1 + 1);
alert("1" + "1");
```
```

What is displayed? Hazard a guess as to why JavaScript behaved in this manner.

+   8. The following script is a variation on the one in Exercise 7; this time, the user gets to choose what is +-ed together:

```
```javascript
alert(prompt("First thing to add: ") + prompt("Second thing to add: "));
```
```

Type and run this script. Enter 1 and 1 as input, as well as other combinations. What is displayed? Does this confirm or contradict your guess as to what + does?

+   9. Older phones, particularly those with rotary dials, did not include the letters Q and Z as possible conversions for the numbers 7 and 9, respectively. Modify the script on page 6 so that it is "backward compatible" with these older phones.
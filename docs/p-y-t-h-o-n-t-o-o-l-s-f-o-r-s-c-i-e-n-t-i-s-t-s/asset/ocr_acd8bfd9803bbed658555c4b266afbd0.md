sorted() function, and print(). You can even "pretty it up" with f-strings, as in this example:

```
In [235]: for k in sorted(letter_order):
   ...:     print(f'{k}: {letter_order[k]}')
   ...: 
a: 1
b: 2
c: 3
g: 7
t: 20
z: 26
```

You can indent the output similar to the json.dumps() method by adding spaces or tabs (\t) after the first single quote in the print command. Give it a try.

# TEST YOUR KNOWLEDGE

15. What would you use to initialize a dictionary in which all the values are empty?

+   a. The setdefault() method
+   b. The fromkeys() method
+   c. The update() method
+   d. The built-in zip() function

16. Which statement about dictionaries is false?

+   a. Membership searches are very fast.
+   b. Dictionaries are optimized to find the key or keys for a given value.
+   c. You can pretty print dictionaries with the pprint() module.
+   d. Dictionaries are more memory intensive than lists.

17. Create a joke dictionary that maps setup lines to punchlines. Here's a few to get you started: "Did you hear about the kidnapping? He slept for three hours." "I started a band called 999 Megabytes." "You'll never get a gig." "I heard you had to shoot your dog. Was he mad?" "He wasn't too happy about it"

18. What data type is held in the square brackets in contacts['Nix', 'Goaty'] = 'goatynix@gmail.com'?

+   a. String
+   b. List
+   c. Tuple
+   d. Set
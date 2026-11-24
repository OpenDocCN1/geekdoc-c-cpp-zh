# WORKED EXAMPLE 8.2 Translating Text Messages

Problem Statement Instant messaging (IM) and texting on portable devices has resulted in a set of common abbreviations useful for brief messages. However, some individuals may not understand these abbreviations. Write a program that reads a one-line text message containing common abbreviations and translates the message into English using a set of translations stored in a file. For example, if the user enters the text message y r u 18? the program should print why are you late?

![](bbox=[0.66, 0.16, 0.9, 0.3])

# Step 1 Decompose the task into steps.

This problem can be split into several simple steps:

+   - Load standard translations into a dictionary.
+   - Get message from user.
+   - Split the message into parts.
+   - Build a translation for each part.
+   - Print the translated message.

We know how to read the message and split it into parts using the split function. Printing the resulting translation is also clear. Loading the translations and translating the parts are explored in the following steps.

# Step 2 Load the standard translations.

The standard translations are stored in a text file with each abbreviation/translation pair on its own line and separated by a colon:

```
r:are
y:why
u:you
ttyl:talk to you later
18:late
...
```

To read the file entries and build the dictionary, we add one item for each abbreviation to the transMap dictionary. The abbreviation is the key and the translation is the value:

```
transMap = {}
infile = open(filename, "r")
for line in infile :
    parts = line.split(":")
    transMap[parts[0]] = parts[1].rstrip()
```

# Step 3 Translate a single abbreviation.

We separate out the task of translating a single abbreviation into the translateAbbr function because the processing is fairly complex. If the abbreviation ends with a punctuation symbol (.,?!;:), we must remove the punctuation, translate the abbreviation, and add the punctuation back. If the abbreviation is not known, we use the original as the translation.

```
If abrv ends in punctuation
    lastChar <- punctuation
    abrv <- abrv with punctuation removed
```
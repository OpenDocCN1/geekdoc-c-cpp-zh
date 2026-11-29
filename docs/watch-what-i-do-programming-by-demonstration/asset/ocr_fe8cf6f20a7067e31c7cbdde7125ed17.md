Contributed by Richard Potter
See Chapter 17, Triggers

Bold text

# Realistic base functionality

MacWrite II running on a Macintosh

The functionality most likely to be of use is:

+   - find string
+   - delete character
+   - select range of text
+   - make selection bold
+   - place cursor

# Task description

A document from a text formatting language was imported into MacWrite II. Part of the syntax of the text formatting language was to enclose text that should be printed in bold face between the special markers “<B” and “>”. Thus, given the sentence

This B<word> should be bold.

the formatter should produce the printed output

This word should be bold.

The task is to scan through an entire MacWrite II document and make the text between special markers bold and then remove the special markers. Assume that no “>”s appear within special markers.

# Interesting aspects

This was an actual task that Ben Shneiderman did when writing the second edition of “Designing the User Interface”. The first edition was in the text formatting language and the second edition was written with MacWrite II.
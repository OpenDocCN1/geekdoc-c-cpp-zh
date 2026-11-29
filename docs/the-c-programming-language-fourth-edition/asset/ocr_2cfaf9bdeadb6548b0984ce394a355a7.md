requirement on C for the whole String, we require it (only) for Strings that we actually read and write.

This is an important and fundamental design choice: we can place a requirement on class template arguments (so that they apply to all class members) or just to template arguments on individual class function members. The latter is more flexible, but also more verbose (we have to express the requirement for each function that needs it) and harder for a programmer to remember.

Looking at the list of requirements so far, I note the absence of a couple of operations that are common for “ordinary characters” in “ordinary strings”:

+   [1] No ordering
+   (e.g., < )
+   ptg10564057

+   [2]
+   No conversion to an integer value

After this initial analysis we can consider which “well-known concepts” (§24.3.2) our lists of requirements relate to. The central concept for “ordinary types” is regular. A regular type is a type that

+   •
+   you can copy (using assignment or initialization) with the proper copy semantics (§17.5.1.3),

+   •
+   you can default construct,

+   •
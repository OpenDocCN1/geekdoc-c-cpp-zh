information they keep private, the private-key. For this project, you will implement a simple version of the RSA cryptosystem.

The way the RSA cryptosystem works is the following:

+   (a) Select two prime numbers p and q such that \( p \neq q \). The level of security of the system is dependent on how big p and q are. For good security you want them to be 512-1024 bit numbers, far larger than what you can store in an Int or even a Long. Finding large primes is beyond the scope of this book so to keep this simple you should use two primes that multiply to give you a number between 128 and 256.
+   
+   (b) Compute \( n = pq \).
+   
+   (c) Select a small odd integer, e, that is relatively prime to \( (p - 1)(q - 1) \).
+   
+   (d) Compute d, the multiplicative inverse of e, modulo \( (p - 1)(q - 1) \). The technique for finding this is described in exercise 9 (p.203).
+   
+   (e) The pair \( (e, n) \) is the RSA public-key. Anyone who wants to send you a message know these values.
+   
+   (f) The pair \( (d, n) \) is the private-key. You need to know this to decode a message and you don't want anyone else to have it.
+   
+   (g) To encode a message, M, the sender uses \( P(M) = M^e \mod n \). For this to work you need to break up the message into chunks that can be encoded into numbers, M, that are less then n.
+   
+   (h) To decode the message you use \( S(C) = C^d \mod n \), where C is the encrypted message you got from the sender.

3. The proper way to represent a recipe is using a file. The same thing is true for the contents of your pantry. For this project you will extend project 6 (p.207) to include options for building a cookbook along with file access for the pantry contents. The script should take two command-line arguments for a pantry file and a recipe file. Those files should be loaded in when the program starts. The menu should have the following options.

+   (a) Add a pantry item.
+   (b) Print pantry contents.
+   (c) Add a recipe.
+   (d) Check a recipe.
+   (e) Cook a recipe.
+   (f) Quit

When the user selects the “Quit” option. The files should be written to reflect new changes. You can decide what file format to use. You simply have to make the code that writes it work with the code that reads it.

In this version, the “Add recipe” option should have the user type in a unique name of a recipe followed by item names and amounts. That should be remembered so that the “Check a recipe” option allows the user to type in just a name.

4. For this project you will extend what you did as part of project 7 (p.207) so that the courses you are interested in will be stored in a file for reuse. The script should take a single command-line argument for the name of the storage file. The file stores the course information along with the level of interest. Menu options should be as follows.
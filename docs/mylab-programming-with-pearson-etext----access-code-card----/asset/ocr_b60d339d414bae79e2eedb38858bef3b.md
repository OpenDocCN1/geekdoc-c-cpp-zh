index of the first character that was not converted (a null pointer, by default) and an int from 2 to 36 representing the number’s base (base 10, by default).

+   • The functions that convert strings to floating-point types each receive two parameters—a string containing the characters to be converted and a pointer to a size_t variable where the function stores the index of the first character that was not converted (a null pointer, by default).

# Self-Review Exercises

+   21.1 Fill in the blanks in each of the following:
+   a) Header must be included for class string.
+   b) Class string belongs to the ________ namespace.
+   c) Function ________ deletes characters from a string.
+   d) Function ________ finds the first occurrence of one of several characters from a string.

+   21.2 State which of the following statements are true and which are false. If a statement is false, explain why.
+   a) Concatenation of string objects can be performed with the addition assignment operator, +=.
+   b) Characters within a string begin at index 0.
+   c) The assignment operator, =, copies a string.
+   d) A pointer-based string is a string object.

+   21.3 Find the error(s) in each of the following, and explain how to correct it (them):
+   a) string string1( 28 ); // construct string1
+      string string2( "z" ); // construct string2
+   b) // assume std namespace is known
+      const char *ptr = name.data(); // name is "joe bob"
+      ptr[ 3 ] = '\0';
+      cout << ptr << endl;

# Answers to Self-Review Exercises

+   21.1 a) <string>. b) std. c) erase. d) find_first_of.

+   21.2 a) True.
+   b) True.
+   c) True.
+   d) False. A string is an object that provides many different services. A pointer-based string does not provide any services. Pointer-based strings are null terminated; strings are not necessarily null terminated. Pointer-based strings are pointers and strings are objects.

+   21.3 a) Constructors for class string do not exist for integer and character arguments. Other valid constructors should be used—converting the arguments to strings if need be.
+   b) Function data does not add a null terminator. Also, the code attempts to modify a const char. Replace all of the lines with the code:
+      cout << name.substr( 0, 3 ) + "" + name.substr( 4 ) << endl;

# Exercises

+   21.4 (Fill in the Blanks) Fill in the blanks in each of the following:
+   a) Class string member function ________ converts a string to a pointer-based string.
+   b) Class string member function ________ is used for assignment.
+   c) ________ is the return type of function regex.
+   d) Class string member function ________ is used to retrieve a substring.
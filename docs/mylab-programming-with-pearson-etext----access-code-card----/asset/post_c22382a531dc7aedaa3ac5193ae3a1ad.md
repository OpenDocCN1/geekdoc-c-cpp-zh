
index of the first character that was not converted (a null pointer, by default) and an int from 2 to 36 representing the number's base (base 10, by default).

- The functions that convert strings to floating-point types each receive two parameters—a string containing the characters to be converted and a pointer to a size_t variable where the function stores the index of the first character that was not converted (a null pointer, by default).

## Self-Review Exercises

- 21.1 Fill in the blanks in each of the following:
  - a) Header must be included for class string.
  - b) Class string belongs to the ________ namespace.
  - c) Function ________ deletes characters from a string.
  - d) Function ________ finds the first occurrence of one of several characters from a string.

- 21.2 State which of the following statements are true and which are false. If a statement is false, explain why.
  - a) Concatenation of string objects can be performed with the addition assignment operator, +=.
  - b) Characters within a string begin at index 0.
  - c) The assignment operator, =, copies a string.
  - d) A pointer-based string is a string object.

- 21.3 Find the error(s) in each of the following, and explain how to correct it (them):
  - a) 
    ```
    string string1( 28 ); // construct string1
    string string2( "z" ); // construct string2
    ```
  - b) 
    ```
    // assume std namespace is known
    const char *ptr = name.data(); // name is "joe bob"
    ptr[ 3 ] = '\0';
    cout << ptr << endl;
    ```

## Answers to Self-Review Exercises

- 21.1 a) <string>. b) std. c) erase. d) find_first_of.

- 21.2 a) True.
  - b) True.
  - c) True.
  - d) False. A string is an object that provides many different services. A pointer-based string does not provide any services. Pointer-based strings are null terminated; strings are not necessarily null terminated. Pointer-based strings are pointers and strings are objects.

- 21.3 a) Constructors for class string do not exist for integer and character arguments. Other valid constructors should be used—converting the arguments to strings if need be.
  - b) Function data does not add a null terminator. Also, the code attempts to modify a const char. Replace all of the lines with the code:
    ```
    cout << name.substr( 0, 3 ) + "" + name.substr( 4 ) << endl;
    ```

## Exercises

- 21.4 (Fill in the Blanks) Fill in the blanks in each of the following:
  - a) Class string member function ________ converts a string to a pointer-based string.
  - b) Class string member function ________ is used for assignment.
  - c) ________ is the return type of function regex.
  - d) Class string member function ________ is used to retrieve a substring.

- 21.5 (True or False) State which of the following statements are true and which are false. If a statement is false, explain why.
  - a) strings are always null terminated.
  - b) Class string member function max_size returns the maximum size for a string.
  - c) Class string member function at can throw an out_of_range exception.
  - d) Class string member function begin returns an iterator.

- 21.6 (Find Code Errors) Find any errors in the following and explain how to correct them:
  - a) std::cout << s.data() << std::endl; // s is "hello"
  - b) erase( s.find( "x" ), 1 ); // s is "xenon"
  - c) 
    ```
    string& foo()
    {
        string s( "Hello" );
        ...
        return; // end function foo
    }
    ```

- 21.7 (Simple Encryption) Some information on the Internet may be encrypted with a simple algorithm known as "rot13," which rotates each character by 13 positions in the alphabet. Thus, "a" corresponds to "n," and "x" corresponds to "k." rot13 is an example of symmetric key encryption. With symmetric key encryption, both encrypter and decrypter use the same key.
  - a) Write a program that encrypts a message using rot13.
  - b) Write a program that decrypts the scrambled message using 13 as the key.
  - c) After writing the programs of part (a) and part (b), briefly answer the following question: If you did not know the key for part (b), how difficult do you think it would be to break the code? What if you had access to substantial computing power (e.g., supercomputers)? In Exercise 21.24 we ask you to write a program to accomplish this.

- 21.8 (Using string Iterators) Write a program using iterators that demonstrates the use of functions rbegin and rend.

- 21.9 (Words Ending in "ed" or "ay") Write a program that reads in several strings and prints only those ending in "er" or "ay". Only lowercase letters should be considered.

- 21.10 (string Concatenation) Write a program that separately inputs a first name and a last name and concatenates the two into a new string. Show two techniques for accomplishing this task.

- 21.11 (Hangman Game) Write a program that plays the game of Hangman. The program should pick a word (which is either coded directly into the program or read from a text file) and display the following:
  ```
  Guess the word: XXXXXX
  ```
  Each x represents a letter. The user tries to guess the letters in the word. The appropriate response yes or no should be displayed after each guess. After each incorrect guess, display the diagram with another body part filled. After seven incorrect guesses, the user should be hanged. The display should look as follows:
  ```
  0
  /|\
  / \
  |
  ```
  After each guess, display all user guesses. If the user guesses the word correctly, display Congratulations!! You guessed my word. Play again? yes/no

- 21.12 (Printing a string Backward) Write a program that inputs a string and prints the string backward. Convert all uppercase characters to lowercase and all lowercase characters to uppercase.

- 21.13 (Alphabetizing Animal Names) Write a program that uses the comparison capabilities introduced in this chapter to alphabetize a series of animal names. Only uppercase letters should be used for the comparisons.

- 21.14 (Cryptograms) Write a program that creates a cryptogram out of a string. A cryptogram is a message or word in which each letter is replaced with another letter. For example the string
  The bird was named squawk
  might be scrambled to form
  cin vrsj otz eths zxatop
  Spaces are not scrambled. In this particular case, 'T' was replaced with 'x', each 'a' was replaced with 'h', etc. Uppercase letters become lowercase letters in the cryptogram. Use techniques similar to those in Exercise 21.17.

- 21.15 (Solving Cryptograms) Modify Exercise 21.14 to allow the user to solve the cryptogram. The user should input two characters at a time: The first character specifies a letter in the cryptogram, and the second letter specifies the replacement letter. If the replacement letter is correct, replace the letter in the cryptogram with the replacement letter in uppercase.

- 21.16 (Counting Palindromes) Write a program that inputs a sentence and counts the number of palindromes in it. A palindrome is a word that reads the same backward and forward. For example, "tree" is not a palindrome, but "noon" is.

- 21.17 (Counting Vowels) Write a program that counts the total number of vowels in a sentence. Output the frequency of each vowel.

- 21.18 (String Insertion) Write a program that inserts the characters "*****" in the exact middle of a string.

- 21.19 (Erasing Characters from a string) Write a program that erases the sequences "by" and "BY" from a string.

- 21.20 (Reversing a string with Iterators) Write a program that inputs a line of text and prints the text backward. Use iterators in your solution.

- 21.21 (Reversing a string with Iterators using Recursion) Write a recursive version of Exercise 21.20.

- 21.22 (Using the erase Functions with Iterator Arguments) Write a program that demonstrates the use of the erase functions that take iterator arguments.

- 21.23 (Letter Pyramid) Write a program that generates the following from the string "abcdefghijklmnopqrstuvwxyz":
  ```
  a
  bcb
  cdecd
  defgfed
  efghgfef
  fghijhgf
  ghijklkjih
  hijklmlkji
  ijklmnopnmlkij
  jklmnopqrqponmlk
  klmnopqrstsrqponkl
  lmnopqrstuvwutsrqponml
  mnopqrstuvwxyxwvutsrqponm
  ```

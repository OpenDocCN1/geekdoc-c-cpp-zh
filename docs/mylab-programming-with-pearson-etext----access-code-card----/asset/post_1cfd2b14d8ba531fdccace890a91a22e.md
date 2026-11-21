
## 22.27 (Write Your Own String Searching Functions)
Write your own versions of the functions in Fig. 22.34 for searching strings.

## 22.28 (Write Your Own Memory Handling Functions)
Write your own versions of the functions in Fig. 22.41 for manipulating blocks of memory.

## 22.29 (What Does the Program Do?)
What does this program do?

```cpp
// Ex. 22.29: ex22_29.cpp
// What does this program do?
#include <iostream>
using namespace std;

bool mystery3( const char * const, const char * ); // prototype

int main()
{
   char string1[ 80 ], string2[ 80 ];

   cout << "Enter two strings: ";
   cin >> string1 >> string2;
   cout << "The result is " << mystery3( string1, string2 ) << endl;
} // end main

// What does this function do?
bool mystery3( const char *s1, const char *s2 )
{
   for ( ; *s1 != '\0' && *s2 != '\0'; ++s1, ++s2 )
   {
      if ( *s1 != *s2 )
         return false;
   } // end for

   return true;
} // end function mystery3
```

## 22.30 (Comparing Strings)
Write a program that uses function strcmp to compare two strings input by the user. The program should state whether the first string is less than, equal to or greater than the second string.

## 22.31 (Comparing Strings)
Write a program that uses function strncmp to compare two strings input by the user. The program should input the number of characters to compare. The program should state whether the first string is less than, equal to or greater than the second string.

## 22.32 (Randomly Creating Sentences)
Write a program that uses random number generation to create sentences. The program should use four arrays of pointers to char called article, noun, verb and preposition. The program should create a sentence by selecting a word at random from each array in the following order: article, noun, verb, preposition, article and noun. As each word is picked, it should be concatenated to the previous word in a character array that is large enough to hold the entire sentence. The words should be separated by spaces. When the final sentence is output, it should start with a capital letter and end with a period. The program should generate 20 such sentences.

The arrays should be filled as follows: The article array should contain the articles “the”, “a,” “one,” “some” and “any”; the noun array should contain the nouns “boy,” “girl,” “dog,” “town” and “car”; the verb array should contain the verbs “drove,” “jumped,” “ran,” “walked” and “skipped”; the preposition array should contain the prepositions “to,” “from,” “over,” “under” and “on”.

After completing the program, modify it to produce a short story consisting of several of these sentences. (How about a random term-paper writer?)

- **22.33 (Limericks)** A limerick is a humorous five-line verse in which the first and second lines rhyme with the fifth, and the third line rhymes with the fourth. Using techniques similar to those developed in Exercise 22.32, write a C++ program that produces random limericks. Polishing this program to produce good limericks is a challenging problem, but the result will be worth the effort!

- **22.34 (Pig Latin)** Write a program that encodes English language phrases into pig Latin. Pig Latin is a form of coded language often used for amusement. Many variations exist in the methods used to form pig Latin phrases. For simplicity, use the following algorithm: To form a pig Latin phrase from an English-language phrase, tokenize the phrase into words with function strtok. To translate each English word into a pig Latin word, place the first letter of the English word at the end of the English word and add the letters “ay.” Thus, the word “jump” becomes “umpjay,” the word “the” becomes “hetay” and the word “computer” becomes “omputercay.” Blanks between words remain as blanks. Assume that the English phrase consists of words separated by blanks, there are no punctuation marks and all words have two or more letters. Function printToken should display each word. [Hint: Each time a token is found in a call to strtok, pass the token pointer to function printToken and print the pig-Latin word.]

- **22.35 (Tokenizing Phone Numbers)** Write a program that inputs a telephone number as a string in the form (555) 555-5555. The program should use function strtok to extract the area code as a token, the first three digits of the phone number as a token, and the last four digits of the phone number as a token. The seven digits of the phone number should be concatenated into one string. Both the area code and the phone number should be printed.

- **22.36 (Tokenizing and Reversing a Sentence)** Write a program that inputs a line of text, tokenizes the line with function strtok and outputs the tokens in reverse order.

- **22.37 (Alphabetizing Strings)** Use the string-comparison functions discussed in Section 22.8 and the techniques for sorting arrays developed in Chapter 7 to write a program that alphabetizes a list of strings. Use the names of 10 towns in your area as data for your program.

- **22.38 (Write Your Own String Copy and Concatenation Functions)** Write two versions of each string-copy and string-concatenation function in Fig. 22.21. The first version should use array subscripting, and the second should use pointers and pointer arithmetic.

- **22.39 (Write Your Own String Comparison Functions)** Write two versions of each string-comparison function in Fig. 22.21. The first version should use array subscripting, and the second should use pointers and pointer arithmetic.

- **22.40 (Write Your Own String Length Function)** Write two versions of function strlen in Fig. 22.21. The first version should use array subscripting, and the second should use pointers and pointer arithmetic.

## Special Section: Advanced String-Manipulation Exercises

The preceding exercises are keyed to the text and designed to test your understanding of fundamental string-manipulation concepts. This section includes a collection of intermediate and advanced string-manipulation exercises. You should find these problems challenging, yet enjoyable. The problems vary considerably in difficulty. Some require an hour or two of program writing and implementation. Others are useful for lab assignments that might require two or three weeks of study and implementation. Some are challenging term projects.

- **22.41 (Text Analysis)** The availability of computers with string-manipulation capabilities has resulted in some rather interesting approaches to analyzing the writings of great authors. Much attention has been focused on whether William Shakespeare ever lived. Some scholars believe there is substantial evidence that Francis Bacon, Christopher Marlowe or other authors actually penned the masterpieces attributed to Shakespeare. Researchers have used computers to find similarities in the writings of these authors. This exercise examines three methods for analyzing texts with a computer. Thousands of texts, including Shakespeare, are available online at www.gutenberg.org.

  - a) Write a program that reads several lines of text from the keyboard and prints a table indicating the number of occurrences of each letter of the alphabet in the text. For example, the phrase

  > To be, or not to be: that is the question:
  > contains one 'a', two 'b's, no 'c's, etc.

  - b) Write a program that reads several lines of text and prints a table indicating the number of one-letter words, two-letter words, three-letter words, etc., appearing in the text. For example, the phrase

  > Whether 'tis nobler in the mind to suffer
  > contains the following word lengths and occurrences:

  | Wordlength | Occurrences |
  |---|---|
  | 1 | 0 |
  | 2 | 2 |
  | 3 | 1 |
  | 4 | 2 (including 'tis) |
  | 5 | 0 |
  | 6 | 2 |
  | 7 | 1 |

  - c) Write a program that reads several lines of text and prints a table indicating the number of occurrences of each different word in the text. The first version of your program should include the words in the table in the same order in which they appear in your text. For example, the lines

  > To be, or not to be: that is the question:
  > Whether 'tis nobler in the mind to suffer
  > contain the word 'to' three times, the word 'be' two times, the word 'or' once, etc. A more interesting (and useful) printout should then be attempted in which the words are sorted alphabetically.

## 22.42 (Word Processing)

One important function in word-processing systems is type justification—the alignment of words to both the left and right margins of a page. This generates a professional-looking document that gives the appearance of being set in type rather than prepared on a typewriter. Type justification can be accomplished on computer systems by inserting blank characters between the words in a line so that the rightmost word aligns with the right margin.

Write a program that reads several lines of text and prints this text in type-justified format. Assume that the text is to be printed on paper 8-1/2 inches wide and that one-inch margins are to be allowed on both the left and right sides. Assume that the computer prints 10 characters to the horizontal inch. Therefore, your program should print 6-1/2 inches of text, or 65 characters per line.

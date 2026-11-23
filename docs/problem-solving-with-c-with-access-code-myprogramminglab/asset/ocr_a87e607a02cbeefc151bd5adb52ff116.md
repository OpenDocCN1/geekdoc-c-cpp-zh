Note that if a digit is part of a word, then the digit is not changed to an "x". For example, note that john17 is NOT changed to johnxx. Include a loop that allows the user to repeat this calculation again until the user says she or he wants to end the program.

+   7. Write a program that can be used to train the user to use less sexist language by suggesting alternative versions of sentences given by the user. The program will ask for a sentence, read the sentence into a string variable, and replace all occurrences of masculine pronouns with gender-neutral pronouns. For example, it will replace “he” with “she or he”. Thus, the input sentence
+   
+   See an adviser, talk to him, and listen to him.
+   
+   should produce the following suggested changed version of the sentence:
+   
+   See an adviser, talk to her or him, and listen to her or him.
+   
+   Be sure to preserve uppercase letters for the first word of the sentence. The pronoun “his” can be replaced by “her (s)”); your program need not decide between “her” and “hers”. Allow the user to repeat this for more sentences until the user says she or he is done.
+   
+   This will be a long program that requires a good deal of patience. Your program should not replace the string “he” when it occurs inside another word, such as “here”. A word is any string consisting of the letters of the alphabet and delimited at each end by a blank, the end of the line, or any other character that is not a letter. Allow your sentences to be up to 100 characters long.

+   8. Write a sorting function that is similar to Display 7.12 in Chapter 7 except that it has an argument for a vector of ints rather than an array. This function will not need a parameter like number_used as in Display 7.12, since a vector can determine the number used with the member function size(). This sort function will have only this one parameter, which will be of a vector type. Use the selection sort algorithm (which was used in Display 7.12).

+   9. Redo Programming Project 6 from Chapter 7, but this time use vectors instead of arrays. (It may help to do the previous Programming Project first.)

+   10. Redo Programming Project 5 from Chapter 7, but this time use vectors instead of arrays. You should do either Programming Project 8 or 9 before doing this one. However, you will need to write your own (similar) sorting code for this project rather than using the sorting function from Programming Project 7 or 8 with no changes.

+   11. Write a program that inputs two string variables, first and last, each of which the user should enter with his or her name. First, convert both
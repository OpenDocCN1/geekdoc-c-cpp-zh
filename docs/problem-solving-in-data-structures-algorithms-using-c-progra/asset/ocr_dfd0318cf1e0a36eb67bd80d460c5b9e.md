# # Exercise

+   1. Design a number (ID) generator system that generate numbers between 0-99999999 (8-digits).
+   The system should support two functions:
+   a) int getNumber();
+   b) int requestNumber();

getNumber() function should find out a number that is not assigned, then marks it as assigned and return that number.
requestNumber() function checks the number is assigned or not. If it is assigned returns 0, else marks it as assigned and return 1.

Hint: You can keep a counter for assigning numbers. Whenever there is a getNumber() call you will check if that number is already assigned in a Hash-Table. If it is already assigned, then increase the counter and check again. If you find a number not in the Hash-Table then add it to Hashtable and increase the counter.
requestNumber() will look in the Hash-Table if the number is already taken, then it will return 0 else it will return 1 and mark that number as taken inside the Hash-Table.

+   2. Given a large string, find the most occurring words in the string. What is the Time Complexity of the above solution?
+   Hint:-

+   a. Create a Hashtable which will keep track of <word, frequency>
+   b. Iterate through the string and keep track of word frequency by inserting into Hash-Table.
+   c. When we have a new word, we will insert it into the Hashtable with frequency 1. For all repetition of the word, we will increase the frequency.
+   d. We can keep track of the most occurring words whenever we are increasing the frequency we can see if this is the most occurring word or not.
+   e. The Time Complexity is O(n) where n is the number of words in the string and Space Complexity is the O(m) where m is the unique
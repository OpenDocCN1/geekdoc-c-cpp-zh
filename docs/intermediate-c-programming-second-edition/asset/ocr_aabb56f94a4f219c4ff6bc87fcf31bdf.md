The program searches the array’s elements one by one. If binarySearchHelp were correct, the program would print: 1, 2, …, 9. When searching for 1, the arguments low and high change as shown in Table 16.5 (a). The problem occurs when low and high are both zero and binarySearchHelp returns −1 without checking whether arr[mid] is the same as key. Does this mistake binarySearchHelp to always return −1? Consider searching for 12, as shown in Table 16.5 (b). The function correctly returns 1.

TABLE 16.5: (a) Incorrect result. (b) Correct result.

| low | high | mid | arr[mid] | key || low | high | mid | arr[mid] | key |
|---|---|---|---|---||---|---|---|---|---|
| 0 | 9 | 4 | 65 | 1 || 0 | 9 | 4 | 65 | 12 |
| 0 | 3 | 1 | 12 | 1 || 0 | 3 | 1 | 12 | 12 |
| 0 | 0 | 0 | 1 | 1 || | | | | |
| | | (a) | | || | | (b) | | |

As you can see, this program sometimes produces correct results and sometimes produces incorrect results. This reinforces the need to have a strategy for testing. It is usually important to automate testing so that you can test many cases easily.

# 16.6 Problems

# 16.6.1 Shuffle Cards - 1

Many card games require shuffling cards. The purpose of shuffling cards is to make the result difficult to predict. Riffle shuffling is a widely used method for shuffling cards. The method has the following steps: (1) Divide a deck of cards into two groups, called the left deck and right deck (held by the left hand and the right hand). Each group has at least one card. The two groups may have different numbers of cards. This is one reason why the shuffling results are hard to predict. (2) Interleave the cards. Typically, the cards are released by the thumbs of the two hands. It is possible (in fact, likely) that the two thumbs are not perfectly coordinated and multiple cards from one hand are released at once. The order of cards in the left hand does not change: If one card is above another in the left hand, the former is still above the latter after interleaving the cards from the right hand. Similarly, the order of the cards in the right hand does not change.

Consider an example of three cards: A, 2, 3. There are two ways to divide these cards:

+   1. A in the left hand and 2, 3 in the right hand. For this case, there are three ways to insert A into the deck of 2, 3:
+      (a) insert A above 2. The result is A, 2, 3.
+      (b) insert A between 2 and 3. The result is 2, A, 3.
+      (c) insert A below 3. The result is 2, 3, A.

+   2. A, 2 in the left hand and 3 in the right hand. For this case, there are three ways to insert 3 into the deck of A, 2:
+      (a) insert 3 above A. The result is 3, A, 2.
+      (b) insert 3 between A and 2. The result is A, 3, 2.
+      (c) insert 3 below 2. The result is A, 2, 3.

Please notice that A, 2, 3 appears twice and 3, 2, A does not appear.
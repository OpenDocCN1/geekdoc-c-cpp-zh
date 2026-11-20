The program starts by creating the names and subjects arrays (lines 2–3). Then a nested loop starts to fill the score matrix. The outer loop iterates over the students, and the inner loop iterates over the subjects. Here’s how the program works: The outer loop starts with I = 1. Here name gets assigned to nameList[1], which is “Scott” (line 6).

The inner loop runs three times. The first time with J = 1, and subject gets assigned to subList[1], which is “Math” (line 8). Line 9 displays “Scott’s Math score: ”, and line 10 waits for the user’s input. The number entered by the user is saved in score[“Scott”][“Math”], and the inner loop repeats for J = 2. Now subject gets assigned to subList[2], which is “Science”. The program displays “Scott’s Science score: ”, waits for the user’s input, stores the entered number in score[“Scott”][“Science”], and repeats the inner loop with J = 3. Now subject gets assigned to subList[3], which is “Combat”, the program displays “Scott’s Combat score: ”, and stores the entered score in score[“Scott”][“Combat”]. This ends the inner loop.

The outer loop repeats with I = 2. This sets name to nameList[2], which is “Jean”, and the inner loop works again to fill score[“Jean”][“Math”], score[“Jean”][“Science”], and score[“Jean”][“Combat”]. The outer loop repeats with I = 3. This sets name to nameList[3], which is “Logan”, and the inner loop works again to fill score[“Logan”][“Math”], score[“Logan”][“Science”], and score[“Logan”][“Combat”]. Trace through this second version of the program to understand how it works. Thinking through what happens at each step is a great way to learn how matrices work!

# TRY IT OUT 17-4

Replace the statements that find the sum (lines 15–17) in Listing 17-4 with a For loop, as shown in the following code snippet:

```
sum = 0
For J = 1 To 3
    ' Add student's score in the Jth subject to sum
EndFor
```

# Common Operations on Numerical 2D Arrays

In this section, we’ll develop a useful set of subroutines that can perform common operations on a 2D array made up of numbers. We’ll use the sales of a fake company, Duckbuck Industries, whose December sales report is shown in Figure 17-6. The company has four stores (Beddy Byyz, UBroke I.T. Emporium, LAN Lord’s Cyber Store, and Mother Bored Electronics) and sells five types of products: Exploding Shoes (eShoes), the iShirt computer (iShirt), Shampoo, Dehydrated Water (dWater), and Invisible Hat (iHat). The numbers are the sales figures in thousands.
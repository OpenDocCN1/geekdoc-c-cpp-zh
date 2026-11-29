# SOURCE CODE FOR GUESS MY NUMBER

Take a look at the source code below. Read it through before you attempt to copy it out. Can you work out what it's doing and how it works?

+   1. Import random #Imports a module that deals with random numbers
+   2. No2Guess=random.randint (1,20) #Generates a random number between the upper and lower number
+   3. print ('I have guessed a number between 1 and 20. Can you work out what it is?')
+   4. #Initialise a variable called 'turn', this will increment to keep track of the number of turns
+   5. turn = 1
+   6. #Takes variable 'guess' and assigns it the value entered by the user
+   7. guess = int(input ("Enter your guess, you have 10 attempts"))
+   8. #Begin the loop - 'range (10)' gives the user 10 attempts
+   9. for loopCounter in range (10):
+   10. if guess == No2Guess: #Does the user's entry match the computer's number?
+   11. print ('Congratulations, you won!')
+   12. print ('You won in', turn, 'tries')
+   13. #Adds number of attempts to message
+   14. break
+   15. #Close the loop
+   16. elif guess > No2Guess: #Otherwise, is the user's entry higher?
+   17. print ('Too high')
+   18. guess = int(input("Enter another guess"))
+   19. turn +=1 #Increment the number of attempts by 1
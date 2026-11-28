inspect the exception object's other properties. The following uses a made-up CodedError Exception.

```
try { DoStuff(); }
catch (CodedErrorException e) when (e.ErrorCode == ErrorCodes.ConnectionFailure)
{
    ...
}
```

This catch block will only execute for CodedErrorExceptions whose ErrorCode property is ErrorCodes.ConnectionFailure.

# Challenge Exepti's Game 100 XP

On the Island of Exepti, you find the village of Exepti, which has seen little happiness and joy since the arrival of The Uncoded One. The Exeptians used to have a game that they played and called Cookie Exception. The village leader, Noit Pecxe, promises the warriors of Exepti will join you against the Uncoded One if you can recreate their ancient tradition in a program. Noit offers you the Medallion of Exceptions as well.

Cookie Exception is played by gathering nine chocolate chip cookies and one oatmeal raisin cookie. The cookies are mixed and put in a dark room with two players who can't see the cookies. Each player takes a turn picking a cookie randomly and shoving it in their mouth without seeing whether it is a delicious chocolate chip cookie or an awful oatmeal raisin cookie. If they pick wrong and eat the oatmeal raisin cookie, they lose. If their opponent eats the oatmeal raisin cookie, then they win.

# Objectives:

+   - The game will pick a random number between 0 and 9 (inclusive) to represent the oatmeal raisin cookie.
+   - The game will allow players to take turns picking numbers between 0 and 9.
+   - If a player repeats a number that has been already used, the program should make them select another. Hint: If you use a List<int> to store previously chosen numbers, you can use its Contains method to see if a number has been used before.
+   - If the number matches the one the game picked initially, an exception should be thrown, terminating the program. Run the program at least one time like this to see it crash.
+   - Put in a try/catch block to handle the exception and display the results.
+   - Answer this question: Did you make a custom exception type or use an existing one, and why did you choose what you did?
+   - Answer this question: You could write this program without exceptions, but the requirements demanded an exception for learning purposes. If you didn't have that requirement, would you have used an exception? Why or why not?
```
// Fig. 7.8: Craps.cs
// Craps class simulates the dice game craps.
using System;

class Craps
{
   // create random-number generator for use in method RollDice
   private static Random randomNumbers = new Random();

   // enumeration with constants that represent the game status
   private enum Status { Continue, Won, Lost }

   // enumeration with constants that represent common rolls of the dice
   private enum DiceNames
   {
      SnakeEyes = 2,
      Trey = 3,
      Seven = 7,
      YoLeven = 11,
      BoxCars = 12
   }

   // plays one game of craps
   static void Main()
   {
      // gameStatus can contain Continue, Won or Lost
      Status gameStatus = Status.Continue;
      int myPoint = 0; // point if no win or loss on first roll

      int sumOfDice = RollDice(); // first roll of the dice

      // determine game status and point based on first roll
      switch ((DiceNames) sumOfDice)
      {
         case DiceNames.Seven: // win with 7 on first roll
            case DiceNames.YoLeven: // win with 11 on first roll
               gameStatus = Status.Won;
               break;

         case DiceNames.SnakeEyes: // lose with 2 on first roll
            case DiceNames.Trey: // lose with 3 on first roll
            case DiceNames.BoxCars: // lose with 12 on first roll
               gameStatus = Status.Lost;
               break;

         default: // did not win or lose, so remember point
            gameStatus = Status.Continue; // game is not over
            myPoint = sumOfDice; // remember the point
            Console.WriteLine("Point is {0}", myPoint);
            break;
      }

      // while game is not complete
```

Fig. 7.8 | Craps class simulates the dice game craps. (Part 1 of 3.)
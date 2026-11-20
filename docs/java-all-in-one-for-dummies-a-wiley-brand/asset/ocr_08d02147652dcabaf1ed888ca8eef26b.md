As you can see, this version of the Player class overrides the move method and uses a better algorithm to pick its move. (Again, to keep the illustration simple, I don't show the code that actually chooses the move.)

The next thing to do is write a short class that uses these two Player classes to play a game. This class contains a method named playTheGame that accepts two Player objects. It calls the move method of the first player and then calls the move method of the second player:

```
public class TicTacToeApp
{
   public static void main(String[] args)
   {
      Player p1 = new Player();
      Player p2 = new BetterPlayer();
      playTheGame(p1, p2);
   }

   public static void playTheGame(Player p1, Player p2)
   {
      p1.move();
      p2.move();
   }
}
```

Notice that the playTheGame method doesn't know which of the two players is the basic player and which is the better player. It simply calls the move method for each Player object.

When you run this program, the following output is displayed on the console:

```
Basic player says:
I'll take the first open square!
Better player says:
I'm looking for a good move...
```

When the move method for p1 is called, the move method of the Player class is executed. But when the move method for p2 is called, the move method of the BetterPlayer class is called.

Java knows to call the move method of the BetterPlayer subclass because it uses a technique called late binding. Late binding simply means that when the compiler can't tell for sure what type of object a variable references, it doesn't hard-wire the method calls when the program is compiled. Instead, it waits until the program is executing to determine exactly which method to call.

![](bbox=[0.13, 0.78, 0.22, 0.88])
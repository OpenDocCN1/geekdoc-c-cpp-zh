
called upcasting, and Java does it automatically, so you don't have to code a casting operator. Thus the following code is legal:

```
Ball b = new BaseBall();
```

Here an object of type BaseBall is created. Then a reference to this object is assigned to the variable b, whose type is Ball, not BaseBall.

Now suppose that you have a method in a ball-game application named hit that's declared like this:

```
public void hit(Ball b)
```

In other words, this method accepts a Ball type as a parameter. When you call this method, you can pass it either a Ball object or a BaseBall object, because BaseBall is a subclass of Ball. So the following code works:

```
BaseBall b1 = new BaseBall();
hit(b1);
Ball b2 = b1;
hit(b2);
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_295_0.png)

Automatic casting doesn't work the other way, however. Thus you can't use a Ball object where a BaseBall object is called for. Suppose your program has a method declared like this:

```
public void toss(BaseBall b)
```

Then the following code does not compile:

```
Ball b = new BaseBall();
toss(b); // error: won't compile
```

You can explicitly cast the b variable to a BaseBall object, however, like this:

```
Ball b = new BaseBall();
toss((BaseBall) b);
```

Note that the second statement throws an exception of type ClassCastException if the object referenced by the b variable isn't a BaseBall object. So the following code won't work:

```
Ball b = new SoftBall();
toss((BaseBall) b); // error: b isn't a SoftBall
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_296_0.png)

What if you want to call a method that's defined by a subclass from an object that's referenced by a variable of the superclass? Suppose that the SoftBall class has a method named riseBall that isn't defined by the Ball class. How can you call it from a Ball variable? One way to do that is to create a variable of the subclass and then use an assignment statement to cast the object.

```
Ball b = new SoftBall();
SoftBall s = (SoftBall)b; // cast the Ball to a
s.riseBall(); // SoftBall
```

But there's a better way: Java lets you cast the Ball object to a SoftBall and call the riseBall method in the same statement. All you need is an extra set of parentheses, like this:

```
Ball b = new SoftBall();
((SoftBall) b).riseBall();
```

Here the expression ((SoftBall) b) returns the object referenced by the b variable, cast as a SoftBall. Then you can call any method of the SoftBall class by using the dot operator. (This operator throws a ClassCastException if b is not a SoftBall object.)

![](img/a7a3ea72276c112c1453bb006c12f3e8_296_1.png)

## Determining an Object's Type

As described in the preceding section, a variable of one type can possibly hold a reference to an object of another type. If SalariedEmployee is a subclass of the Employee class, the following statement is perfectly legal:

```
Employee emp = new SalariedEmployee();
```

Here the type of the emp variable is Employee, but the object it refers to is a SalariedEmployee.

Suppose you have a method named getEmployee whose return type is Employee but that actually returns either a SalariedEmployee or an HourlyEmployee object:

```
Employee emp = getEmployee();
```

In many cases, you don't need to worry about which type of employee this method returns, but sometimes you do. Suppose that the SalariedEmployee class extends the Employee class by adding a method named getFormattedSalary, which returns the employee's salary formatted as currency. Similarly, the HourlyEmployee class extends the Employee class with a getFormattedRate method that returns the employee's hourly pay rate formatted as currency. Then you'd need to know which type of employee a particular object is, to know whether you should call the getFormattedSalary method or the getFormattedRate method to get the employee's pay.

To tell what type of object has been assigned to the emp variable, you can use the instanceof operator, which is designed specifically for this purpose. Here's the preceding code rewritten with the instanceof operator:

```
Employee emp = getEmployee();
String msg;
if (emp instanceof SalariedEmployee)
{
   msg = "The employee's salary is ";
   msg += ((SalariedEmployee) emp).getFormattedSalary();
}
else
{
   msg = "The employee's hourly rate is ";
   msg += ((HourlyEmployee) emp).getFormattedRate();
}
System.out.println(msg);
```

Here the instanceof operator is used in an if statement to determine the type of the object returned by the getEmployee method. Then the emp can be cast without fear of ClassCastException.

## Poly What?

The term polymorphism refers to the ability of Java to use base class variables to refer to subclass objects; to keep track of which subclass an object belongs to; and to use overridden methods of the subclass, even though the subclass isn't known when the program is compiled.

This sounds like a mouthful, but it's not hard to understand when you see an example. Suppose that you're developing an application that can play the venerable game Tic-Tac-Toe. You start by creating a class named Player

that represents one of the players. This class has a public method named move that returns an int to indicate which square of the board the player wants to mark:

```
class Player
{
    public int move()
    {
        for (int i = 0; i < 9; i++)
        {
            System.out.println(
            "\nThe basic player says: ");
            System.out.println(
            "I'll take the first open square!");
            return firstOpenSquare();
        }
        return -1;
    }

    private int firstOpenSquare()
    {
        int square = 0;
        // code to find the first open square goes here
        return square;
    }
}
```

This basic version of the Player class uses a simple strategy to determine what its next move should be: It chooses the first open square on the board. This strategy stokes your ego by letting you think you can beat the computer every time. (To keep the illustration simple, I omit the code that actually chooses the move.)

Now you need to create a subclass of the Player class that uses a more intelligent method to choose its next move:

```
class BetterPlayer extends Player
{
    public int move()
    {
        System.out.println("\nThe better player says: ");
        System.out.println(
        "I'm looking for a good move...");
        return findBestMove();
    }

    private int findBestMove()
    {
        int square;
        // code to find the best move goes here
        return square;
    }
}
```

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

![](img/a7a3ea72276c112c1453bb006c12f3e8_299_0.png)

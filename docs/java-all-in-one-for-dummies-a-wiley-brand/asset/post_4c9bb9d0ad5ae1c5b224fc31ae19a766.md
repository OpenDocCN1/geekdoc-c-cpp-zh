
The problem here isn't with declaring the variable b as a Ball; It's using the new keyword with the Ball class in an attempt to create a Ball object. Because Ball is an abstract class, you cannot use it to create an object instance.

You can create a subclass from an abstract class like this:

```
public class BaseBall extends Ball
{
   public int hit(int batSpeed)
   {
      // code that implements the hit method goes here
   }
}
```

When you subclass an abstract class, the subclass must provide an implementation for each abstract method in the abstract class. In other words, it must override each abstract method with a nonabstract method. (If it doesn't, the subclass is also abstract, so it can't be instantiated either.)

![](img/a7a3ea72276c112c1453bb006c12f3e8_306_0.png)

Abstract classes are useful when you want to create a generic type that is used as the superclass for two or more subclasses, but the superclass itself doesn't represent an actual object. If all employees are either salaried or hourly, for example, it makes sense to create an abstract Employee class, and then use it as the base class for the SalariedEmployee and HourlyEmployee subclasses.

Here are a few additional points to ponder concerning abstract classes:

- Not all the methods in an abstract class have to be abstract. A class can provide an implementation for some of its methods but not others. In fact, even if a class doesn't have any abstract methods, you can still declare it as abstract. (In that case, the class can't be instantiated.)
- A private method can't be abstract. That makes sense, because a subclass can't override a private method, and abstract methods must be overridden.
- Although you can't create an instance of an abstract class, you can declare a variable by using an abstract class as its type. Then use the variable to refer to an instance of any of the subclasses of the abstract class.
- A class can't specify both abstract and final. That would cause one of those logical paradoxes that result in the annihilation of the universe. Well, ideally, the effect would be localized. But the point is that because an abstract class can be used only if you subclass it, and because a final class can't be subclassed, letting you specify both abstract and final for the same class doesn't make sense.

![](img/a7a3ea72276c112c1453bb006c12f3e8_306_1.png)

Abstract classes are used extensively in the Java API. Many of the abstract classes have names that begin with Abstract — such as AbstractBorder, AbstractCollection, and AbstractMap — but most of the abstract classes don't. The InputStream class (used by System.in) is abstract, for example.

## Using Interfaces

An interface is similar to an abstract class, but an interface can include only abstract methods and final fields (constants), and an interface can't be used as a base class. A class implements an interface by providing code for each method declared by the interface.

Interfaces have two advantages over inheritance:

- Interfaces are easier to work with than an abstract class, because you don't have to worry about providing any implementation details in the interface.
- A class can extend only one other class, but it can implement as many interfaces as you need.

The following sections describe the details of creating and using interfaces.

### Creating a basic interface

Here's a basic interface that defines a single method, named Playable, that includes a single method named play:

```
public interface Playable
{
    void play();
}
```

This interface declares that any class that implements the Playable interface must provide an implementation for a method named play that accepts no parameters and doesn't return a value.

This interface has a few interesting details:

- The interface itself is declared as public so that it can be used by other classes. Like a public class, a public interface must be declared in a file with the same name. Thus this interface must be in a file named Playable.java.
- The name of the interface (Playable) is an adjective. Most interfaces are named with adjectives rather than nouns because they describe some additional capability or quality of the classes that implement the interface. Thus classes that implement the Playable interface represent objects that can be played.

In case you haven't been to English class in a while, an _adjective_ is a word that modifies a noun. You can convert many verbs to adjectives by adding -able to the end of the word — _playable_, _readable_, _drivable_, and _stoppable_, for example. This type of adjective is commonly used for interface names.

- Another common way to name interfaces is to combine an adjective with a noun to indicate that the interface adds some capability to a particular type of object. You could call an interface that provides methods unique to card games CardGame, and this interface might have methods such as deal, shuffle, and getHand.

- All the methods in an interface are assumed to be public and abstract. If you want, you can code the public and abstract keywords on interface methods. That kind of coding is considered to be bad form, however, because it might indicate that you think the default is private and not abstract.

### Implementing an interface

To implement an interface, a class must do two things:

- It must specify an implements clause on its class declaration.
- It must provide an implementation for every method declared by the interface.

Here's a class that implements the Playable interface:

```
public class TicTacToe implements Playable
{
   // additional fields and methods go here

   public void play()
   {  // code that plays the game goes here
   }

   // additional fields and methods go here
}
```

Here the declaration for the TicTacToe class specifies implements Playable. Then the body of the class includes an implementation of the play method.

A class can implement more than one interface:

```
public class Hearts implements Playable, CardGame
{
   // must implement methods of the Playable
   // and CardGame interfaces
}
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_309_0.png)

Here, the Hearts class implements two interfaces: Playable and CardGame. A class can possibly inherit a superclass and implement one or more interfaces. Here's an example:

```
public class Poker extends Game
    implements Playable, CardGame
{
    // inherits all members of the Game class
    // must implement methods of the Playable
    // and CardGame interfaces
}
```

### Using an interface as a type

In Java, an interface is a kind of type, just like a class. As a result, you can use an interface as the type for a variable, parameter, or method return value.

Consider this snippet of code:

```
Playable game = getGame();
game.play();
```

Here I assume that the getGame method returns an object that implements the Playable interface. This object is assigned to a variable of type Playable in the first statement. Then the second statement calls the object's play method.

For another (slightly more complex) example, suppose that you have an interface named Dealable defining a method named deal that accepts the number of cards to deal as a parameter:

```
public interface Dealable
{
    void deal(int cards);
}
```

Now suppose that you have a method called startGame that accepts two parameters: a Dealable object and a String that indicates what game to play. This method might look something like this:

```
private void startGame(Dealable deck, String game)
{
    if (game.equals("Poker"))
        deck.deal(5);
    else if (game.equals("Hearts"))
        deck.deal(13);
    else if (game.equals("Gin"))
        deck.deal(10);
}
```

Assuming that you also have a class named CardDeck that implements the Dealable interface, you might use a statement like this example to start a game of Hearts:

```
Dealable d = new CardDeck();
startGame(d, "Hearts");
```

Notice that the variable d is declared as a Dealable. You could just as easily declare it as a CardDeck:

```
CardDeck d = new CardDeck();
startGame(d, "Hearts");
```

Because the CardDeck class implements the Dealable interface, it can be passed as a parameter to the startGame method.

### More Things You Can Do with Interfaces

There's more to interfaces than just creating abstract methods. The following sections describe some additional interesting things you can do with interfaces. Read on...

### Adding fields to an interface

Besides abstract methods, an interface can include final fields — that is, constants. Interface fields are used to provide constant values that are related to the interface. For example:

```
public interface GolfClub
{
int DRIVER = 1;
int SPOON = 2;
int NIBLICK = 3;
int MASHIE = 4;
}
```

Here any class that implements the GolfClub interface has these four fields (that is, constants) available.

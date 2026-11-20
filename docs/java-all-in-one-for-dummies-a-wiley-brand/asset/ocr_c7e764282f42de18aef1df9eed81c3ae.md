In case you haven't been to English class in a while, an _adjective_ is a word that modifies a noun. You can convert many verbs to adjectives by adding -able to the end of the word — _playable_, _readable_, _drivable_, and _stoppable_, for example. This type of adjective is commonly used for interface names.

+   Another common way to name interfaces is to combine an adjective with a noun to indicate that the interface adds some capability to a particular type of object. You could call an interface that provides methods unique to card games CardGame, and this interface might have methods such as deal, shuffle, and getHand.

+   All the methods in an interface are assumed to be public and abstract. If you want, you can code the public and abstract keywords on interface methods. That kind of coding is considered to be bad form, however, because it might indicate that you think the default is private and not abstract.

# Implementing an interface

To implement an interface, a class must do two things:

+   It must specify an implements clause on its class declaration.

+   It must provide an implementation for every method declared by the interface.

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
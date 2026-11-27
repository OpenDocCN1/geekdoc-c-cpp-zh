to derive the show function as you declare user-defined data types. It works like this:

```
Download haskell/cards-with-show.hs
module Main where
data Suit = Spades | Hearts deriving (Show)
data Rank = Ten | Jack | Queen | King | Ace deriving (Show)
type Card = (Rank, Suit)
type Hand = [Card]
```

Notice we added a few alias types to our system. A Card is a tuple with a rank and a suit, and a Hand is a list of cards. We can use these types to build new functions:

```
value :: Rank -> Integer
value Ten = 1
value Jack = 2
value Queen = 3
value King = 4
value Ace = 5
cardValue :: Card -> Integer
cardValue (rank, suit) = value rank
```

For any card game, we need to be able to assign the ranks of a card. That's easy. The suit really doesn't play a role. We simply define a function that computes the value of a Rank and then another that computes a cardValue. Here's the function in action:

```
*Main> :load cards-with-show.hs       ( cards-with-show.hs, interpreted )
[1 of 1] Compiling Main             ( cards-with-show.hs, interpreted )
Ok, modules loaded: Main.
*Main> cardValue (Ten, Hearts)
1
```

We're working with a complex tuple of user-defined types. The type system keeps our intentions clear, so it's easier to reason about what's happening.

# Functions and Polymorphism

Earlier, you saw a few function types. Let's look at a simple function:

```
backwards [] = []
backwards (h:t) = backwards t ++ [h]
```

We could add a type to that function that looks like this:

```
backwards :: Hand -> Hand
...
```
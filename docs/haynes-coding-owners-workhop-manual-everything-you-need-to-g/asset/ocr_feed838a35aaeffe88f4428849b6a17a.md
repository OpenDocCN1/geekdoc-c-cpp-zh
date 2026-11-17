followed by a range of numbers to generate a number in that range:

# LISTING 103:

```
import random
random.seed()
print("100 random numbers between 1 and 10")
for x in range(0, 100):
    print(random.randint(1, 10), end="")
print("")
```

A typical use of random numbers is to perform a specific action when a certain number is generated. Going back to our enemy spaceship example, let’s say it’s on the top of the screen, moving left and right, and the player is at the bottom (Space Invaders style). We want the enemy to occasionally move **down** on the screen, but not at regular intervals – we want to surprise the player!

So for every time the enemy moves left and right, there should be a random chance that it moves downwards as well. We can set this chance as 20% of its regular moves, by generating a number between 1 and 5, and only moving down when 1 comes up. This program has a loop simulating 20 moves of the enemy, showing ‘moving down’ 20% of the time (1 in 5) and ‘staying still’ for the rest:

![](bbox=[0.056, 0.633, 0.48, 0.923])

# LISTING 104:

```
import random
random.seed()
for x in range(1, 21):
    print("Move:", x, end="")
    myrandom = random.randint(1, 5)
    if myrandom == 1:
        print(" - moving down")
    else:
        print(" - staying still")
```

Run this program a few times, and you’ll see that the results are always different (or at least should be, but as with everything random, there’s a chance that the same set of results can come up!). On average, the ‘moving down’ message should occur roughly 20% of the time, but it will vary.

You can use random numbers for all sorts of things – choosing elements in a tuple or list, choosing cards from a deck in a poker game, and much more. See **https://docs.python.org/3/library/random.html** for a list of other random-related routines.

> # Tip
> 
> An alternative to ‘random.randint’ is ‘random.randrange’, which takes three parameters: a starting number, an ending number, and a gap between possible results – so if you wanted to generate an odd random number between 1 and 20, you’d use ‘random.randrange(1, 20, 2)’. The 2 at the end here means: after 1, there should be a gap of 2 until the next possible result, which is 3. Then another gap of 2 so the next possible result is 5, and on it goes...
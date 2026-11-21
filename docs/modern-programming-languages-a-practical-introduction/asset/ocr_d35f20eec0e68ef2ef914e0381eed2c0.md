The problem is based on an old riddle. A man is traveling with a wolf, a goat, and a cabbage. He comes to the west bank of a river and wants to cross. A tiny rowboat is available, but it is so small that the man can take at most one of his possessions with him in the boat. If he leaves the goat and the cabbage alone together, the goat will eat the cabbage. If he leaves the wolf and the goat alone together, the wolf will eat the goat. How can the man get to the east bank without losing any of his possessions?

To solve this problem, represent a configuration using a list that tells which side of the river each thing is on in a fixed order—man, wolf, goat, cabbage. (Ignore the boat, which will always be on the same side of the river as the man.) The two sides of the river will be the atoms e and w. So the initial configuration is [w,w,w,w]; everything is on the west side of the river. If the man first takes the wolf across, the resulting configuration is [e,e,w,w]. Of course, in that configuration, the goat eats the cabbage, so that would not be a wise move. The desired final configuration is [e,e,e,e]. None of the intermediate configurations can have the wolf and the goat, or the goat and the cabbage, alone together on either side of the river.

In each move, the man crosses the river taking at most one possession with him. So there are four basic moves, which will be represented with four atoms—wolf, goat, cabbage, or nothing—indicating what the man takes with him as he crosses. Each move transforms one configuration to another. This can be written in Prolog as a predicate move(Config, Move, NextConfig), where Config is a configuration, Move is one of the four basic moves, and NextConfig is the configuration that results from applying that move to the first configuration. For example, the goal move([w,w,w,w],wolf,[e,e,e,w]) would succeed. That could be encoded with a fact:

```
move([w,w,w,w],wolf,[e,e,e,w]).
```

But it would take too many such facts to encode all the possible moves. One way to get more power from the same basic fact is to note that, for this move, the goat and cabbage do not change positions. So if it were written like this, it could cover more cases:

```
move([w,w,Goat,Cabbage],wolf,[e,e,Goat,Cabbage]).
```

There's a similar fact for moving the wolf from east to west. Both directions could be covered with one rule, like this:
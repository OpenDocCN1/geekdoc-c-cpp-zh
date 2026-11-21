```
?- forward.
That is not a legal move.
You are at a fork in the path.
true.
```

Next, the game includes an ogre, who kills the player in a fanciful and grisly manner if they meet:

```
/*
If you and the ogre are at the same place, it
kills you.
*/
ogre :-
at(ogre,Loc),
at(you,Loc),
write('An ogre sucks your brain out through\n'),
write('your eye sockets, and you die.\n'),
retract(at(you,Loc)),
assert(at(you,done)),
!
/*
But if you and the ogre are not in the same place,
nothing happens.
*/
ogre.
```

The goal ogre always succeeds: it succeeds by killing the player if the player and ogre are at the same location, or by doing nothing otherwise. Note again the use of the final cut to get that “otherwise” behavior: an ogre goal will succeed using the second clause only if it fails using the first clause. This predicate will have to be called each time the player (or the ogre) moves. A similar approach can be used to implement the special behaviors of the treasure (the player wins if he or she finds it) and the cliff (the player falls off and dies if he or she goes here):

```
/*
If you and the treasure are at the same place, you
win.
*/
treasure :-
at(treasure,Loc),
at(you,Loc),
write('There is a treasure here.\n'),
write('Congratulations, you win!\n'),
retract(at(you,Loc)),
assert(at(you,done)),
!
/*
```
```
But if you and the treasure are not in the same
place, nothing happens.
/*
treasure.
*/
/* If you are at the cliff, you fall off and die.
cliff :-
    at(you,cliff),
    write('You fall off and die.\n'),
    retract(at(you,cliff)),
    assert(at(you,done)).
*/
/* But if you are not at the cliff nothing happens.
cliff.
*/
```

Winning and losing are handled by establishing a special at fact: at(you,done). The main loop for the game lets the user move around until at(you,done) is achieved:

```
/*
Main loop. Stop if player won or lost.
*/
main :-
    at(you,done),
    write('Thanks for playing.\n'),
    !.
/*
Main loop. Not done, so get a move from the user
and make it. Then run all our special behaviors.
Then repeat.
*/
main :-
    write('\nNext move - '),
    read(Move),
    call(Move),
    ogre,
    treasure,
    cliff,
    main.
```

This uses a predefined predicate not seen before: call(X) treats the term X, whatever it is, as a goal. That allows the program to take the move the user typed in and
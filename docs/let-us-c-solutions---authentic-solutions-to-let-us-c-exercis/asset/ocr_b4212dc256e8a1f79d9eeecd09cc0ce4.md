```
printf ( "Matches won by the college are: %d\n", count ) ;
if ( count >= 5 )
{
printf ( "College won Champion of Champions trophy\n" ) ;
printf ( "The games won by the college are:\n" ) ;
if ( ( game & 1 == 1 ) / * bit 0 * /
printf ( "Cricket\n" ) ;
if ( ( game & 2 ) == 2 ) / * bit 1 * /
printf ( "Basketball\n" ) ;
if ( ( game & 4 ) == 4 ) / * bit 2 * /
printf ( "Football\n" ) ;
if ( ( game & 8 ) == 8 ) / * bit 3 * /
printf ( "Hockey\n" ) ;
if ( ( game & 16 ) == 16 ) / * bit 4 * /
printf ( "Lawn tennis\n" ) ;
if ( ( game & 32 ) == 32 ) / * bit 5 * /
printf ( "Table tennis\n" ) ;
if ( ( game & 64 ) == 64 ) / * bit 6 * /
printf ( "Carrom\n" ) ;
if ( ( game & 128 ) == 128 ) / * bit 7 * /
printf ( "Chess\n" ) ;
}
return 0 ;
}
```

(b) An animal could be a canine (dog, wolf, fox, etc.), a feline (cat, lynx, jaguar, etc.), a cetacean (whale, narwhal, etc.) or a marsupial (koala, wombat, etc.). The information whether a particular animal is canine, feline, cetacean, or marsupial is stored in bit number 0, 1, 2 and 3 respectively of an integer variable type. Bit number 4 of the variable type stores the information about whether the animal is Carnivore or Herbivore.

For the following animal, complete the program to determine whether the animal is an herbivore or a carnivore. Also determine whether the animal is a canine, feline, cetacean or a marsupial.

```
struct animal
{
char name[ 30 ] ;
int type ;
}
```
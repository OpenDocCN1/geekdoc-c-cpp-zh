```
// create equal engine and generate numbers
std::default_random_engine dre2; // same initial state as dre
printNumbers(dre2);

// create engine with initial state specified by a seed
std::default_random_engine dre3(42);
printNumbers(dre3);

// save state of engine dre
std::stringstream engineState;
engineState << dre;

// generate numbers according to current state of dre
printNumbers(dre);

// restore saved state of engine dre and create numbers again
engineState >> dre;
printNumbers(dre);

// restore saved state of engine dre, skip 2 numbers and create numbers again
engineState.clear(); // clear EOF bit
engineState.seekg(0); // and move read position to the beginning
engineState >> dre;
dre.discard(2);
printNumbers(dre);
}
```

The program might have the following output:⁴

16807 282475249 1622650073 984943658 1144108930 470211272
16807 282475249 1622650073 984943658 1144108930 470211272
705894 1126542223 1579310009 565444343 807934826 421520601
101027544 457850878 145877799 232007237709 823564440 1115438165
101027544 1457850878 145877799 232007237709 823564440 1115438165
1458777993 2007237709 823564440 1115438165 1784484492 74243042

After declaring a random-number engine (the default one in this case), we can use operator () to generate values:

```
std::default_random_engine dre;
...
dre()
```

⁴ The exact output differs because the default_random_engine is implementation-defined. The values here match a definition of default_random_engine as minstd_rand0.
Computer programs are everywhere in the modern world. Modern cars have systems that rely on extremely complex programs to control everything from the car's heating system to its brakes. Airliners have computerised “fly-by-wire” systems that almost allow them to navigate and fly themselves. Anyone who drives a car or flies on an airliner is placing a lot of trust in these computer programs and by implication in the skills of the programmers who wrote them; if the programs failed by producing the wrong results the consequences could be catastrophic. Remember that all these programs were at some point written by a human programmer and that humans often make mistakes. That is why all these programs were also very thoroughly tested before anyone was allowed to use them in any sort of potentially costly or dangerous situation.

Testing programs is another important part of software engineering. For a computer system to be truly useful its users must be confident that the system functions correctly and that the results it produces are correct and reliable. The process of testing a computer program to ensure its accuracy and reliability is in many ways much more important than the process of writing the program itself.

# Testing a simple program

Cilla's most impressive program for working out how many cricket teams the ducks can form will serve as an example of how a simple program can be tested. This program takes the number of ducks who want to play cricket on an afternoon and displays how many teams there should be and how many ducks are left over” and will have to be substitutes. The process of testing this program thoroughly is quite complex, even though the program itself is very small and straightforward.

Here is the program again:

```
/* CricketScheduler.java - Cilla's cricket scheduling software
   Author     : GPH
   Date       : 8th June 2003
   Tested on  : Linux (Red Hat 8.0), JDK 1.4.1
*/
public class CricketScheduler
{
   public int getNumTeams(int num, int size)
   {
      return num / size;
   }
   public int getRemainder (int num, int size)
   {
      return num % size;
   }
}
```

1 Admittedly the results of an error in this program are unlikely to be as catastrophic as, say, an error in a fly-by-wire system but an enraged waterfowl that has lost out when there's a chance to play cricket is not a pleasant thing.
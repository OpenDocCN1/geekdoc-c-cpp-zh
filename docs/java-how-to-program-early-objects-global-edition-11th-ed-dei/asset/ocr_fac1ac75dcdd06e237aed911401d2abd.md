that method values of an enum type returns an array that contains all the constants of the enum type. Lines 44–49 use enhanced for statements to construct 52 new cards. The shuffling occurs in line 52, which calls static Collections method shuffle to shuffle the Cards. Method shuffle requires a List argument, so we must obtain a List view of the array before we can shuffle it. Line 51 invokes static method asList of class Arrays to get a List view of the deck array.

Method printCards (lines 56–62) displays the deck of cards in four columns. In each iteration of the loop, lines 59–60 output a card left-justified in a 19-character field followed by either a newline or an empty string based on the number of cards output so far. If the number of cards is divisible by 4, a newline is output; otherwise, the empty string is output. Note that line 60 uses System method lineSeparator to get the platform-independent newline character to output after every four cards.

# 16.7.3 Methods reverse, fill, copy, max and min

Class Collections provides methods for reversing, filling and copying Lists. Collections method reverse reverses the order of the elements in a List, and method fill overwrites elements in a List with a specified value. The fill operation is useful for reinitializing a List. Method copy takes two arguments—a destination List and a source List. Each element in the source List is copied to the destination List. The destination List must be at least as long as the source List; otherwise, an IndexOutOfBoundsException occurs. If the destination List is longer, the elements not overwritten are unchanged.

Each method we've seen so far operates on Lists. Methods min and max each operate on any Collection. Method min returns the smallest element in a Collection, and method max returns the largest element in a Collection. Both of these methods can be called with a Comparator object as a second argument to perform custom comparisons of objects, such as the TimeComparator in Fig. 16.9. Figure 16.11 demonstrates methods reverse, fill, copy, max and min.

```
1 // Fig. 16.11: Algorithms1.java
2 // Collections methods reverse, fill, copy, max and min.
3 import java.util.List;
4 import java.util.Arrays;
5 import java.util.Collections;
6
7 public class Algorithms1 {
8 public static void main(String[] args) {
9 // create and display a List<Character>
10 Character> letters = {'P', 'C', 'M'}; // get list
11 List<Character> list = Arrays.asList(letters); // get list
12 System.out.printIn("list contains: ");
13 output(list);
14
15 // reverse and display the List<Character>
16 Collections.reverse(list); // reverse order the elements
17 System.out.printf("%nAfter calling reverse, list contains:%n");
18 output(list);
19 }
```
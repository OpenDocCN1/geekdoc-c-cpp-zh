```
// Fig. 17.12: ArraysAndStreams2.java
// Demonstrating lambdas and streams with an array of Strings.
import java.util.Arrays;
import java.util.Comparator;
import java.util.stream.Collectors;

public class ArraysAndStreams2 {
   public static void main(String[] args) {
      String strings =
         {"Red", "orange", "Yellow", "green", "Blue", "indigo", "Violet"};

      // display original strings
      System.out.printf("Original strings: %s%n", Arrays.asList(strings));

      // strings in uppercase
      System.out.printf("strings in uppercase: %s%n",
         Arrays.stream(strings)
            .map(String::toUpperCase)
            .collect(Collectors.toList()));

      // strings less than "n" (case insensitive) sorted ascending
      System.out.printf("strings less than n sorted ascending: %s%n",
         Arrays.stream(strings)
            .filter(s -> s.compareToIgnoreCase("n") < 0)
            .sorted(String.CASE_INSENSITIVE_ORDER)
            .collect(Collectors.toList()));

      // strings less than "n" (case insensitive) sorted descending
      System.out.printf("strings less than n sorted descending: %s%n",
         Arrays.stream(strings)
            .filter(s -> s.compareToIgnoreCase("n") < 0)
            .sorted(String.CASE_INSENSITIVE_ORDER.reversed())
            .collect(Collectors.toList()));
   }
}
```

> Original strings: [Red, orange, Yellow, green, Blue, indigo, Violet]
> strings in uppercase: [RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET]
> strings less than n sorted ascending: [Blue, green, indigo]
> strings less than n sorted descending: [indigo, green, Blue]

Fig. 17.12 | Demonstrating lambdas and streams with an array of Strings.

# 17.11.1 Mapping Strings to Uppercase

The stream pipeline in lines 17–19

```
Arrays.stream(strings)
   .map(String::toUpperCase)
   .collect(Collectors.toList()));
```

displays the Strings in uppercase letters. To do so, line 17 creates a Stream<String> from the array strings, then line 18 maps each String to its uppercase version by calling String instance method toUpperCase on each stream element.
# 19.2 Searching Algorithms

Looking up a phone number, finding a website via a search engine and checking the definition of a word in a dictionary all involve searching large amounts of data. The next two sections discuss two common search algorithms—one that is easy to program yet relatively inefficient and one that is relatively efficient but more complex and difficult to program.

# 19.2.1 Linear Search

The linear search algorithm searches each element in an array sequentially. If the search key does not match an element in the array, the algorithm tests each element, and when the end of the array is reached, informs the user that the search key is not present. If the search key is in the array, the algorithm tests each element until it finds one that matches the search key and returns the index of that element.

As an example, consider an array containing the following values

| 34 | 56 | 2 | 10 | 77 | 51 | 93 | 30 | 5 | 52 |

and a program that is searching for 51. Using the linear search algorithm, the program first checks whether 34 matches the search key. It does not, so the algorithm checks whether 56 matches the search key. The program continues moving through the array sequentially, testing 2, then 10, then 77. When the program tests 51, which matches the search key, the program returns the index 5, which is the location of 51 in the array. If, after checking every array element, the program determines that the search key does not match any element in the array, it returns a sentinel value (e.g., –1).

Figure 19.2 declares the LinearArray class. This class has two private instance variables—an array of ints named data, and a static Random object to fill the array with randomly generated ints. When an object of class LinearArray is instantiated, the constructor (lines 13–20) creates and initializes the array data with random ints in the range 10–99. If there are duplicate values in the array, linear search returns the index of the first element in the array that matches the search key.

```
// Fig. 19.2: LinearArray.java
// Class that contains an array of random integers and a method
// that will search that array sequentially.
import java.util.Random;
import java.util.Arrays;
public class LinearArray
{
   private int[] data; // array of values
   private static final Random generator = new Random();
// create array of given size and fill with random numbers
public LinearArray( int size )
{
   data = new int[ size ]; // create space for array
```

Fig. 19.2 Class that contains an array of random integers and a method that will search that array sequentially. (Part 1 of 2).
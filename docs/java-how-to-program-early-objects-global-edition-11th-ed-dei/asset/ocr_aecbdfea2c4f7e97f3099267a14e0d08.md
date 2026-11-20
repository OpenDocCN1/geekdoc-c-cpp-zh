# ## 7.4 Examples Using Arrays

This section presents several examples that demonstrate declaring arrays, creating arrays, initializing arrays and manipulating array elements.

# ## 7.4.1 Creating and Initializing an Array

The application of Fig. 7.2 uses keyword new to create an array of 10 int elements, which are initially zero (the default initial value for int variables). Line 7 declares array—a reference capable of referring to an array of int elements—then initializes the variable with a reference to an array object containing 10 int elements. Line 9 outputs the column headings. The first column contains the index (0–9) of each array element, and the second column contains the default initial value (0) of each array element.

```
```java
// Fig. 7.2: InitArray.java
// Initializing the elements of an array to default values of zero.

public class InitArray {
   public static void main(String[] args) {
      // declare variable array and initialize it with an array object
      int[] array = new int[10]; // create the array object

      System.out.printf("%s%8s%n", "Index", "Value"); // column headings

      // output each array element's value
      for (int counter = 0; counter < array.length; counter++) {
         System.out.printf("%s%8d%n", counter, array[counter]);
      }
   }
}
```
```

| Index | Value |
|-------|-------|
| 0 | 0 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |
| 5 | 0 |
| 6 | 0 |
| 7 | 0 |
| 8 | 0 |
| 9 | 0 |

Fig. 7.2 | Initializing the elements of an array to default values of zero.

The for statement (lines 12–14) outputs the index (represented by counter) and value of each array element (represented by array[counter]). Control variable counter is initially 0—index values start at 0, so using zero-based counting allows the loop to access every element of the array. The for’s loop-continuation condition uses the expression array.length (line 12) to determine the length of the array. In this example, the length of the array is 10, so the loop continues executing as long as the value of control variable
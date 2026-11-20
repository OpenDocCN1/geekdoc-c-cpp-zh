# 14.4.2 StringBuilder Methods length, capacity, setLength and ensureCapacity

Class StringBuilder's length and capacity method return the number of characters currently in a StringBuilder and the number of characters that can be stored without allocating more memory, respectively. Method ensureCapacity guarantees that a StringBuilder has at least the specified capacity. Method setLength increases or decreases the length of a StringBuilder. Figure 14.11 demonstrates these methods.

```
// Fig. 14.11: StringBuilderCapLen.java
// StringBuilder length, setlength, capacity and ensureCapacity methods.
public class StringBuilderCapLen {
 public static void main(String[] args) {
 StringBuilder buffer = new StringBuilder("Hello, how are you?");
 System.out.printf("buffer = %s\nlength = %d\ncapacity = %d\n\n",
 buffer.toString(), buffer.length(), buffer.capacity());
 buffer.ensureCapacity(75);
 System.out.printf("New capacity = %d\n\n", buffer.capacity());
 buffer.setLength(10);
 System.out.printf("New length = %d\nbuffer = %s\n",
 buffer.length(), buffer.toString());
 }
}
```

![](bbox=[0.14, 0.54, 0.87, 0.67])

# Fig. 14.11 | StringBuilder length, setlength, capacity and ensureCapacity methods.

The application contains one StringBuilder called buffer. Line 6 uses the StringBuilder constructor that takes a String argument to initialize the StringBuilder with "Hello, how are you?". Lines 8–9 print the contents, length and capacity of the StringBuilder. Note in the output window that the capacity of the StringBuilder is initially 35. Recall that the StringBuilder constructor that takes a String argument initializes the capacity to the length of the string passed as an argument plus 16.

Line 11 uses method ensureCapacity to expand the capacity of the StringBuilder to a minimum of 75 characters. Actually, if the original capacity is less than the argument, the method ensures a capacity that's the greater of the number specified as an argument and twice the original capacity plus 2. The StringBuilder's current capacity remains unchanged if it's more than the specified capacity.
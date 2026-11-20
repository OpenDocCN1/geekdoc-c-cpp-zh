Unfortunately, this code won't work. What happens is that the expression is evaluated once to get a random number; then all 1,000 elements in the array are set to that random number.

# Copying an array

In Java 1.6, the Arrays class has some useful new methods. Using the new copyOf and copyOfRange methods, you can copy a bunch of elements from an existing array into a brand-new array. If you start with something named arrayOriginal, for example, you can copy the arrayOriginal elements to something named arrayNew, as shown in Listing 2-3:

# Listing 2-3: The Copycat

```
import java.util.Arrays;

class CopyDemo
{
    public static void main(String args[])
    {
        int arrayOriginal[] = {42, 55, 21};
        int arrayNew[] =
        Arrays.copyOf(arrayOriginal, 3);
        printIntArray(arrayNew);
    }

    static void printIntArray(int arrayNew[])
    {
        for (int i : arrayNew)
        {
            System.out.print(i);
            System.out.print(" ");
        }
        System.out.println();
    }
}
```

The output of the CopyDemo program looks like this:

42 55 21

-> 9 This is the line where you can change the number 3 to something smaller.

You can do the following, for example:

```
int arrayNew[] = Arrays.copyOf(arrayOriginal, 2);
```
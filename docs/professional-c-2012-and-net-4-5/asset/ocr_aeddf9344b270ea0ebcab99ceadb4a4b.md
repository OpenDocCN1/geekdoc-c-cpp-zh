a method with one parameter; Action<T1, in T2> for a method with two parameters; and Action<T1, in T2, in T3, in T4, in T5, in T6, in T7, in T8> for a method with eight parameters.

The Func<T> delegates can be used in a similar manner. Func<T> allows you to invoke methods with a return type. Similar to Action<T>, Func<T> is defined in different variants to pass up to 16 parameter types and a return type. Func<T, TResult> is the delegate type to invoke a method with a return type and without parameters. Func<T, out TResult> is for a method with one parameter, and Func<T1, in T2, in T3, in T4, out TResult> is for a method with four parameters.

The example in the preceding section declared a delegate with a double parameter and a double return type:

```
delegate double DoubleOp(double x);
```

Instead of declaring the custom delegate DoubleOp you can use the Func<T, out TResult> delegate. You can declare a variable of the delegate type, or as shown here, an array of the delegate type:

```
Func<double, double>[] operations =
{
    MathOperations.MultiplyByTwo,
    MathOperations.Square
};
```

and use it with the ProcessAndDisplayNumber() method as a parameter:

```
static void ProcessAndDisplayNumber(Func<double, double> action,
    double value)
{
    double result = action(value);
    Console.WriteLine("Value is {0}, result of operation is {1}",
        value, result);
}
```

# BubbleSorter Example

You are now ready for an example that shows the real usefulness of delegates. You are going to write a class called BubbleSorter. This class implements a static method, Sort, which takes as its first parameter an array of objects, and rearranges this array into ascending order. For example, if you were to pass it this array of ints, { 0, 5, 6, 2, 1, 1}, it would rearrange this array into {0, 1, 2, 5, 6, 6}.

The bubble-sorting algorithm is a well-known and very simple way to sort numbers. It is best suited to small sets of numbers, because for larger sets of numbers (more than about 10), far more efficient algorithms are available. It works by repeatedly looping through the array, comparing each pair of numbers and, if necessary, swapping them, so that the largest numbers progressively move to the end of the array. For sorting ints, a method to do a bubble sort might look similar to this:

```
bool swapped = true;
do
{
    swapped = false;
    for (int i = 0; i < sortArray.Length - 1; i++)
    {
        if (sortArray[i] > sortArray[i+1]) // problem with this test
        {
            int temp = sortArray[i];
            sortArray[i] = sortArray[i + 1];
            sortArray[i + 1] = temp;
            swapped = true;
        }
    }
} while (swapped);
```
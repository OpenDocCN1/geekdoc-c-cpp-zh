
In this case it takes another three passes to fully make 5 passes for a list of 5 values. In fact, an unsorted list of n values will be guaranteed to be in the right order after n passes. This is obvious once you appreciate the pattern of the highest elements bubbling to the end.

Bubblesort is not as efficient as some alternative algorithms (others would take fewer passes to sort the list above, for example, or would need fewer comparisons), but it is easy to visualise, and in practice it is fine for sorting small lists of values.

Now, armed with this quick and dirty introduction, let's implement this algorithm in Java, and sort an array of integers. The implementation involves two nested for loops – one counting the number of passes through the algorithm (which is determinate because we know how many elements there are), the other counting the comparisons during each pass.

Obviously, before we can even think about sorting an array, we need to create it:

```java
int numbers[] = { 8, 9, 6, 4, 3 }; // unsorted array
```

Now, assuming again that we plan to sort these values into ascending order, the basic logic of the Bubblesort algorithm is:

```
for every pass through the list:
    for every pair of elements (x,y):
        if x is larger than y, swap them over
```

So a first attempt at coding our for loops would be:

```java
for (int passes = 0; passes < numbers.length; passes++) {
    for (int index = 0; index < numbers.length; index++) {
        /* If in the wrong order, swap numbers round */
        if (numbers[index] > numbers[index + 1]) {
            numbers[index + 1] = numbers[index];
            numbers[index] = numbers[index + 1];
        }
    }
}
```

This does not work! This code would compile, but you wouldn't get far in using this, as there are at least two problems with it. First, the mechanism for swapping the elements is flawed. Let's take the first pass as an example:

| index | 0 | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|---|
| elements | 8 | 9 | 6 | 4 | 3 |

When the loop comes to swapping the 9 and 6 over, here's what happens:

```java
numbers[2] = numbers[1];
```

So at this point, the values in the array are:

| index | 0 | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|---|
| elements | 8 | 9 | 9 | 4 | 3 |

You might have spotted the problem already – in the assignment statement above, the value 6 has been lost forever and we have two 9s. So when the second statement in the swapping section gets executed, we are trying to copy the same value back to where it came from, the actual effect of this step is that the array is unchanged since the two are the same.

The way to work around this is to use a temporary (or buffer) variable to store the value that would otherwise be lost:

```java
int tmp; // Buffer variable
if (numbers[index] > numbers[index + 1]) {
    tmp = numbers[index]; // store the 1st variable
    numbers[index] = numbers[index + 1]; // move the 2nd variable
    numbers[index + 1] = tmp; // Copy the 1st variable back
}
```

This only solves one of the two problems with the first attempt to program the algorithm. The other problem is also subtle, but one we have hinted at earlier in the chapter. Let's take a close look at the inner loop – the one that compares successive pairs of elements. As matters stand it is executed 5 times, once for each element of the array. The problem comes at the end of the array when the comparison would be:

```java
if (numbers[4] > numbers[5])
```

Again, you might be able to see the problem now. Arrays are indexed from 0, and so our 5-element array is indexed from 0 to 4. Hence in the statement above, we are attempting to step past the end of the array. This causes an ArrayOutOfBoundsException run-time error, which stops your program in its tracks before it gets chance to do anything useful.

To fix this we need to change to another method of elements to compare on each pass (0 and 1, 1 and 2, 2 and 3, 3 and 4), so the second of the for loops should only execute n-1 times for an array of n elements.

A much better version of the algorithm, with these problems ironed out, looks something like this:

```java
int numbers[] = { 8, 9, 6, 4, 3 };
int tmp;
```

```java
for (int passes = 0; passes < numbers.length; passes++) {
    for (int index = 0; index < numbers.length - 1; index++) {
        if (numbers[index] > numbers[index + 1]) {
            tmp = numbers[index];
            numbers[index] = numbers[index + 1];
            numbers[index + 1] = tmp;
        }
    }
}
```

Notice that in this version the declaration of the tmp variable has been moved outside of the for loops. This does not affect the running of the program, but it is more efficient, as this variable is now declared only once, and used only when a swap is needed. If it were declared inside the if statement, there would be a variable called tmp created every time a swap was needed, and destroyed when the next closing brace is reached. In a program this small this would not matter, but in a larger program where the sorting algorithm like this is a good habit to get into as when you begin to write more complex programs, this sort of efficiency gain can make programs run significantly faster.

Now, the only thing left to do is to put this code into a reusable form, so let's write a method to sort an array.

```java
public void sortArray(int array[]) {
    int tmp; // temporary buffer used in swap
```

```java
for (int passes = 0; passes < array.length; passes++) {
    for (int index = 0; index < array.length - 1; index++) {
        if (array[index] > array[index + 1]) {
            tmp = array[index];
            array[index] = array[index + 1];
            array[index + 1] = tmp;
        }
    }
}
```

This is a fine and useful piece of code that you are welcome to use in your own programs. It will work, pretty much unchanged, with any collection of values of any type. It's not very difficult to change it to work with array lists provided that the elements of the list can be compared in some way. If we assume that the elements are strings:

```java
public void sortArrayList(ArrayList a) {
    String tmp; // temporary buffer used in swap
    for (int passes = 0; passes < a.size(); passes++) {
        for (int index = 0; index < a.size() - 1; index++) {
            if (a[index].compareTo(a[index + 1]) > 0) {
                tmp = a[index];
                a[index] = a[index + 1];
                a[index + 1] = tmp;
            }
        }
    }
}
```

## Arrays or array lists

The question now arises of when to use an array and when to use an array list. For the moment we'll suggest a simple rule. If the collection is never going to change in size, use an array. If it is going to change in size (or if you're not sure), use an array list.

Now it's time to practise all this with some examples.

![](img/88ab59a8a914ad6d2054af193af2fe40_269_0.png)

## Example 1 – A busy duck

You will have gathered by now that Elvis is a busy duck. As well as playing cricket he also has to meet the deadlines of his Java programming course and all the other demands faced by a duck today. He has decided that he needs to be better organised; sadly his pocket money does not stretch to a diary so he has decided to write a program in Java.

Being a properly object-oriented duck, Elvis has decided to implement the class required for his program first. He needs to store details of his many tasks, and will need to be able to add new ones and remove ones he has done. He also reckons that sometimes he will just need to know how many tasks he has to do.

Elvis's list of jobs is clearly a collection. There is no forecast of how many jobs he might have at any point in time, so a dynamic array list will be needed. The class itself will have just this list as an attribute; its methods could include:

- A method to add a new job;
- A method to delete a job once completed;
- A method to list the current jobs;
- A method to display the number of jobs currently in the list.

We'll also need a constructor, of course. Since the requirements of Elvis's eventual program are still unclear we'll also include another method that might come in useful; this one will warn him if he has jobs to do.

The class might be called Reminders. Since it's going to use an array list it will need to start:

```java
import java.util.ArrayList;
public class Reminders
{
}
```

The first thing to add is the attribute to store Elvis's list of jobs. This is an array list:

```java
private ArrayList jobs;
```

This can store any sort of object, of course. It doesn't matter at this stage what sort of object it is. In this example, we'll assume that strings are enough for Elvis's purposes, but it would be easy enough to change the class later.

Now let's work through the methods. Array lists do a great deal for us automatically, so most of these are quite short. The constructor comes first; it just needs to create the empty list which is done by calling the constructor of the ArrayList class:

```java
public Reminders()
{
    jobs = new ArrayList();
}
```

Adding a new job is easy, thanks to the add method of the ArrayList class. This will need a string containing the description of the new job as a parameter, and we'll need to create a new separate String object. It's a void method and the body is just one line:

```java
public void addJob(String newJob)
{
    jobs.add(new String(newJob));
}
```

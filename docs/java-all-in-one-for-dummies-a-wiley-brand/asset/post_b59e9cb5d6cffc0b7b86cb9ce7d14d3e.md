
The following program exercises the GenQueue class:

```java
public class GenQueueTest
{
   public static void main(String[] args)
   {
      GenQueue<Employee> empList;
      empList = new GenQueue<Employee>();

      GenQueue<HourlyEmployee> hList;
      hList = new GenQueue<HourlyEmployee>();
      hList.enqueue(new HourlyEmployee(
         "Trump", "Donald"));
      hList.enqueue(new HourlyEmployee(
         "Gates", "Bill"));
      hList.enqueue(new HourlyEmployee(
         "Forbes", "Steve"));

      empList.addItems(hList);

      while (empList.hasItems())
      {
         Employee emp = empList.dequeue();
         System.out.println(emp.firstName
            + " " + emp.lastName);
      }
   }
}
```

```java
class Employee
{
   public String lastName;
   public String firstName;

   public Employee()
   {
   }

   public Employee(String last, String first)
   {
      this.lastName = last;
      this.firstName = first;
   }

   public String toString()
   {
      return firstName + " " + lastName;
   }
}
```

```java
class HourlyEmployee extends Employee
{
    public double hourlyRate;

    public HourlyEmployee(String last, String first)
    {
        super(last, first);
    }
}
```

This program begins by creating a GenQueue object that can hold Employee objects. This is assigned to a variable named empList.

Next, the program creates another GenQueue object. This one can hold HourlyEmployee objects (HourlyEmployee is a subclass of Employee) and is assigned to a variable named hList.

Then three rookie employees are created and added to the hList queue. The addItems method of the empList queue is then called to transfer these employees from the hList queue to the empList queue. Because HourlyEmployee is a subclass of Employee, the addItems method of the empList queue accepts hList as a parameter.

Finally, a while loop is used to print the employees that are now in the empList queue.

When this program is run, the following is printed on the console:

```
Donald Trump
Bill Gates
Steve Forbes
```

Thus the addItems method successfully transferred the employees from the hList queue, which held HourlyEmployee objects, to the empList queue, which holds Employee objects.

## Using the Diamond Operator

One of the more annoying things about working with generics is that you have to specify the types twice when you create a variable of a generic type, and then use the constructor to instantiate an object. For example, to create an ArrayList of type String, you must code this:

```
ArrayList<String> nums = new ArrayList<String>();
```

Here the type String must be specified twice: once in the type declaration for the variable, and again in the call to the constructor.

Java 7 introduced a new feature called the diamond operator that lets you skip the type when you call the constructor, like this:

```
ArrayList<String> nums = new ArrayList<>();
```

Here's another example:

```
ArrayList<String> nums;
nums = new ArrayList<>();
```

The diamond operator simply deduces the correct type based on the variable's type.

## Chapter 6: Using Bulk Data Operations with Collections

### In This Chapter

- Understanding basic stream operations
- Examining the stream interface
- Filtering and sorting streams
- Computing sums, averages, and other values

One of the most common things to do with a collection is to iterate over it, performing some type of operation on all of its elements. For example, you might use a foreach loop to print all of the elements. The body of the foreach loop might contain an if statement to select which elements to print. Or it might perform a calculation such as accumulating a grand total or counting the number of elements that meet a given condition.

In Java, foreach loops are easy to create and can be very powerful. However, they have one significant drawback: They iterate over the collection’s elements one at a time, beginning with the first element and proceeding sequentially to the last element. As a result, a foreach loop must be executed sequentially within a single thread.

That’s a shame, since modern computers have multicore processors that are capable of doing several things at once. Wouldn’t it be great if you could divide a foreach loop into several parts, each of which can be run independently on one of the processor cores? For a small collection, the user probably wouldn’t notice the difference. But if the collection is extremely large (say, a few million elements), unleashing the power of a multicore processor could make the program run much faster.

While you can do that with earlier versions of Java, the programming is tricky: You have to master one of the more difficult aspects of programming in Java: working with threads, which are like separate sections of your program that can be executed simultaneously. You’ll learn the basics of working with threads in Book V, Chapter 1. For now, take my word for it: Writing programs that work with large collections of data and take advantage of multiple threads is a difficult undertaking. At least until Java 8.

Java 8 introduces a new feature called bulk data operations that’s designed specifically to attack this very problem. When you use bulk data operations, you do not directly iterate over the collection data using a foreach loop. Instead, you simply provide the operations that will be done on each of the collection's elements and let Java take care of the messy details required to spread the work over multiple threads.

At the heart of the bulk data operations feature is a new type of object called a stream, defined by the stream interface. A stream is simply a sequence of elements of any data type which can be processed sequentially or in parallel. The stream interface provides methods that let you perform various operations such as filtering the elements or performing an operation on each of the elements.

![](img/a7a3ea72276c112c1453bb006c12f3e8_459_0.png)

Don't confuse the type of stream I describe in this chapter with the file streams that are described in Book VIII, Chapter 2. File streams are used to read and write data to disk files. The streams described in this chapter are used to process data extracted from collection classes.

Streams rely on the use of Lambda expressions to pass the operations that are performed on stream elements. In fact, the primary reason Java's developers introduced Lambda expressions into the Java language was to facilitate streams. If you haven't yet read Book III, Chapter 7, I suggest you do so now, before reading further into this chapter. Otherwise you'll find yourself hopelessly confused by the peculiar syntax of the Lambda expressions used throughout this chapter.

In this chapter, you learn the basics of using streams to perform simple bulk data operations.

### Looking At a Basic Bulk Data Operation

Suppose you have a list of spells used by a certain wizard who, for copyright purposes, we'll refer to simply as HP. The spells are represented by a class named Spell, which is defined as follows:

```java
public class Spell
{
    public String name;
    public SpellType type;
    public String description;

    public enum SpellType {SPELL, CHARM, CURSE}

    public Spell(String spellName, SpellType spellType,
                 String spellDescription)
    {
        name = spellName;
        type = spellType;
        description = spellDescription;
    }

    public String toString()
    {
        return name;
    }
}
```

As you can see, the `Spell` class has three public fields that represent the spell's name, type (`SPELL`, `CHARM`, or `CURSE`), and description, as well as a constructor that lets you specify the name, type, and description for the spell. Also, the `toString()` method is overridden to return simply the spell name.

Let's load a few of HP's spells into an `ArrayList`:

```java
ArrayList<Spell> spells = new ArrayList<>();
spells.add(new Spell("Aparecium", Spell.SpellType.SPELL,
    "Makes invisible ink appear."));
spells.add(new Spell("Avis", Spell.SpellType.SPELL,
    "Launches birds from your wand."));
spells.add(new Spell("Engorgio", Spell.SpellType.CHARM,
    "Enlarges something."));
spells.add(new Spell("Fidelius", Spell.SpellType.CHARM,
    "Hides a secret within someone."));
spells.add(new Spell("Finite Incantatum",
    "Stops all current spells."));
spells.add(new Spell("LocoMotor Mortis",
    Spell.SpellType.CURSE,
    "Locks an opponent's legs."));
```

Now, suppose you want to list the name of each spell on the console. You could do that using a foreach loop like this:

```java
for (Spell spell : spells)
    System.out.println(spell.name);
```

The equivalent code using the streams looks like this:

```java
spells.stream().forEach(s -> System.out.println(s));
```

Here, I first use the stream method of the `ArrayList` class to convert the `ArrayList` to a stream. All of the classes that inherit from `java.Collection` implement a stream method that returns a `Stream` object. That includes not only `ArrayList` but also `LinkedList` and `Stack`.

Next, I use the stream's `forEach` method to iterate the stream, passing a Lambda expression that calls `System.out.println` for each item in the stream. The `forEach` method processes the entire stream, writing each element to the console.

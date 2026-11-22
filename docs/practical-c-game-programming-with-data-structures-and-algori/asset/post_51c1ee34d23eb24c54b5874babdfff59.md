
## Measuring of complexity

How do we measure the complexity of a given data structure? We often need to weigh the optimal balance between time, space, and implementation complexity:

- Time complexity: A good data structure should allow operations (such as insertion, deletion, and search) to be performed quickly. The time complexity of these operations should be suitable for the problem domain.

- Space complexity: The data structure should use memory or temporary storage efficiently. Minimizing space complexity is particularly important in environments with limited memory, such as phones or handheld gaming devices.

- Implementation complexity: The data structure should be easy to implement, understand, and use. While complex data structures may offer powerful features, they can also be difficult to maintain or debug.

## Measuring scalability

In games such as massively multiplayer online games, scalability is a critical factor to consider:

- Performance with scale: A good data structure should maintain strong performance even as the size of the data grows. It should be capable of handling large datasets without significant degradation in performance.

- Adaptability: The data structure should be flexible enough to accommodate changes in the size or structure of the data. For example, a virtual world should be able to handle players frequently joining and leaving the game world.

Choosing the right data structure often involves balancing the factors mentioned above based on the specific needs of the use case and the characteristics of the data. The execution environment can also influence your final decision. For example:

- If the game is expected to run smoothly on a machine with a less powerful CPU, time complexity becomes a more decisive factor in selecting the data structure, as efficient processing is crucial.

- If the game is running on a device with lots of memory, space complexity may be less critical, allowing greater flexibility in other areas.

When designing data structures, there is no absolute *best* choice. All options are typically trade-offs based on factors such as the game’s requirements, its execution environment, and the complexity of development.

Next, let’s learn how to understand algorithm complexity from a mathematical perspective.

## Big O: Measuring the efficiency of data structures and algorithms

Understanding the performance of algorithms is crucial for highly interactive, real-time applications such as video games, especially those that require scalability. What we care about here is how to categorize the performance of algorithms as they handle increasing amounts of data.

**Big O notation** is a mathematical concept used to describe the performance or complexity of an algorithm. It provides an upper bound on the time or space required by an algorithm as a function of the input size, typically denoted as n.

Big O notation helps us categorize the efficiency of different algorithms and understand how they scale with larger data inputs. There are several common Big O notations used to describe algorithmic efficiency:

- Constant time – O(1): The algorithm takes the same amount of time to execute, regardless of the input size.
- Logarithmic time O(log n): The time complexity grows logarithmically as the input size increases. Typically, this occurs in algorithms that repeatedly divide the problem in half using divide and conquer.
- Linear time O(n): The time complexity grows linearly with the size of the input. If the input size doubles, the time taken also doubles.
- Linear logarithmic time O(n log n): The time complexity is a combination of linear and logarithmic growth. This is common in efficient sorting algorithms.
- Quadratic time O(n^2): The time complexity grows quadratically with the size of the input. If the input size doubles, the time taken increases fourfold.
- Exponential time O(2^n): The time complexity doubles with each additional element in the input. This is common in algorithms that explore all possible combinations.

Figure 2.7 shows an idea of the performance difference of each category of the Big O notation:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_65_0.png)

Figure 2.7 – Comparison of different Big O notations

The right chart doesn’t include O(n^2) and O(2^n) for easier comparison of the rest performance categories. Later, when we begin introducing individual data structures, we will evaluate their speed efficiency using Big O notation.

In the next section, we will start with the very basic data structure for collections to some more advanced variations of them.

## Basic data structure for collections

Continuing from our Demo2a app class in the previous section, we need some sort of data structure to store a bunch of enemies and props. There are two kinds of basic data structures that may be suitable for this purpose: array and list.

### Array

An array is a linear data structure that holds a sequence of data elements arranged in adjacent memory space. Each data element in an array can be accessed directly using an index, which represents its position within the array.

Arrays are typically used when you need to store multiple items of the same type together and access them quickly by their index. The performance in Big O notation is O(1), meaning that the size of the array, whether large or small, doesn't affect the speed of accessing any element within it.

The size of an array is fixed once it is created, meaning it cannot be resized dynamically. Arrays are commonly used due to their simplicity and efficiency in accessing elements.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_66_0.png)

Figure 2.8 - Data in an array is stored in contiguous memory locations

Now, assume we will always have a maximum of five enemies in the scene. We can use an array for our enemy entities as follows:

```
#define MAX_NUM_ENEMIES 5
EnemyEntity enemies[MAX_NUM_ENEMIES];
```

After the declaration of the preceding data structure, the next step is learning how to use it.

### Common operations on arrays

There are several common operations performed on arrays, including accessing particular data elements, enumerating elements, and inserting or deleting specific elements.

### Access a specific element

In the match-three card battle game screenshot, the player can always put a maximum of five hero cards into the battle position at the bottom. It means the number and position of heroes will always be pre-determined when the battle starts.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_67_0.png)

Figure 2.9 - Store hero team characters as an array

The following code snippet demonstrates a possible implementation using Knight:

```
PlayerEntity PlayerHeroes[MAX_NUM_CARDS];
EnemyEntity Enemies[MAX_NUM_ENEMIES];
```

Now we can assign each element of the PlayerEntity array to each player hero position:

```
#define LEFT_MOST_HERO 0
#define MID_LEFT_HERO 1
#define CENTER_HERO 2
#define MID_RIGHT_HERO 3
#define RIGHT_MOST_HERO 4
```

We can access the PlayerEntity in the center position by simply using the index:

```
PlayerHeroes[CENTER_HERO].Actor->Scale = Vector3{ 3.0f, 5.0f, 3.0f };
```

The array's rapid index-based access makes it ideal for applications requiring quick random data access.

### Enumerating elements in the array

Since elements in the array can be easily accessed through an index, we need to enumerate all indices with a loop to traverse the entire array in any direction we want. The following code snippet enumerates all EnemyEntity in the array:

```
for(int i=0;i< MAX_NUM_ENEMIES; i++)
enemies[i].DoSomething();
```

The performance clearly scales along with the size of the array, so it’s an O(n) operation to traverse an array. The same O(n) applies to search a particular element in the array – the worst case is that you only find the element in the last element in the array.

### Insertion and deletion of element

If we want to insert an element into an array, all subsequent elements must be shifted to accommodate the new element, as shown in Figure 2.10:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_68_0.png)

Figure 2.10 - Inserting a new element into an array

The same applies to deletion; all elements after the removed element need to be shifted to fill the gap.

If an array contains hundreds or thousands of elements, insertion and deletion operations require shifting many elements. This is a significant drawback of using arrays to store data that needs frequent insertion or deletion.

However, arrays still have advantages over many other, more complex, and so-called more flexible data structures:

- Direct access: You can directly access any element within the array.
- Data locality: Elements in an array are tightly packed in contiguous memory locations, which provides a hardware benefit called data locality. Modern CPUs use cache memory to speed up data access by loading a chunk of memory when you first access it. This makes access to nearby data much faster since it’s probably already loaded into the cache.

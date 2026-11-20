class. Sometimes you need lists just to keep track of every “thing” you have—enemies, in this case.) But you’d also like to be able to quickly add or remove enemies. Well, what if each enemy had information about the next enemy?

Let’s look at this visually with each element having x and y screen coordinates, and a weapon of a particular power:

![](bbox=[0.11, 0.21, 0.78, 0.39])

Here, we have one EnemySpaceShip structure that has a link of some sort to the next structure. What might that link be? A pointer! Each space ship has a pointer to the next space ship:

```
```cpp
struct EnemySpaceShip
{
    int x_coordinate;
    int y_coordinate;
    int weapon_power;
    EnemySpaceShip* p_next_enemy;
};
```
```

Wait a second! We’re using EnemySpaceShip inside of the structure definition of EnemySpaceShip. Is that really OK? Yes, it is! C++ is perfectly capable of handling this kind of self-reference. Now it would be a real problem if you wrote inside the structure:

```
EnemySpaceShip next_enemy;
```

Then we would have a structure that repeated itself infinitely. Declaring a single ship would require all the memory on the system. But notice that we have a pointer to EnemySpaceShip, not an actual EnemySpaceShip. Because pointers don’t have to point to valid memory, you don’t have an infinite list of space ships—you only have a space ship that might point to another ship. If it does point to another ship, then you will need some more memory, but until you do, the only memory used is the space taken up by a pointer—just a few bytes. A pointer just means that there might be valid memory being pointed to. It only requires enough space to store a memory address. When you declare an EnemySpaceShip, you need enough space to hold the fields x_coordinate, y_coordinate, and weapon_power, as well as a final pointer. You don’t need to also hold another space ship (which itself would need another space ship). Just a pointer.

Here’s one final analogy. Think of it like a train. Each car in a train has a connection that can hook it onto
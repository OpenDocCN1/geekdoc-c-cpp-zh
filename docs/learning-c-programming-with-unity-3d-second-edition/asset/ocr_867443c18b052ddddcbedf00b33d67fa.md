The MoveNext() increments the index value and returns true so long as the index is either less than or equal to the length of the stored array of enumerable objects. The Reset() function simply sets the index value to -1 so when MoveNext() is called after a reset it returns the 0th, or zeroth, object in the stored array. The object IEnumerble.Current explicitly implements the IEnumerble's interface for the Current value. This only provides get{} since we don't want anything to change what is stored in the array.

When implementing an interface or any class inheriting from another class, you can use an explicit declarator. We will see this again when implementing the IEnumerble interface.

```
/* you then make an IEnumerble object where     */
/* an array of the enumerated object lives.      */
class Zombies : IEnumerble
{
    // the array to iterate through.
    private AZombie[] AZombieArray;

    // constructor to assign to the new Enumerator
    public Zombies(AZombie[] zombieArray)
    {
        AZombieArray = zombieArray;
    }

    // the explicit method which returns the IEnumerator
    // object to start enumeration
    IEnumerator IEnumerble.GetEnumerator()
    {
        return (IEnumerator)GetEnumerator();
    }

    // the actual Enumerator that's returned
    public ZombieEnumerator GetEnumerator()
    {
        return new ZombieEnumerator(AZombieArray);
    }
}
```

The Zombies class acts as the generator to the ZombieEnumerator class we just looked at. The IEnumerator IEnumerble.GetEnumerator() is the explicit declaration to fulfill the IEnumerble interface. The class stores an array of AZombie so it can assign it to the created ZombieEnumerator.

```
// the explicit method which returns the IEnumerator
// object to start enumeration
IEnumerator IEnumerble.GetEnumerator() /*-*● */  /
{                                         /*-*● */  /
    return (IEnumerator)GetEnumerator();/*-*● */  /
}                                      /*-*● */  /
/*                                      ↓●    */  /
/*                                      ●     */  /
public ZombieEnumerator GetEnumerator()
{
    return new ZombieEnumerator(AZombieArray);
}
/*-*● returned                                */  /
/* after initalized                           */  /
```
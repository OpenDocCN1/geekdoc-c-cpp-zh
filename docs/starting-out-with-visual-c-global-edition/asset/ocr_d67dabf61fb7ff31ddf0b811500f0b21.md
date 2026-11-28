```
// Constructor
public Dog(string name) : base("Dog")
{
    _name = name;
}

// Name property
public string Name
{
    get { return _name; }
    set { _name = value; }
}

// MakeSound method
public override void MakeSound()
{
    MessageBox.Show("Woof! Woof!");
}
}
```

Line 4 declares the string field `_name`. This is the backing field for the `Name` property, defined in lines 13–17. The constructor in lines 7–10 takes an argument for the dog’s name. Notice that the constructor calls the base class constructor, passing the string "Dog" as an argument. The `Animal` class constructor assigns the string "Dog" to the `_species` field.

Although the `Dog` class is derived from the `Animal` class, the `Animal` class’s `MakeSound` method is inadequate for the `Dog` class. So, the `Dog` class overrides the `Animal` class’s `MakeSound` method. The `Dog` class’s `MakeSound` method, in lines 20–23, displays "Woof! Woof!" in a message box, which is more appropriate for a dog. Notice the `override` keyword that appears in the method header. The `override` keyword declares that this method overrides a method in the base class.

Here is an example of code that uses an instance of the `Dog` class:

```
Dog myDog = new Dog("Fido");
MessageBox.Show("The species is " + myDog.Species);
MessageBox.Show("The animal's name is " + myDog.Name);
myDog.MakeSound();
```

The statement in line 1 creates an object of the `Dog` class, passing the string "Fido" to the constructor. The object is referenced by the `myDog` variable. Line 2 displays "The species is Dog" in a message box. Line 3 displays "The animal's name is Fido" in a message box. Line 4 calls the `myDog` object’s `MakeSound` method. When we use a `Dog` object to call the `MakeSound` method, the version of the method that is in the `Dog` class is the one that executes. So, the statement in line 4 displays "Woof! Woof!" in a message box.

Next, look at the `Cat` class, which is also derived from the `Animal` class:

```
class Cat : Animal
{
  // Field
  private string _name;

  // Constructor
  public Cat(string name) : base("Cat")
  {
    _name = name;
  }

  // Name property
  public string Name
```
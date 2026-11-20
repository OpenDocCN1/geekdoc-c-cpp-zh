# 5.3.2 Instantiating

To make use of these two classes, we're going to need to do something useful with them.

```
// Use this for initialization
void Start()
{
    pla
class PianoCat : Cat
public int Paws = 4;
public void Meow()
```

In the first part of our Example.cs class, we've still got our void Start() we can begin to add code to. When we start to enter PianoCat, the auto complete popup provides us with a PianoCat option.

```
// Use this for initialization
void Start() {
    PianoCat famousCat = new PianoCat();
}
```

To make use of a class, we need to create an instantiation of the class. Instantiating a class means to construct it from a blueprint. Each instance is a new object created from the class; any changes you do to the instanced version are unique to that instance.

```
PianoCat famousCat = new PianoCat();
famousCat.P
public void PlayPiano()
class Cat
{
    public int Paws = 4;
```

We've created a famousCat with all of the properties of a PianoCat. To make this new cat (famousCat) play piano, we call on the member function found in the PianoCat class.

```
void Start() {
    PianoCat famousCat = new PianoCat();
    famousCat.PlayPiano();
}
```
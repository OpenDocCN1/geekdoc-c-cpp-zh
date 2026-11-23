```
```cpp
class Animal
{
    public:
        virtual bool eats(const Animal& prey) const = 0;

        virtual bool eatenBy(const Bears) const = 0;
        virtual bool eatenBy(const Fishs) const = 0;
        virtual bool eatenBy(const Dinosaurs) const = 0;
};
```
```

```
```cpp
class Bear : public Animal
{
    public:
        virtual bool eats(const Animal& prey) const override;

        virtual bool eatenBy(const Bears) const override;
        virtual bool eatenBy(const Fishs) const override;
        virtual bool eatenBy(const Dinosaurs) const override;
};
```
```

```
// The definitions for the Fish and Dinosaur classes are identical to the
// Bear class, so they are not shown here.
```

The implementations follow. Note that each Animal-derived class implements the `eats()` method in the same way, but it cannot be factored up into the base class. The reason is that if you attempt to do so, the compiler won't know which overloaded version of the `eatenBy()` method to call because `*this` would be an `Animal`, not a particular derived class. Method overload resolution is determined according to the compile-time type of the object, not its run-time type.

```
```cpp
bool Bear::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Bear::eatenBy(const Bears) const { return false; }
bool Bear::eatenBy(const Fishs) const { return false; }
bool Bear::eatenBy(const Dinosaurs) const { return true; }

bool Fish::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Fish::eatenBy(const Bears) const { return true; }
bool Fish::eatenBy(const Fishs) const { return true; }
bool Fish::eatenBy(const Dinosaurs) const { return true; }

bool Dinosaur::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Dinosaur::eatenBy(const Bears) const { return false; }
bool Dinosaur::eatenBy(const Fishs) const { return false; }
bool Dinosaur::eatenBy(const Dinosaurs) const { return true; }
```
```

Double dispatch is a concept that takes a bit of getting used to. I suggest playing with this code to adapt to the concept and its implementation.

# # Mixin Classes

Chapters 5 and 10 introduce the technique of using multiple inheritance to build *mixin classes*. Mixin classes add a small piece of extra behavior to a class in an existing hierarchy. You can usually spot a mixin class by its name, which ends in "-able", for example, Clickable, Drawable, Printable, or Lovable.
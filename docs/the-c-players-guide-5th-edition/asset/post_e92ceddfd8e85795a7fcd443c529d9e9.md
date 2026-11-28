
class Rectangle
{
    private float _width;
    private float _height;
    private float _area;

    public Rectangle(float width, float height)
    {
        _width = width;
        _height = height;
        _area = _width * _height;
    }

    public float GetWidth() => _width;
    public float GetHeight() => _height;
    public float GetArea() => _area;

    public void SetWidth(float value)
    {
        _width = value;
        _area = _width * _height;
    }

    public void SetHeight(float value)
    {
        _height = value;
        _area = _width * _height;
    }
}

With these changes, if we want to create a rectangle and change its size, we use the new methods instead of directly accessing its fields:

```
Rectangle rectangle = new Rectangle(2, 3);
rectangle.SetWidth(3);
Console.WriteLine(rectangle.GetArea());
```

Information hiding allows an object to protect its data. Each object is its own gatekeeper. If another object wants to see what state the object is in or change its state, it must request that information by calling a getter or setter method, rather than just reaching in and grabbing it. This way, objects can enforce rules about their data, as we see here with the rules around a rectangle's area.

As written above, information hiding came at the cost of substantially more complex code—the statement **rectangle.SetWidth(3);** is harder to understand than **rectangle._width = 3;**. Even if this were the end of the story, the benefits of information hiding would outweigh the added complexity costs. But it isn't the end of the story; we will see a better way to do this kind of stuff in Level 20. This solution is just a temporary one.

What if you don't have any rules to enforce? Is it okay to use public fields then? The principle of information hiding will nearly always prevent more pain than it causes. Even if you don't have any rules to enforce now, they usually arise as the program grows, and there are often more rules to enforce than might appear at first glance. For example, should our **Rectangle** class allow negative widths and heights? Arguably, that shouldn't be allowed, and our setter methods should check for it. But it is a guideline, and there are (rare!) exceptions.

## The Default Accessibility Level is private

While we have intentionally put `public` or `private` on all our class members, this is not strictly necessary. We could leave it off entirely. If you don't specify an accessibility level, members of a class will be private.

In most cases, I recommend that you don't leave off the accessibility level; always put either `public` or `private` (or one of the other levels that we will learn later) on each class member. This forces you to think through how accessible the member ought to be. That exercise is worth the time it takes.

## When to Use private and public

Two rules of thumb give us clues about whether to make things private or public.

The first, which we touched on earlier, is that a class should protect its data. Fields should almost always be `private`. There are exceptions, but these are rare.

The second is that things should always be as inaccessible as possible while allowing the class to fulfill its role in the system. For example, you could say that the getters and setters in our most recent `Rectangle` class definition are part of the job of representing a rectangle. So it is reasonable for each of those to be `public`. But three different times, we had a line of code that looked like `_area = _width * _height;`. We could make a method called `UpdateArea()` that contains this logic and then call it in three different spots (the constructor, `SetWidth`, and `SetHeight`). Should `UpdateArea` be private or public? Updating the area is not something the outside world should have to request specifically. It is details of how we have created the `Rectangle` class. Since the outside world doesn't need to do it, this new method would probably be better as a private method.

Sometimes, you'll get the accessibility level wrong. That's part of making software. Fortunately, you can change it later. But it is easier to take something private and make it public than the reverse. The outside world may already be using something initially made public, and you'd have to eliminate those.

## Accessibility Levels as Guidelines, Not Laws

When you make something `private`, it does not mean the outside world has no possible way to use the code. It just means the compiler is enlisted to help ensure things intended to be kept hidden don't accidentally get used. It creates compiler errors when you attempt to misuse private members. However, there are ways to get around this; somebody creative and reckless enough can skirt the protections the compiler provides. (Reflection, described briefly in Level 47, is one such way.) It will ensure you don't accidentally shoot yourself in the foot but can't stop you from doing so intentionally.

## ABSTRACTION

A magical thing happens when the principles of encapsulation and information hiding are followed. The inner workings of a class are not visible to the outside world. It is like a cell phone's insides: as long as the phone's buttons and screen work, we don't care how the circuitry on the inside works. The human body is like this, as well. We don't need to know how the nerves and tendons connect, as long as things are working correctly.

With the clear boundary provided by encapsulation and the inner workings kept secret through information hiding, those inner workings can change entirely without any visible effect on the outside world. This ability is called abstraction and is our third fundamental principle of object-oriented programming:

### Object-Oriented Principle #3: Abstraction—The outside world does not need to know each object or class's inner workings and can deal with it as an abstract concept. Abstraction allows the inner workings to change without affecting the outside world.

That doesn't mean you can't poke around and see how things work on the inside. Curious minds will always do that. But if a class correctly does the job it advertises through its public members, you can put the details of how it works out of your mind. It also provides isolation from the rest of the world when working on the inside of a class. You can change anything you want that doesn't affect the public boundary, and the rest of the program won't be affected by it. You can swap out a battery in a cell phone or put artificial valves in the human heart, and the outside world won't be affected by it. Abstraction is essential in breaking down big problems into smaller ones because you can work on each part in isolation. You don't have to remember how every aspect of the entire program works to do anything. Once a class has been created, you can quit worrying about its details and use it as a cohesive whole.

Let's illustrate with an example. Earlier versions of our Rectangle class had a field for the rectangle's area, which got updated any time the width or height changed. But we can change this to compute the area as needed and ditch the field without affecting the rest of our program:

```
class Rectangle
{
    private float _width;
    private float _height;

    public Rectangle(float width, float height)
    {
        _width = width;
        _height = height;
    }

    public float GetWidth() => _width;
    public float GetHeight() => _height;
    public float GetArea() => _width * _height;

    public void SetWidth(float value) => _width = value;
    public void SetHeight(float value) => _height = value;
}
```

The _area field is gone, and SetWidth, SetHeight, and the constructor no longer calculate the area. Instead, it is calculated on demand when somebody asks for the area via GetArea. The outside world is oblivious to this change. They used to retrieve the rectangle's area through GetArea and still do.

Abstraction is a vital ingredient in building larger programs. It lets you make one piece of your program at a time without having to remember every detail as you go.

## TYPE ACCESSIBILITY LEVELS AND THE INTERNAL Modifier

You can (and usually should) place accessibility levels on the types you define:

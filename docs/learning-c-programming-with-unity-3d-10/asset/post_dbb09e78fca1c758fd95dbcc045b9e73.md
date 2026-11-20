
By splitting off functions to different people, you've also made decisions that make the design more clear. If the design is still undecided to make clear tasks for a given project, then it might be a good idea to spend more time thinking about what you're building before writing any code.

## 8.13 Design Patterns

We can't get the feeling that we've learned how to speak the same language as a programmer unless we've studied something called a design pattern. Computer programmers have been solving the same problems time and again, so it should come as no surprise that some common solutions for similar problems have been discovered and shared.

The solutions to these reoccurring problems came to be known as design patterns. With the long history of programming, many complex problems are solved with known patterns. The more common the problem, the more likely there's already a known pattern. These solutions are described by how the problem has been solved.

Design patterns are reusable solutions. The patterns become established when they are reusable, and they are proven to work. They are also general enough to be modified to suit the situation you need it for. Often the patterns have been tested enough and optimized to the smallest fastest code required for a solution to the problem. When properly understood and applied, the pattern will often prevent edge cases from escaping the solution. If a pattern stands the test of time, it becomes established and relied upon.

Learning patterns means you get to build up your vocabulary and overall ability as a programmer. There are a great number of established design patterns. The list of design patterns is extensive and the topic concerns many matters beyond the scope of this book. However, we can still talk to some of the main points behind why the design patterns matter.

There are three categories of design patterns in computing: creational, structural, and behavioral. When writing software for the first time, you're going to be coming across tasks thinking that they're all new. In fact, they're the same problems which everyone has had to solve many times before you.

### 8.13.1 Creational Design Patterns

Creational design patterns are named so because they relate to how an object is created and later used. These systems are often used in games to instance new creatures and items. When you start a game, it's a good idea that you're starting one game and referencing the one game that was started. Other patterns are useful for creating a variety of similar objects.

Creational design patterns represent the idea of creating and setting up any object from a class using a consistent system. To list a few common creational design patterns, we can start with the Factory, Prototype, Singleton, and Builder.

#### 8.13.1.1 Singleton Pattern

A singleton pattern is a creational pattern which limits the number of instanced objects to one instance. If a problem comes up like "I'd like to make ensure there's only one instance of an object," then you might look on the Internet to how someone has solved this particular problem. After a few searches, you'll come across a "Singleton pattern" which ensures that only one instance of an object is ever created.

The first time the object is asked for like `CommandCenter MyCommandCenter = CommandCenter.Commander();`, you can use an accessor to create and return the commander. If the commander has already been created, then you can pass him along, and not create a new one.

The Singleton pattern is useful to ensure that a game only has a single game state controller. If you want to keep track of the player's navigation through your menus and into your game, it's better to have a single class instructing the rest of your game to start, stop, and post results through one class.

The reason why we don't simply use a lot of static fields and functions is more an effect to memory. If everything was static, then they're never cleared out of memory. If you're managing a lot of data, then the static field storing them will never be freed, and your game's memory will bloat and take up all the room left for the rest of your game.

Like the “singleton pattern,” many different patterns have a specific role and description. The “factory pattern” uses a class whose only purpose is to instance and create objects. Much like a candy factory produces various sweets. The “builder pattern” is similar to the “factory pattern” but requires another class called a director to control its activity. The “prototype pattern” is another variation on the factory pattern, but copies from a preexisting copy of a class to create a new object.

### 8.13.2 Structural Design Patterns

Structural design patterns help consolidate how data and functions are organized and arranged in a class. In this category, we’ve got the Decorator, Facade, Flyweight, Adapter, and Proxy. Of these the Decorator pattern comes up often in games.

The Decorator pattern is used when instancing objects into a scene. We use this pattern extensively in Unity 3D. For each component you attach to a gameObject, you’re decorating it with new behaviors. See that you’ve been using design patterns all this time and didn’t even know it.

When you create a template for creating a zombie or a vampire, you’re creating a system to decorate a gameObject with the appropriate components. By keeping movement, armor, attack patterns, and other behaviors separated into different components, you’re allowing yourself more freedom to create new objects with different decorations.

Add a blood-sucking component to a Plymouth Fury and you’ve got a 1980’s movie car. Add a talking component to a toaster and you’ve got a British situation comedy in space. Various components allows for unexpected and sometimes fun results.

### 8.13.3 Behavioral Design Patterns

Behavioral design patterns focus on communication between objects in a system. Some behavioral patterns include Iterator, Mediator, Observer, and Visitor. In this section, we’ll take a close look at the Iterator and Observer patterns.

The Observer pattern is a common system of behavioral design. Combine this with the Singleton, and you’ve got a game state manager. Combine this with a character, and you’ve got a level boss. The Observer pattern means that a single class orchestrates the behavior of many child classes.

The children are actually the observers; they watch a central class for changes in the game. Based on the events in the game, a condition will change, and they’ll all change their behavior, or rather they observe a state change and react accordingly.

When building your game, it’s often a good idea to make sure that data isn’t duplicated anywhere it’s not necessary. If every child had a record of the player’s health, then you’re wasting space on redundant data. The player’s health should only ever be located in the player object.

When new conditions are met, an event can be raised to tell the game state that the player’s health is low. When this event is raised, anyone observing this change should be notified. Then the observing objects can rush in to finish off the player.

### 8.13.4 What We’ve Learned

It’s unfortunate that we don’t have another few hundred pages for this book to go into more depth on the different design patterns. Each one has not only benefits but also some interesting drawbacks. A Singleton pattern is great for centralizing all of your object management. The main problem here is the fact that the Singleton tends to get very big once it’s managing a lot of different things.

There’s no perfect answer for which pattern any situation should use. In the end, a blend of a few different patterns is usually how the final implementation ends up. Holding too close to any single pattern will only accomplish slowing down overall development time and limit what your game can do.

The final product should be something fun for your player. Even if the code is a little bit awkward in some places, your player isn’t reading your code. So long as the code runs fast, reliable, and is easy to read, you’re on the right track.

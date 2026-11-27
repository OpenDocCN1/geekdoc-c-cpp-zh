We'll get to types in a few paragraphs. For now, know that type represents the kind of object you're dealing with. Keep in mind that a type is an object, not a class. Here's what we know so far:

+   - You make objects by cloning other objects.
+   - Objects are collections of slots.
+   - You get a slot's value by sending the message.

You can already see that Io is simple and fun. But sit back. We're only scratching the surface. Let's move on to inheritance.

# Objects, Prototypes, and Inheritance

In this section, we're going to deal with inheritance. Given a car that's also a vehicle, think of how you would model a ferrari object that is an instance of a car. In an object-oriented language, you'd do something like Figure 2, An object-oriented design, on page 65.

Let's see how you'd solve the same problem in a prototype language. We're going to need a few extra objects. Let's create another:

```
```
Io> Car := Vehicle clone
==> Car_0x100479338:
  type
Io> Car slotNames
==> list("type")
Io> Car type
==> Car
```
```

In Io-speak, we created a new object called Car by sending the clone message to the Vehicle prototype. Let's send description to Car:

```
```
Io> Car description
==> Something to take you far away
```
```

There's no description slot on Car. Io just forwards the description message to the prototype and finds the slot in Vehicle. It's dead simple but plenty powerful. Let's create another car, but this time, we'll assign it to ferrari:

```
```
Io> ferrari := Car clone
==> Car_0x1004743d0:
Io> ferrari slotNames
==> list()
```
```

A-ha! There's no type slot. By convention, types in Io begin with uppercase letters. Now, when you invoke the type slot, you'll get the type of your prototype:
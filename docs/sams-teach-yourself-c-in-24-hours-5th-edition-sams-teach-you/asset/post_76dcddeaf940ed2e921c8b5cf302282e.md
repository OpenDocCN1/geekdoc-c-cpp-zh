
In fact, you realize that some stored objects clearly are not wired (for example, user preferences). All wired objects, however, are stored, so your inheritance hierarchy so far is as reflected in Figure 22.1.

FIGURE 22.1 Initial inheritance hierarchy.

![](img/59b3c6cc5fde16af3a03983a4790e2b1_368_0.png)

> By the Way
> 
> One question you will confront throughout the design phase of your program is which routines you might buy and which you must write yourself. It is entirely possible that you can take advantage of existing commercial libraries to solve some or all your communications issues. Licensing fees and other nontechnical concerns must also be resolved.
> 
> It is often advantageous to purchase such a library, and to focus your energies on your specific program rather than to reinvent the wheel about secondary technical issues. You might even want to consider purchasing libraries that were not necessarily intended for use with C++, if they can provide fundamental functionality you'd otherwise have to engineer yourself. This can be instrumental in helping you hit your deadlines.

## Designing the Interfaces

It is important, at this stage of designing your product, to avoid being concerned with implementation. You want to focus all your energies on designing a clean interface among the classes, and then delineating what data and member functions each class will need.

It is often a good idea to have a solid understanding of the base classes before trying to design the more derived classes, so you decide to focus on pObject, pStored, and pWired.

The root class, pObject, will only have those data and functions that are common to everything on your system. Perhaps every object should have a unique identification number. You could create pID (PostMaster ID) and make that a member of pObject; but first you must ask yourself, “Does any object that is not stored and not wired need such a number?” That raises this question: Are there any objects that are not stored, but that are part of this hierarchy?

If there are no such objects, you might want to consider collapsing pObject and pStored into one class; after all, if all objects are stored, what is the point of the differentiation? Thinking this through, you realize that there might be some objects, such as address objects, that it would be beneficial to derive from pObject but that would never be stored on their own; if they would be stored as part of some other object.

This tells you that, for now, having a separate pObject class would be useful. You can imagine that there will be an address book that will be a collection of pAddress objects, and although no pAddress will ever be stored on its own, there would be utility in having each one have its own unique identification number. You tentatively assign pID to pObject; that means that pObject, at a minimum, will look like this:

```
class pObject
{
public:
pObject();
~pObject();
pID GetID() const;
void SetID();
private:
pID itsID;
}
```

Note a number of things about this class declaration. First, this class is not declared to derive from any other; this is your root class. Second, there is no attempt to show implementation, even for member functions such as GetID() that are likely to have inline implementation when you are done.

Third, const member functions are already identified; this is part of the interface, not the implementation. Finally, a new data type is implied: pID. Defining pID as a type rather than using, for example, unsigned long, puts greater flexibility into your design.

If it turns out that you don’t need an unsigned long, or that an unsigned long is not sufficiently large, you can modify pID. That modification will affect every place pID is used, and you won’t have to track down and edit every file with a pID in it.

For now, you use typedef to declare pID to be ULONG which, in turn, you declare to be unsigned long. This raises the question: Where do these declarations go?

When programming a large project, an overall design of the files is needed. A standard approach, one that you will follow for this project, is that each class appears in its own header file, and the implementation for the class member functions appears in an associated .cpp file. Therefore, you will have a file called Object.h and Object.hpp, and another called Object.cpp. You anticipate having other files such as Msg.hpp and Msg.cpp with the declaration of pMessage and the implementation of its functions, respectively.

## Building a Prototype

For a project as large as PostMaster, it is unlikely that your initial design will be complete and perfect. It would be easy to become overwhelmed by the sheer scale of the problem, and trying to create all the classes and to complete their interface before writing a line of working code is a recipe for disaster.

There are a number of good reasons to try out your design on a prototype—a quick-and-dirty working example of your core ideas. There are a number of different types of prototypes, however, each meeting different needs.

An interface design prototype provides the chance to test the look and feel of your product with potential users.

A functionality prototype does not have the final user interface, but enables users to try out various features, such as forwarding messages or attaching files.

Finally, an architecture prototype might be designed to give you a chance to develop a smaller version of the program and to assess how easily your design decisions will scale up as the program is flushed out.

It is imperative to keep your prototyping goals clear. Are you examining the user interface, experimenting with functionality, or building a scale model of your final product? A good architecture prototype makes a poor user interface prototype, and vice versa.

It is also important to keep an eye on overengineering of the prototype, or becoming so concerned with the investment you've made in the prototype that you are reluctant to tear down the code and redesign as you progress.

## The 80/80 Rule

A good design rule of thumb at this stage is to design for those things that 80% of the people want to do 80% of the time, and to set aside your concerns about the remaining 20%. The boundary conditions will need to be addressed sooner or later, but the core of your design should focus on the 80/80.

Accordingly, you might decide to start by designing the principal classes, setting aside the need for the secondary classes. Further, when you identify multiple classes that will have similar designs with only minor refinements, you might choose to pick one representative class and focus on that, leaving until later the design and implementation of its close cousins.

> There is another rule, the 80/20 rule, that states this: The first 20% of your program will take 80% of your time to code; the remaining 80% of your program will take the other 80% of your time! The real rule is that 80% of the time is required to do 20% of the work—or that 80% of a company's profit will come from 20% of the customers. This rule has wide application.

## Designing the PostMasterMessage Class

In keeping with these considerations, you decide to focus on the PostMasterMessage. This is the class that is most directly under your control.

As part of its interface, PostMasterMessage needs to talk with other types of messages, of course. You hope to be able to work closely with the other message providers, and to get their message format specifications, but for now you can make some smart guesses just by observing what is sent to your computer as you use their services.

In any case, you know that every PostMasterMessage will have a sender, a recipient, a date, and a subject, as well as the body of the message and perhaps attached files. This tells you that you'll need accessors for each of these attributes, as well as member functions to report on the size of the attached files, the size of the messages, and so forth.

Some of the services to which you will connect will use rich text—that is, text with formatting instructions to set the font, character size, and attributes such as bold and italic. Other services do not support these attributes, and those that do might or might not use their own proprietary scheme for managing rich text. Your class needs conversion functions to turning rich text into plain ASCII, and perhaps for turning other formats into PostMaster formats.

## The Application Programming Interface

An application programming interface (API) is a set of documentation and routines for using a service. Many of the mail providers will give you an API so that PostMaster mail can take advantage of their more advanced features, such as rich text and

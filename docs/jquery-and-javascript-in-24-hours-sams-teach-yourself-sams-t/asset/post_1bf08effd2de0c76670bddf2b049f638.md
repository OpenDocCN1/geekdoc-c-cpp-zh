
You confirm your early decision that you will read each mail message in its original format and transform it to PostMaster format. This way you only will have to store one record format, and writing to and reading from the disk will be simplified. You also decide to separate the header information (sender, recipient, date, title, and so on) from the body of the message. Often the user will want to scan the headers without necessarily reading the contents of all the messages. You anticipate that a time might come when users will want to download only the headers from the message provider, without getting the text at all, but for now you intend that version one of PostMaster always will get the full message, although it might not display it to the user.

## Initial Class Design

This analysis of the messages leads you to design the Message class. In anticipation of extending the program to non-email messages, you derive EmailMessage from the abstract base Message. From EmailMessage you derive PostMasterMessage, InterchangeMessage, OutlookMessage, GmailMessage, and so on.

Messages are a natural choice for objects in a program handling mail messages, but finding all the right objects in a complex system is the greatest challenge of object-oriented programming. In some cases, such as with messages, the primary objects seem to fall out of your understanding of the problem. More often, however, you have to think long and hard about what you are trying to accomplish to find the right objects.

Don't despair. Most designs are not perfect the first time. A good starting point is to describe the problem out loud. Make a list of all the nouns and verbs you use when describing the project. The nouns are good candidates for objects. The verbs might be the functions of those objects (or they might be objects in their own right). This is not a foolproof technique, but it is a good technique to use when getting started on your design.

Now the question arises, "Should the message header be a separate class from the body?" If so, do you need parallel hierarchies—ForumBody and ForumHeader as well as EmailBody and EmailHeader?

Parallel hierarchies often are a warning sign of a bad design. It is a common error in object-oriented design to have a set of objects in one hierarchy and a matching set of manager objects in another. The burden of keeping these hierarchies up-to-date and in sync with each other soon becomes overwhelming: a classic maintenance nightmare.

There are no hard-and-fast rules to designing a class hierarchy, of course, and at times parallel hierarchies are the most efficient way to solve a particular problem. Nonetheless, if you see your design moving in this direction, you should rethink the problem because a more elegant solution might be available.

When the messages arrive from the email provider, they will not necessarily be separated into header and body; many will be one large stream of data that your program will have to disentangle. Perhaps your hierarchy should reflect that idea directly.

Further reflection on the tasks at hand leads you to list the properties of these messages, with an eye toward introducing capabilities and data storage at the right level of abstraction. Listing properties of your objects is a good way to find the data members, as well as to shake out other objects you might need.

Mail messages will need to be stored, as will the user's preferences, phone numbers, and so forth. Storage clearly needs to be high up the hierarchy. Should the mail messages necessarily share a base class with the preferences?

## Rooted Hierarchies Versus Non-Rooted

There are two overall approaches to inheritance hierarchies: You can have all, or nearly all, of your classes descend from a common root class, or you can have more than one inheritance hierarchy. An advantage of a common root class is that you often can avoid multiple inheritance; a disadvantage is that many times implementation will climb up into the base class.

A set of classes is rooted if all share a common ancestor. Non-rooted hierarchies do not all share a common base class.

Because you know that your product will be developed on many platforms, and because multiple inheritance is complex and not necessarily well supported by all compilers on all platforms, your first decision is to use a rooted hierarchy and single inheritance. You decide to identify those places where multiple inheritance might be used in the future. You then can design so that breaking apart the hierarchy and adding multiple inheritance at a later time need not be traumatic to your entire design.

You decide to prefix the name of all your internal classes with the letter p, so that you can easily and quickly tell which classes are yours and which are from other libraries.

Your root class will be pobject. Nearly every class you create will descend from this object. pobject itself will be kept fairly simple; only the data that absolutely every item shares will appear in this class.

If you want a rooted hierarchy, you should give the root class a fairly generic name (like pobject) and few capabilities. The point of a root object is to be able to create collections of all its descendants and refer to them as instances of pobject. The trade-off is that rooted hierarchies often push the interface up into the root class.

The next likely candidates for top-of-the-hierarchy status are pStored and pWired. pStored objects are saved to a file at various times (for example, when the program is not in use), and pWired objects are sent over the network. Because nearly all your objects will need to be stored to files, it makes sense to push this functionality high up in the hierarchy. All the objects that are sent over the network must be stored, but not all stored objects must be sent over the network, so it makes sense to derive `pWired` from `pStored`.

Each derived class acquires all the knowledge (data) and functionality (member functions) of its base class, and each should have at least one discrete additional capability. Thus, `pWired` might add various functions, but all these functions are designed to facilitate transfer of data over a modem.

It is possible that all wired objects are stored, or that all stored objects are wired, or that neither of those statements is true. If only some wired objects are stored, and only some stored objects are wired, you will be forced either to use multiple inheritance or to design around the problem. A potential hack for such a situation would be to inherit `Wired` from `Stored`, then make the stored functions do nothing or return an error for those objects that are sent over a network but never stored.

In fact, you realize that some stored objects clearly are not wired (for example, user preferences). All wired objects, however, are stored, so your inheritance hierarchy so far is as reflected in Figure 22.1.

![](img/c6e027e41207f35531fd98ccb36ed4fe_368_0.png)

FIGURE 22.1 Initial inheritance hierarchy.

## NOTE

One question you will confront throughout the design phase of your program is which routines you might buy and which you must write yourself. It is entirely possible that you can take advantage of existing commercial libraries to solve some or all of your communications issues. Licensing fees and other nontechnical concerns must also be resolved.

It often is advantageous to purchase such a third-party library, and to focus your energies on your specific program rather than to reinvent the wheel about secondary technical issues. You might even want to consider purchasing libraries that were not necessarily intended for use with C++, if they can provide fundamental functionality you'd otherwise have to engineer yourself. This can be instrumental in helping you hit your deadlines.

## Designing the Interfaces

It is important, at this stage of designing your product, to avoid being concerned with implementation. You want to focus all your energies on designing a clean interface among the classes, then delineating what data and member functions each class will need.

It often is a good idea to have a solid understanding of the base classes before trying to design the more derived classes, so you decide to focus first on `pobject`, `pstored`, and `pwired`.

The root class, `pobject`, will only have those data and functions that are common to everything on your system. Perhaps every object should have a unique identification number. You could create `pid` (PostMaster ID) and make that a member of `pobject`; but first you must ask yourself, "Does any object that is not stored and not wired need such a number?" That raises this question: Are there any objects that are not stored, but that are part of this hierarchy?

If there are no such objects, you might want to consider collapsing `pobject` and `pstored` into one class; after all, if all objects are stored, what is the point of the differentiation? Thinking this through, you realize that there might be some objects, such as address objects, that would be beneficial to derive from `pobject` but will never be stored on their own; if they are stored it will be as part of some other object.

This tells you that, for now, having a separate `pobject` class would be useful. You can imagine that there will be an address book which will be a collection of `pAddress` objects, and although no `pAddress` ever will be stored on its own, there would be utility in giving each one its own unique identification number. You tentatively assign `pid` to `pobject`; that means `pobject`, at a minimum, will look like this:

```
class pobject
{
public:
	pobject();
	~pobject();
}
```

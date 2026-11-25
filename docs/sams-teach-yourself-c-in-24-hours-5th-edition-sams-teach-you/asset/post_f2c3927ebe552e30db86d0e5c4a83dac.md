
embedding files. You also want to publish an API for PostMaster so that other providers can plan for working with PostMaster in the future.

Your PostMasterMessage class needs to have a well-designed public interface, and the conversion functions will be a principal component of PostMaster's API. Listing 22.2 illustrates what PostMasterMessage's interface looks like so far.

> Because this listing does not define the base class (MailMessage), it will not compile.

## LISTING 22.2 The Full Text of PostMasterMessage.cpp

```
1: class PostMasterMessage : public MailMessage
2: {
3: public:
4: PostMasterMessage();
5: PostMasterMessage(
6: pAddress sender,
7: pAddress recipient,
8: pString subject,
9: pDate creationDate);
10:
11: // other constructors here
12: // remember to include copy constructor
13: // as well as constructor from storage
14: // and constructor from wire format
15: // Also include constructors from other formats
16:
17: pAddress& getSender() const;
18: pAddress& getRecipient() const;
19: void setSender(pAddress&);
20: // other member accessors
21: // operator functions here, including operator equals
22: // to turn messages of other formats into PostMaster messages
23:
24: private:
25: pAddress sender;
26: pAddress recipient;
27: pString subject;
28: pDate creationDate;
29: pDate lastModDate;
30: pDate firstReadDate;
31: pDate lastReadDate;
32: };
```

Class PostMasterMessage is declared to derive from MailMessage. A number of constructors will be provided, facilitating the creation of PostMasterMessages from other types of mail messages.

A number of accessors are anticipated for reading and setting the various member data, as well as accessors for turning all or part of a message into other message formats. You anticipate storing these messages to disk and reading them from the wire, so accessors are noted for those purposes as well.

## Programming in Large Groups

Even this preliminary architecture is enough to indicate how the various development groups ought to proceed. The Communications group can go ahead and start work on the communications back end, negotiating a narrow interface with the Message Format group.

The Message Format group will probably lay out the general interface to the Message classes, as was begun earlier, and then will turn its attention to the question of how to write data to the disk and read it back. After this disk interface is well understood, the team will be in a good position to negotiate the interface to the communications layer.

The message editors will be tempted to create editors with an intimate knowledge of the internals of the message class, but this would be a bad design mistake. They too must negotiate a very narrow interface to the message class; message editor objects should know very little about the internal structure of messages.

## Ongoing Design Considerations

As the project continues, you will repeatedly confront this basic design issue: In which class should you put a given set of functionality (or information)? Should the message class have this function, or should the address class? Should the editor store this information, or should the message store it itself?

Your classes should operate on a need-to-know basis, much like secret agents. They shouldn't share any more knowledge than is absolutely necessary.

As you progress with your program, you will face hundreds of design issues. They will range from the more global questions, “What do we want this to do?” to the more specific, “How do we make this work?”

Although the details of your implementation won’t be finalized until you ship the code, and some of the interfaces will continue to shift and change as you work, you must ensure that your design is well understood early in the process. It is imperative that you know what you are trying to build before you write the code. The single most frequent cause of software dying on the vine must be that there is not sufficient agreement, early enough in the process, about what is being built.

To get a feel for what the design process is like, examine this question: What will be on the menu? For PostMaster, the first choice is probably New Mail Message, and this immediately raises another design issue: When the user selects New Mail Message, what happens? Does an editor get created, which in turn creates a mail message, or does a new mail message get created, which then turns the editor?

The command you are working with is New Mail Message, so creating a new mail message seems like the obvious thing to do. But what happens if the user clicks Cancel after starting to write the message? Perhaps it would be cleaner to first create the editor and have it create (and own) the new message.

The problem with this approach is that the editor will need to act differently if it is creating a message than if it were editing the message; whereas if the message is created first, then handed to the editor, only one set of code needs to exist because everything is an edit of an existing message.

If a message is created first, who creates it? Is it created by the menu command code? If so, does the menu also tell the message to edit itself, or is this part of the constructor function of the message?

It makes sense for the constructor to do this at first glance; after all, every time you create a message you’ll probably want to edit it. Nonetheless, this is not a good design idea. First, it is possible that the premise is wrong: you might create “canned” messages (that is, error messages mailed to the system operator) that are not put into an editor. Second, and more important, a constructor’s job is to create an object; it should do no more and no less than that. After a mail message is created, the constructor’s job is done. Adding a call to the edit function just confuses the role of the constructor and makes the mail message vulnerable to failures in the editor.

Worse yet, the edit function will call another class—the editor—causing its constructor to be called. But the editor is not a base class of the message, nor is it contained within the message. It would be unfortunate if the construction of the message depended on successful construction of the editor.

Finally, you won’t want to call the editor at all if the message can’t be successfully created; yet successful creation would, in this scenario, depend on calling the editor! Clearly, you want to fully return from message’s constructor before calling Message::Edit().

## Working with Driver Programs

One approach to surfacing design issues is to create a driver program early in the process. A driver program is a function that exists only to demonstrate or test other functions. For example, the driver program for PostMaster might offer a simple menu that will create PostMasterMessage objects, manipulate them, and otherwise exercise some of the design. Another term for this is test harness.

Listing 22.3 illustrates a somewhat more robust definition of the PostMasterMessage class and a simple driver program.

## LISTING 22.3 The Full Text of Driver.cpp

```
1: #include <iostream>
2: #include <string>
3:
4: typedef unsigned long pDate;
5:
6: enum SERVICE { PostMaster, Interchange,
7: Gmail, Hotmail, AOL, Internet };
8:
9: class String
10: {
11: public:
12: // constructors
13: String();
14: String(const char * const);
15: String(const String&);
16: ~String();
17:
18: // overloaded operators
19: char& operator[](int offset);
20: char operator[](int offset) const;
21: String operator+(const String&);
22: void operator+=(const String&);
23: String& operator=(const String&);
24: friend std::ostream& operator<<
25: (std::ostream& stream, String& newString);
26: // General accessors
27: int getLen() const { return len; }
28: const char * getString() const { return string; }
29: static int constructorCount;
30:
31: private:
32: String(int); // private constructor
33: char * string;
34: int len;
35: };
36:
37: // default constructor creates string of 0 bytes
38: String::String()
39: {
40: string = new char[1];
41: string[0] = '\0';
42: len = 0;
43: // std::cout << "\tDefault string constructor\n";
44: // constructorCount++;
45: }
46:
47: // private (helper) constructor, used only by
48: // class functions for creating a new string of
49: // required size. Null filled.
```

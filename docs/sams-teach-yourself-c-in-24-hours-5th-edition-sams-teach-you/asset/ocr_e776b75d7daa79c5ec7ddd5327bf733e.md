Accordingly, you might decide to start by designing the principal classes, setting aside the need for the secondary classes. Further, when you identify multiple classes that will have similar designs with only minor refinements, you might choose to pick one representative class and focus on that, leaving until later the design and implementation of its close cousins.

> There is another rule, the 80/20 rule, that states this: The first 20% of your program will take 80% of your time to code; the remaining 80% of your program will take the other 80% of your time! The real rule is that 80% of the time is required to do 20% of the work—or that 80% of a company's profit will come from 20% of the customers. This rule has wide application.

# Designing the PostMasterMessage Class

In keeping with these considerations, you decide to focus on the PostMasterMessage. This is the class that is most directly under your control.

As part of its interface, PostMasterMessage needs to talk with other types of messages, of course. You hope to be able to work closely with the other message providers, and to get their message format specifications, but for now you can make some smart guesses just by observing what is sent to your computer as you use their services.

In any case, you know that every PostMasterMessage will have a sender, a recipient, a date, and a subject, as well as the body of the message and perhaps attached files. This tells you that you'll need accessors for each of these attributes, as well as member functions to report on the size of the attached files, the size of the messages, and so forth.

Some of the services to which you will connect will use rich text—that is, text with formatting instructions to set the font, character size, and attributes such as bold and italic. Other services do not support these attributes, and those that do might or might not use their own proprietary scheme for managing rich text. Your class needs conversion functions to turning rich text into plain ASCII, and perhaps for turning other formats into PostMaster formats.

# The Application Programming Interface

An application programming interface (API) is a set of documentation and routines for using a service. Many of the mail providers will give you an API so that PostMaster mail can take advantage of their more advanced features, such as rich text and
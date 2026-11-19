You can also make types for playlists or other groupings of information that would benefit from encapsulation. Put the main script into an object with a main and you have an application.

+   12. There are a number of features of the L-Systems script from project 4 (p.388) that call for object-orientation. Starting at the top, an L-System should be represented by a class that includes multiple Productions as well as an initial value. The Production type should be a class that includes a Char for the character that is being changed and a String for what it should result in.

One of the advantages of encapsulating a production in an L-System is that you can make probabilistic productions. These start with a single character, but can result in various different Strings depending on a random value. Whether a Production is deterministic or not does not really matter to the whole system as all the system does is ask for what a given character will be converted to.

Using a String to represent the state of the L-System at any given time works fine, but there is some benefit to creating your own class that is wrapped around a String. This class might also include information on what generation you are at in applying the productions. The advantage of this is that the type makes it clear this is not any random String, instead it is the state of an L-System.

You should make these changes and adjust the script to go into an object with a main to create a complete application.

Additional exercises and projects, along with data files, are available on the book's website.
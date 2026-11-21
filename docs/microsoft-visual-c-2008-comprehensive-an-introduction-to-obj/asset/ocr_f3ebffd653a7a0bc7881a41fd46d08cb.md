```
class Book
{
   private string title;
   private int numPages;
   private double price;
   public string Title
   {
      get
      {
         return title;
      }
      set
      {
         title = value;
      }
   }
   public void AdvertisingMessage()
   {
      Console.WriteLine("Buy it now: {0}", Title);
   }
}
```

> A fully developed Book class would contain properties for the nonstatic members of this data fields. This version excludes those properties to keep the example short.

Figure 7-15 Partially developed Book class

> When you compile the Book class, you receive warnings that the numPages and price fields are never used. The omission was purposeful for this demonstration program.

Storing a single Book object requires allocating storage space for three separate fields; the storage requirements for Book objects used by a library or retail bookstore would be far more considerable, but necessary—each Book must be able to “hold” its own data, including publisher, date published, author, ISBN, and so on. If each Book object also required its own copy of each property and method contained in the class, the storage requirements would multiply. It makes sense that each Book needs space to store its unique title and other data, but because every Book uses the same methods, storing multiple copies is wasteful and unnecessary.

> An object’s non-static fields are “instance variables” because there is storage space for each object instance.

Fortunately, each Book object does not need to store its own copy of each property and method. Whether you make the method call myBook.AdvertisingMessage() or yourBook.AdvertisingMessage(), you access the same AdvertisingMessage() method. However, there must be a difference between the two method calls, because each displays a different title in its message. The difference lies in an implicit, or invisible, reference that is passed to every instance method and property accessor. The implicitly passed reference is the this reference. When you call the method myBook.AdvertisingMessage(), you automatically pass the this reference to the method so the method knows which instance of Book to use.

> Only nonstatic methods receive a this reference. Nonstatic methods are instance methods—they can work differently and appropriately for each object—so it makes sense that they receive a this reference.
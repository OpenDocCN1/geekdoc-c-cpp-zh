```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CreatingClasses
{
class Book
{
private string title;
private string author;
private int pages;
private int wordCount;

public Book(string title, string author)
{
this.title = title;
this.author = author;
}

public Book(string title, string author, int pages, int wordCount)
{
this.title = title;
this.author = author;
this.pages = pages;
this.wordCount = wordCount;
}

public string GetTitle()
{
return title;
}

public void SetTitle(string title)
{
this.title = title;
}

public void AssignWordCountFromText(string text)
{
wordCount = text.Split(' ').Length;
}
}
```

We've made all of these methods **public**, which means they can be called from both inside and outside the **Book** class. If somebody has a **Book** instance, then they'll be able to invoke these methods on it. This was by design here, but we can have private methods as well, which can be called only from inside the class. In this case, these become utility methods of the class itself.

You'll also notice that we have a method that starts with **Get** and another that starts with **Set**. These retrieve (“get”) the value of some piece of data (**title** in this particular case) and request a new value be assigned to the data. These are called “getters” and “setters”, and they're a very common thing to see in a class. (So much so that we'll talk about a more powerful way of doing this in Chapter 19). While we only made a **GetTitle** and **SetTitle**, you can easily imagine having a **GetAuthor** and **SetAuthor**, a **GetPages** and a **SetPages**, and so on.

You can see that for the **GetTitle** and **SetTitle** methods above, they simply pass through to the instance variable. In this case, you might be tempted to say, “Let's just make **title** public, and let people just directly read from or write to that variable.” The syntax there would definitely be cleaner. But remember that classes should protect their own data. This protection means keeping the instance variables private in
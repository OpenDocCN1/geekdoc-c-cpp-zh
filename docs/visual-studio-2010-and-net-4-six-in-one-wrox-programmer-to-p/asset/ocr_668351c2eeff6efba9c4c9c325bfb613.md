# LISTING 18-25: BookRepository.cs (extract)

```
using System;
using System.Linq;
using AcmeDomain;

namespace AcmeLibrary.Models
{
    public IBook GetBookById(int id)
    {
        using (var context = new AcmeLibraryDataEntities())
        {
            var book = context.Books.First(b => b.Id == id);
            if (book != null) context.Detach(book);
            return book;
        }
    }

    public void InsertBook(IBook book)
    {
        var newBook = book as Book;
        if (newBook == null)
            throw new ArgumentException("AcmeLibrary.Model.Book expected.", "book");
        using (var context = new AcmeLibraryDataEntities())
        {
            context.AddToBooks(newBook);
            context.SaveChanges();
        }
    }
    // --- Other methods are omitted from this listing
}
```

Code file [BookRepository.cs] available for download at Wrox.com

The BookController class does not consume BookRepository directly. Instead, it uses the repository interface, as shown in the code extract in Listing 18-26.

# LISTING 18-26: BookController.cs (extract)

```
using System;
using System.Web.Mvc;
using AcmeDomain;
using AcmeLibrary.Models;

namespace AcmeLibrary.Controllers
{
    public class BookController : Controller
```
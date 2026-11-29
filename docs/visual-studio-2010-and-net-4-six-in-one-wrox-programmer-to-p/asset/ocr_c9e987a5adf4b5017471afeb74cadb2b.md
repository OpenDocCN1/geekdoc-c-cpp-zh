method. However, when you have many rules to check, you can become confused and forget about checking each rule at both in the Create and Edit actions. The best solution is to raise validation to the model level.

There are several ways to solve this, depending on the architecture pattern — and style — you intend to use in your application. Here is one solution that adds a validation method to the Book entity class:

Add a new file named BookValidation.cs to the Models folder. Extend the Book entity class with a Validate method, as shown in Listing 18-18.

# LISTING 18-18: BookValidation.cs

```
using System;
using System.Web.Mvc;

namespace AcmeLibrary.Models
{
    public partial class Book
    {
        public void Validate(ModelStateDictionary modelState)
        {
            if (Published != null &&
                (Published.Value - DateTime.Now).TotalDays > 180)
            {
                modelState.AddModelError("Published",
                    "A future publication date cannot be ahead more than 180 days");
            }
        }
    }
}
```

Code file [BookValidation.cs] available for download at Wrox.com

This code is really simple, and now you can invoke Validate in the Create and Edit actions:

```
[HttpPost]
public ActionResult Create(Book newBook)
{
    newBook.Validate(ModelState);
    if (ModelState.IsValid)
    {
        // ...
    }
    return View(newBook);
}
```

```
[HttpPost]
public ActionResult Edit(Book editedBook)
```
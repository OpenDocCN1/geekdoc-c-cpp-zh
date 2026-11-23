So far, the code for the Razor Pages was not different from using the controllers from ASP.NET Core MVC. The most interesting part for Razor Pages follow in the next sections.

# Using Inline Code

After you create the project and add code to access the database, Razor Pages can be added using the Visual Studio Item Template Razor Pages. With this template, you can select between a simple Razor Page, a Razor Page using Entity Framework, and multiple Razor Pages using Entity Framework (see Figure 31-26). While the dialog lists Entity Framework, EF Core can be used to create these pages. Let's begin with a simple Razor Page.

![](bbox=[0.095, 0.26, 0.88, 0.56])

# FIGURE 31-26

After selecting Razor Pages, you can select the options Generate a PageModel class, Create as a Partial View, and Use a Layout Page (see Figure 31-27). While you already know partial views and layout pages from this chapter with ASP.NET Core MVC, the selection for the PageModel is new with Razor Pages. When you selecting the option Generate a PageModel class, a code-behind file gets generated; without PageModel, all the C# code needs to go within the CSHTML file. With the sample code, the first created page will be inline, without code-behind.

When you request the page from the browser, all the books from the database should be shown in a table. On top of the CSHTML file you can see a page directive. This directive marks the file as Razor Page. Because the BooksContext class is registered in the dependency injection container, you can inject it directly into the page by using @inject. This uses the same functionality as you've seen in this chapter in the section “Using Dependency Injection in Views” (code file RazorPagesSample/Pages/Inline.cshtml):

```
@page
@using RazorPagesSample.Models
@inject BooksContext _context
@{
    ViewData["Title"] = "Inline";
}
```
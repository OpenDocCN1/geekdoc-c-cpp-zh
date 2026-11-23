![](bbox=[0.1, 0.09, 0.88, 0.55])

FIGURE 28-5

# UNIT TESTING WITH EF CORE

When you create unit tests, you need to replace dependencies with test classes that offer test data. What about dependencies on the Entity Framework Core (EF Core) context? Usually there’s not an interface that is implemented by the context, but the context (for example, the BooksContext) is injected itself. EF Core offers a solution with a memory-based provider that can be used as a mocking class instead of using the EF Core SQL Server provider.

> **NOTE** EF Core is discussed in detail in Chapter 26, “Entity Framework Core.”

Let’s start with a simple Book type, a BooksContext, and a BooksService. The BooksService class should be tested from unit tests.

The Book class is a simple class that keeps a few properties (code file EFCoreSample/EFCoreSample/Book.cs):

```
public class Book
{
```
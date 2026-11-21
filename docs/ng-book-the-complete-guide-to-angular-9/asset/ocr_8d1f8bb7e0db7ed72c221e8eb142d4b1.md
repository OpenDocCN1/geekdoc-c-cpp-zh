If you ever feel like you’re missing the context for a code example, open up the full code file using your favorite text editor. This book is written with the **expectation** that you’ll also be looking at the **example code** alongside the manuscript.

For example, we often need to *import* libraries to get our code to run. In the early chapters of the book we show these *import* statements, because it’s not clear where the libraries are coming from however. However, the later chapters of the book are more advanced and they focus on *key concepts* instead of repeating boilerplate code that was covered earlier in the book. If at any point you’re not clear on the context, open up the code example on disk.

# # Code Block Numbering

In this book, we sometimes build up a larger example in steps. If you see a file being loaded that has a numeric suffix, that generally means we’re building up to something bigger.

For instance, in the Dependency Injection chapter you may see a code block with the filename: `price.service.1.ts`. When you see the `.N.ts` syntax that means we’re building up to the ultimate file, which will **not** have a number. So, in this case, the final version would be: `price.service.ts`. We do it this way so that a) we can unit test the intermediate code and b) you can see the whole file in context at a particular stage.

# # A Word on Versioning

As you may know, the Angular covered in this book is a descendant of an earlier framework called “AngularJS”. This can sometimes be confusing, particularly when reading supplementary blogs or documentation.

The official branding guidelines state that “AngularJS” is a term reserved for AngularJS 1.x, that is, the early versions of “Angular”.

Because the new version of Angular used TypeScript (instead of JavaScript) as the primary language, the “JS” was dropped, leaving us with just *Angular*. For a long time the only consistent way to distinguish the two was folks referred to the *new* Angular as *Angular 2*.
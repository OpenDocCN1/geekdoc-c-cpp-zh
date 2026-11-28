Any time you use a type name in your code, you have the option of using the type's fully qualified name. Since Console's fully qualified name is System.Console, we could have written Hello World like this:

```
System.Console.WriteLine("Hello, World!");
```

In fact, by default, we're required to use a type's fully qualified name. We saw an example of this in Level 32 when we talked about StringBuilder. The code there included this line:

```
System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder();
```

So why haven't we had to write System.Console everywhere?

It's complicated.

You can include a line at the top of any file that tells the compiler, “I’m going to be using this namespace a lot. I want to use simple type names for things in this namespace. When you see a plain type name, look in this namespace for it.” This line is called a using directive. For example:

```
using System.Text;

StringBuilder stringBuilder = new StringBuilder();
stringBuilder.Append("Hello, ");
stringBuilder.Append("World!");
Console.WriteLine(stringBuilder.ToString());
```

With that using directive at the top of the file, we no longer need to use StringBuilder's fully qualified name when referring to that type.

In the future, you will want to pay attention to what namespace types live in, so you can either use their fully qualified name or add a using directive for their namespace. If you attempt to use a type's simple name without the correct using directive, you will get a compiler error because the compiler won't know what the identifier refers to.

These using directives partially explain why we don't always need to write out System.Console, but we haven't added using System; to our programs either. Why?

When you look at older C# code, you will find that they almost invariably start with using System; and a small pile of other using directives.

Starting with C# 10 projects, several using directives are added implicitly—you don't need to add them yourself. The automatic list includes both System and System.Collections.Generic, which we have encountered. It also includes System.IO, System.Linq, System.Net.Http, System.Threading, and System.Threading.Tasks, most of which we'll cover before the end of this book.

Because these extremely common namespaces are added implicitly, the pile of using directives at the start of a file only lists the non-obvious namespaces used in the file.

You can turn this feature off, but I recommend leaving it on, as it eliminates cluttered, obvious using directives across your code, which is a big win. On the other hand, if you're stuck in an older codebase and can't use this feature, you'll have to add using directives for every namespace you want to use or use fully qualified names.

For namespaces not in the list above, like System.Text, you will still need to add a using directive.
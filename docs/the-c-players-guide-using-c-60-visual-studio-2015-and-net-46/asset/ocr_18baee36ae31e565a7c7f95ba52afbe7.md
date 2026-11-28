![](bbox=[0.7, 0.13, 0.97, 0.31])

# Extension Methods

+   ## In a Nutsell
+   * Extension methods let you define a method that feels like it belongs to a class that you don't have control over.
+   * Extension methods are defined as static classes as static methods. The first parameter of the method is the type of the class that you want to add the extension method to, and it must be marked with the **this** keyword: `public static class StringExtensions { public static string ToRandomCase(this string text) { /* implementation here... */ }`.
+   * Once an extension method has been created, you can call it as though it is a part of the class: `string text = "Hello World!"; randomCaseText = text.ToRandomCase();`.
+   * Extension methods are syntactic sugar to make your code look cleaner. The C# compiler rewrites into a direct call of the static method.

Let's say that you are using a class that someone else made. Perhaps one of the classes that comes with the .NET Framework, like the `string` type.

What if you're using that type, and you wish it had a method that it doesn't have? Particularly, if you don't have the ability to modify it? If it's one of your own classes, you can simply add it in. But if it's not one that you can modify, what then?

The `string` type has a `ToUpperCase()` method and a `ToLowerCase()` method, but what if we want to create a method to convert it to a random case, so each letter is randomly chosen to be upper case or lower case? (SomeEtHIng LiKe THIs.) Writing the method is relatively easy, but wouldn't it be nice if we could make it so that we can say something like `myString.ToRandomCase()` just like we can do with `myString.ToUpperCase()`? Without having access to the class, we wouldn't normally have the ability to add our `ToRandomCase()` method as a new method in the class.

Normally.
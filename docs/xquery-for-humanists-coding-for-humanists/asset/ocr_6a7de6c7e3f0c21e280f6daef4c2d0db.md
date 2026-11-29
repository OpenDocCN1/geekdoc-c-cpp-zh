In fact, this expression evaluates without any error to the integer 2. How is that possible, given the immutability of variables in XQuery? The answer is that the XQuery processor is silently creating new names for your variables so that you’re following the rules without knowing it. The query above actually creates two distinct variables under the hood; we’ll just call them `$id_a` and `$id_b`. When you try to change the value of a variable within the scope of the original one, as we did in the expression above, the processor kindly avoids an error by rewriting both names. From your perspective, you don’t notice any change. It appears to you as if the variable’s value has changed. Actually, both variables continue to exist with different values, but the second variable, `$id_b`, has `shadowed`, or blocked access to, the first one, `$id_a`. There’s no way for you to reach back to get the first variable. The processor knows it is there and can access its value if necessary, but the first variable is put safely out of your reach. You can’t change it, even if you want to!

As a practical matter when writing your XQuery, we recommend against shadowing your variables in this way. While you can also write queries that reuse variable names, we recommend against it to readers who are new to programming, mostly to avoid confusing yourself. If you have experience with an imperative language, it is especially important that you unlearn the habit of changing variables.

A common scenario in which you might be tempted to reuse a variable name is when you are applying a series of transformations or operations on some starting value. For example, let’s say you want to take a person’s name and create an identifier for this, which could be used as part of a filename or a URL. Filenames and URLs are often “cleanest” when they use lower-case letters, swap out spaces for hyphens, and drop any punctuation. In other words, we might take a resource about Franklin D. Roosevelt and transform it into `franklin-d-roosevelt` using the following expression:

```
xquery version "3.1";

let $name := "Franklin D. Roosevelt"
let $url := fn:lower-case($name)
let $url := fn:replace($url, "\\W+", "-")
return $url
```
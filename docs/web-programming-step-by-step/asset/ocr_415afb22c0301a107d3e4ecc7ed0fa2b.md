```
tagname.class {
  property: value;
  ...
}
```

# Example 3.40 Syntax template for tag/class selector

```
h2.urgent {
  text-align: center;
}
```

# Example 3.41 Tag/class selector

Some web programmers have trouble remembering which of id and class uses the hash sign # for its CSS selector and which uses the dot. We use a mnemonic device to help remember this. Our students have learned Java before learning CSS; compiling a Java program produces a .class ("dot-class") file. So we tell them to remember "dot-class" because the dot goes with class here as well.

The names you give for your IDs and classes are largely up to you, but some names are better than others. Many programmers name them poorly, choosing names based on how they want the content to look. Examples are redtext, boldheading, centered, and bigfont. These are poor names because they focus on appearance rather than on the meaning of content. If the web designer changes the appearance, such as making redtext items blue, the names won't make sense.

> Don't Be a Newb
> Give your IDs and classes semantic names

Instead, focus on the semantics and meaning of the content. Why is the text red? If the text is red to alert the user about an important warning, name the class warning instead. What text is being shown in the biggerfont? If the biggerfont is used for emphasis, maybe you should just use an em HTML tag instead and then style em tags to use a larger non-italic font. Semantic names are better for those designing the page and anyone reading it later to try to understand its content.

# 3.3.4 Pseudo-class Selectors

A CSS pseudo-class is a special kind of selector that targets an element only under certain specific conditions, generally based on the state of that element. For example, using a pseudo-class selector you can apply a style only to links that have already been clicked, or to every other row of a table, or only to elements that are currently underneath the mouse cursor, and so on.

A pseudo-class selector begins with a colon, followed by its name. Some pseudo-classes have additional information provided in parentheses after the name of the pseudo-class. A pseudo-class can be written by itself, in which case it applies to all elements, or preceded by any other selector, in which case it applies only to the specific element(s) targeted by that selector. Example 3.42 shows the general syntax.

> pseudo-class selector
> A CSS rule beginning with a colon (:) that applies only to particular element(s) under specific conditions.

```
selector: pseudoclassname {
  property: value;
  ...
}

selector: pseudoclassname(parameters) {
  property: value;
  ...
}
```

# Example 3.42 Syntax template for pseudo-class selector
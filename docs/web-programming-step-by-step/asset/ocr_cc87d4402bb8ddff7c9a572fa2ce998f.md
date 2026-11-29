```
$$("div#news p.announcement").each(function(p) { p.hide(); });
```

# Example 10.12 Using the each function

You can take the each idiom a step further. If the function you want to apply to each DOM element in your search is simply to call one of that element's own parameterless methods on itself (such as hide, show, scrollTo, etc.), you can simply pass the appropriate method itself as your function parameter to each. The methods are stored inside of Prototype's Element object, so you can refer to them with names such as Element.scrollTo or Element.show. Example 10.13 demonstrates this clever technique; the code behaves the same way as the preceding example.

```
$$("div#news p.announcement").each(Element.hide);
```

# Example 10.13 Using each with Element methods

Though each is useful, the authors of this textbook generally tend to favor the classic approach of fetching the results and looping over them with a for loop because the code is more understandable to many students or programmers who are less familiar with quirks of the Prototype library.

$$ can also be used in a window.onload handler to attach event handlers to a group of elements. For example, the code in Example 10.14 listens to clicks on all buttons with a class of control directly inside of the section with id of game.

```
window.onload = function() {
    var gameButtons = $$("#game > button.control");
    for (var i = 0; i < gameButtons.length; i++) {
        gameButtons[i].onclick = gameButtonClick;
    }
}
function gameButtonClick() {
    ...
}
```

# Example 10.14 Attaching event handlers with $$

Prototype also offers a select method in the document and every other DOM object. This allows you to perform the equivalent of $$ but target only one part of the page. We don't use select very often because $$ is so versatile and powerful.

# 10.1.6 Prototype and Forms

Prototype includes several useful features for dealing with HTML forms. Since a common JavaScript usage pattern is to get a DOM object for a form control and then examine or set its value, Prototype also includes a variant of $ called $F. The $F function accepts a form control's id string as its parameter and returns the value of that control. For example, for an input text control, $F returns the text typed into that text box. Example 10.15 shows the syntax for the $F function.

```
var name = $("f" + id);
```

# Example 10.15 Syntax template for accessing form control values

$F does not provide any functionality that cannot be achieved through other means such as the $ function and the value property, but it is a concise way to get a form control's value.
# TRY IT YOURSELF

# Creating a User Script

Now that you've learned the basics of Greasemonkey, you can try a more complex—and more useful—example of a user script.

If you spend much time on the Web, you'll find yourself needing to fill out web forms often, and you probably type certain things—such as your name or URL—into forms over and over. The user script create here will let you define macros for use in any text area. When you type a macro keyword (a period followed by a code), and then type another character, the macro keyword will be instantly replaced by the text you've defined. For example, you can define a macro so that every time you type .cu, it will expand into the text "See you later."

# CAUTION

This script has been tested on Greasemonkey 0.9.10 for Firefox. Because browsers and extensions are always changing, it might stop working at some point.

Listing 23.5 shows the text area macro user script.

# LISTING 23.5 The Text Area Macro User Script

```
// ==UserScript==
// @name        TextArea Macro
// @namespace   http://www.thickbook.com/
// @description expands macros in text areas as you type
// @include     *
// ==/UserScript==

// this function handles the macro replacements
function textmacro(e) {
  // define your macros here
  zmacros = [
    [".mm", "Michael Moncur"],
    [".js", "JavaScript"],
    ["cu", "See you later."]
  ];

  if (e.type == window.event) {
    // which textarea are we in?
    thisarea = (e.target) ? e.target : e.srcElement;

    // replace text
    for (i=0; i<zmacros.length; i++) {
      wv = thisarea.value;
      wv = wv.replace(zmacros[i][0],zmacros[i][1]);
      thisarea.value=wv;
    }
  }
}

// install the event handlers
var zTextAreas = document.getElementsByTagName("textarea");
for (var i=0; i<zTextAreas.length; i++) {
  if (zTextAreas[i].addEventListener)
    zTextAreas[i].addEventListener("keydown",textmacro,0);
  else if (zTextAreas[i].attachEvent)
    zTextAreas[i].attachEvent("onkeydown",textmacro);
}
}
```
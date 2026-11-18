Here are the rules that go into an @font-face block:

```
```css
@font-face {
    font-family: 'FontName';
    src: source;
    font-weight: weight;
    font-style: style;
    unicode-range: characters;
}
```
```

The font-family and src properties are required. The font-weight, font-style, and unicode-range are optional.

You need to include a separate @font-face at-rule for every font you include in your site. You'll also have to include a separate at-rule for each variation of the font: regular, thin, thick, italic, black, and so on. The HTML5 Herald will require two imported fonts, so we'll include two @font-face blocks:

```
```css
@font-face {
    ...
}

@font-face {
    ...
}
```
```

The font-family declaration part of the @font-face at-rule declaration is slightly different from the font-family property with which you are already familiar. In this case, we're declaring a name for our font, rather than assigning a font with a given name to an element. The font name can be anything you like—it's only a reference to a font file, so it need not even correspond to the name of the font. Of course, it makes sense to use the font's name, or an abbreviated version of it, to keep your CSS readable and maintainable. Whatever you decide to name your font, it's best to settle on a convention and stick to it for all your fonts. For our two fonts, we'll use camel case:

```
```css
@font-face {
    font-family: 'LeagueGothic';
}
```
```
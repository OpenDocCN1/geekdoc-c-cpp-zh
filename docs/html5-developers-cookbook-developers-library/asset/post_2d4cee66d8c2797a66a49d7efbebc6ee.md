
The previous code would create this:

- 1. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
   1. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
   2. Aliquam tincidunt mauris eu risus.
   3. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
      1. Aliquam tincidunt mauris eu risus.
      2. Vestibulum auctor dapibus neque.
   4. Vestibulum auctor dapibus neque.
- 2. Aliquam tincidunt mauris eu risus.
- 3. Vestibulum auctor dapibus neque.

Using the `type` attribute, you can change the type of numbering you get on the lists, without the need for CSS. You can choose from five types:

- type="1" = 1, 2, 3, 4, 5
- type="a" = a, b, c, d, e
- type="A" = A, B, C, D, E
- type="i" = i, ii, iii, iv, v
- type="I" = I, II, III, IV, V

If you change the `ol` type to any of these, then the bullet points will render as follows:

- 1. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
   a. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
   b. Aliquam tincidunt mauris eu risus.
   c. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
      i. Aliquam tincidunt mauris eu risus.
      ii. Vestibulum auctor dapibus neque.
   d. Vestibulum auctor dapibus neque.
- 2. Aliquam tincidunt mauris eu risus.
- 3. Vestibulum auctor dapibus neque.

Using the different types, in the content you could refer to item 1.b.ii, rather than 1.3.2. Browsers will correctly implement the `type` attribute, but at the time of writing, it causes a validation error.

## The `dl` Element

In HTML4, `dl` was a definition list, which should have contained a term and then a definition, but its own definition and use was never very clear and so was misused or ditched in favor of another element.

In HTML5, it has been repurposed as a description or association list. It is easier to get an understanding of this element by diving into some examples. Listing 2.10 uses dl to create a glossary. We have put the glossary in an aside because we can assume here that it is inside an article, likely about web development.

## Listing 2.10 Creating a Glossary

```html
<aside>
<h2>Glossary</h2>
<dl>
<dt>HTML</dt>
<dd>HTML, which stands for HyperText Markup Language, is the predominant markup language for web pages.</dd>
<dt>PHP</dt>
<dd>PHP: Hypertext Preprocessor is a widely used, general-purpose scripting language that was originally designed for web development to produce dynamic web pages.</dd>
</dl>
</aside>
```

Listing 2.11 uses a dl to mark up movie credits.

## Listing 2.11 Adding Movie Credits

```html
<h1>The Shawshank Redemption</h1>
<dl>
<dt>Director:</dt>
<dd>Frank Darabont</dd>
<dt>Writers:</dt>
<dd>Stephen King (story)</dd>
<dd>Frank Darabont (screenplay)</dd>
<dt>Stars:</dt>
<dd>Tim Robbins</dd>
<dd>Morgan Freeman</dd>
<dd>Bob Gunton</dd>
...
</dl>
```

The previous code uses multiple values (dd) to the one key (dt). It might be argued that each section of credits (director, writers, and so on) could be in a section of its own, as shown here:

```html
<article>
<header>
<h1>The Shawshank Redemption</h1>
<time>1994</time>
</header>
<section>
<h1>Director</h1>
<h2>Frank Darabont</h2>
<p></p>
</section>
<section>
<h1>Writers</h1>
<h2>Stephen King</h2>
<p></p>
<h2>Frank Darabont</h2>
<p></p>
</section>
</article>
```

It really depends on your content and how you want your content to be structured.

> > Tip
> >
> > The dl element has been used in the past to mark up dialogue, but the spec now tells us that using a dl is inappropriate. Originally, in HTML5 there was a dialog element, but that was axed in late 2009. Instead, you should use p elements for this requirement, and if you wanted to style the name of the speaker, you should use either a span or a b. The following is an example:
> >
> > <p><b>John:</b> Can you use HTML5 yet?</p>
> > <p><b> Jane:</b> Yes, you definitely can! </p>

## The small Element

In HTML4, the small element was used to reduce the size of text. However, this was and is a presentational issue, so CSS is used for this purpose. Now, in HTML5, the small element is used for displaying small print, such as copyright information, terms and conditions, or license/legal information:

```html
<p><small>This site is licensed under a <a
   href="http://creativecommons.org/licenses/by-nc/2.0/uk/">Creative Commons
   Attribution-Non-Commercial 2.0</a> share alike license. Feel free to
   change, reuse modify and extend it.</small></p>
```

Because small is inline content, you can embed it within another element if necessary, such as strong, which would give importance to this small print:

```html
<p><strong><small>This content belongs to me! Don't steal it, otherwise
   there will be serious, serious trouble.</small></strong></p>
```

## The b and strong Elements

In HTML 4, the b element was for bold, but that has changed. Now it is purely presentational; it should be used to style a section of text that does not convey any particular importance.

You will often see the first paragraph of a blog entry is styled differently, often in bold text:

```html
<h2>Dark energy and flat Universe exposed by simple method</h2>
<p><b class="lead">Researchers have developed a simple technique that adds
evidence to the theory that the Universe is flat.</b></p>
<p>Moreover, the method – developed by revisiting a 30-year-old idea – confirms
that "dark energy" makes up nearly three-quarters of the
Universe.</p>
```

You would not use a strong element because you do not want to add importance
to the first paragraph: you are just styling it differently. However, you could also use
some CSS (p:first-of-type or h2+p) to style this instead of using b. Listing 2.12
uses b to add color styles to some of the text.

## Listing 2.12 The b Element

```html
<style>
b.red { color: red; }
b.green { color: green; }
b.blue { color: blue; }
</style>
<h1>My favourite colours</h1>
<ol reversed>
<li><b class="red">Red</b></li>
<li><b class="green">Green</b></li>
<li><b class="blue">Blue</b></li>
</ol>
```

The strong element shows text with strong importance, so you now normally use
this to generate the bold effect, and you can nest strong to increase the importance of
the content:

```html
<p><strong>Do not eat my cookies</strong> and <strong><strong>do not drink
my milk</strong></strong></p>
```

## The i and em Elements

The i element, in HTML 4, for styling text in italics. Now, though, it represents
text that is in an alternative voice or mood. The HTML5 specification gives some
examples of its use, which include a dream, a technical term, a thought, or a ship name:

```html
<p>I'm having fish tonight <i>(and then I think I'll have cookies, I haven't had
cookies for ages)</i>.</p>
```

In contrast, the em element represents emphasis that changes the meaning of a
sentence. Depending on what word (or words) should be emphasized, wrap it in the em
element, but moving the em element would cause the sentence to change its meaning:

```html
<p>I thought I was meeting friends at 8pm but my wife says it's <em>9pm</em></p>
<p><em>I thought I was meeting friends at 8pm but my <em>wife</em> says it's
9pm</p>
```

## The abbr Element

The abbr element is not new in HTML5, and it has not been redefined. So, why bother mentioning it? Well, abbr has been merged with acronym. Now, the abbr element represents an abbreviation or an acronym. You can use the title attribute to expand the abbreviation, which normally means a tooltip for the user:

```html
<p><abbr title="HyperText Markup Language">HTML</abbr> is the best thing since sliced web</p>
```

An abbreviation is different from an acronym; NATO is an acronym, while BBC is an abbreviation. In HTML 4, both tags were available, but because of confusion by content authors over which to use, acronym has been scrapped, so now use abbr for both.

## The hr Element

The hr element was used to create a horizontal line in a document. Its definition has been tweaked slightly, so it now represents a break, after a paragraph, such as a scene change in a book. Usually this will be styled to display a line or a fancy graphic between sections. It is not used very often these days because CSS can be used to add space/a graphic/line/decoration at the bottom or top of necessary sections, such as a p, div, article, or section.

## Elements That Are No More

HTML5 has gotten rid of several elements, so say bye-bye to the following elements:

- acronym (use abbr; see earlier)
- applet (use object)
- basefont (use CSS for presentation)
- big (use CSS for presentation)
- center (use CSS for presentation)
- frame (though iframe still exists)
- frameset
- noframes
- font (use CSS for presentation)
- strike (depending on the content, use s or del)
- tt (use CSS for presentation)
- u (use CSS for presentation)

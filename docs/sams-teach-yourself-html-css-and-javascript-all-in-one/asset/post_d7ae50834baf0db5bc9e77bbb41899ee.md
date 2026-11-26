
![](img/dc3540d1870e97001a88e6a215b15714_257_0.png)

FIGURE 11.14 Creating horizontal navigation with some style.

## Summary

This chapter began with examples of how lists and list elements are affected by padding and margin styles. You first learned about the default padding associated with lists and how to control that padding. Next, you learned how to modify padding and margin values and how to place the list item indicator either inside or outside the list item so you could begin to think about how styles and lists can affect your overall site design. Finally, you learned how to leverage lists and list elements to create a pure XHTML and CSS image map, thus reducing the need for slicing up linked images or using the <map/> tag.

After learning to “think outside the (list) box,” if you will, you learned how to use unordered lists to produce horizontal or vertical navigation within your website. By using CSS instead of graphics, you will have more flexibility in both the display and maintenance of your site. Throughout this chapter you learned that with a few entries in your style sheet, you can turn plain underlined text links into areas with borders, background colors, and other text styles. Additionally, you learned how to present nested lists within menus.

## Q&A

Q. There are an awful lot of web pages that talk about the “box model hack” regarding margins and padding, especially around lists and list elements. Are you sure I don’t have to use a hack?

A. At the beginning of this chapter, you learned that the HTML and CSS in this chapter (and others) all look the same in the current versions of the major web browsers. This is the product of several years of web developers having to do code hacks and other tricks before modern browsers began handling things according to CSS specifications rather than their own idiosyncrasies. Additionally, there is a growing movement to rid Internet users of the very old web browsers that necessitated most of these hacks in the first place. So, although I wouldn’t necessarily advise you to design only for the current versions of the major web browsers, I also wouldn’t recommend that you spend a ton of time implementing hacks for the older versions of browsers—which are used by less than 5% of the Internet population. You should continue to write solid code that validates and adheres to design principles, test your pages in a suite of browsers that best reflects your audience, and release your site to the world.

Q. The CSS image map seems like a lot of work. Is the <map/> tag so bad?

A. The <map/> tag isn’t at all bad and is valid in both XHTML and HTML5. The determination of coordinates used in client-side image maps can be difficult, however, especially without graphics software or software intended for the creation of client-side image maps. The CSS version gives you more options for defining and displaying clickable areas, only one of which you’ve seen here.

Q. Can I use graphics in the navigation menus as a custom list indicator?

A. Yes. You can use graphics within the HTML text of the list item or as background images within the <li> element. You can style your navigation elements just as you style any other list element. The only differences between an HTML unordered list and a CSS-based horizontal or vertical navigation list is that you are calling it that, and you are using the unordered list for a specific purpose outside of the body of the text. Along with that, you then style the list to show the user that it is indeed something different—and you can do that with small graphics to accentuate your lists.

Q. Where can I find more examples of what I can do with lists?

A. The last time I checked, typing **CSS navigation** in a search engine returned approximately 44 million results. Here are a few starting places:

- A List Apart's CSS articles at http://www.alistapart.com/topics/code/
- Maxdesign's CSS Listamatic at http://css.maxdesign.com.au/listamatic/
- Vitaly Friedman's CSS Showcase at http://www.alvit.de/css-showcase/

## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. What is the difference between the **inside** and **outside** `list-style-position` values? Which is the default value?
- 2. Does a `list-style` with a value of `none` still produce a structured list, either ordered or unordered?
- 3. When creating list-based navigation, how many levels of nested lists can you use?
- 4. When creating a navigation list of any type, can the four pseudoclasses for the `a` selector have the same values?

## Answers

- 1. The `list-style-position` value of `inside` places the list item indicator inside the block created by the list item. A value of `outside` places the list item indicator outside the block. When `inside`, content wraps beneath the list item indicator. The default value is `outside`.
- 2. Yes. The only difference is that no list item indicator is present before the content within the list item.
- 3. Technically, you can nest your lists as deep as you want to. But from a usability standpoint, there is a limit to the number of levels that you would want to use to nest your lists. Three levels is typically the limit—more than that and you run the risk of creating a poorly organized site or simply giving the user more options than he needs to see at all times.
- 4. Sure, but then you run the risk of users not realizing that your beautiful menus are indeed menus (because no visual display would occur for a mouse action).

## Exercises

- Find an image and try your hand at mapping areas using the technique shown in this chapter. Select an image that has areas where you could use hot spots or clickable areas leading to other web pages on your site or to someone else’s site. Then create the HTML and CSS to define the clickable areas and the URLs to which they should lead.

- Using the techniques shown for a multilevel vertical list, add subnavigation items to the vertical list created at the end of the chapter.

- Look at the numerous examples of CSS-based navigation used in websites and find some tricky-looking actions. Using the View Source function of your web browser, look at the CSS used by these sites and try to implement something similar for yourself.

## CHAPTER 12

### Creating Fixed or Liquid Layouts

So far you've learned a lot about styling web content, from font sizes and colors to images, block elements, lists, and more. But what has yet to be discussed is a high-level overview of page layout. In general, there are two types of layouts—fixed and liquid—but also a layout that is a combination of the two, wherein some elements are fixed while others are liquid.

In this chapter, you'll first learn about the characteristics of these two types of layouts and see a few examples of websites that use them. At the end of the chapter, you will see a basic template that combines elements of both types of layouts. Ultimately, the type of layout you decide is up to you—it's hard to go wrong as long as your site follows HTML and CSS standards.

- WHAT YOU'LL LEARN IN THIS CHAPTER:
  - How fixed layouts work
  - How liquid layouts work
  - How to create a fixed/liquid hybrid layout

A good place for examples of liquid layouts is the WordPress Theme Gallery at http://wordpress.org/extend/themes/. WordPress is a blogging platform that is seeing increasing use as a non-blog site management tool. The theme gallery shows hundreds of examples of both fixed-width and liquid layouts which give you an idea, if not all the code, for what you could create. Even though you are not working with a WordPress blog as part of the exercises in this book, the template gallery is a place where you can see and interact with many variations on designs.

Spend some time looking at the WordPress examples and perhaps the CSS Zen Garden as well at http://www.csszengarden.com/. This will help you get a feel for the types of layouts you like without being swayed one way or the other by the content within the layout.

## TRY IT YOURSELF

### Finding Examples of Layouts You Like


- When possible, use text—not graphical elements—for navigation.

- If you have content several levels deep, use a breadcrumb trail so that users can find their way back home. A breadcrumb trail also provides search engines with more words to index. For example, if you are looking at a recipe for biscuits in the Southern Cooking category of a food-related website, the breadcrumb trail for this particular page might look like this:
  Home > Southern Cooking > Recipes > Biscuits

- Within the content of your page, use headings (<h1>, <h2>, <h3>) appropriately.

In addition to providing rich and useful content for your users, you should follow these tips to increase your site’s prominence in page rankings.

## Summary

This chapter covered some extremely important territory by exploring how to provide hints to search engines (such as Google, Bing, and Yahoo!) so that users can find your pages more easily. You also saw an example of the HTML behind a perfectly reasonable web page rel=no to make it more search engine friendly. Finally, you learned a few more tips to optimize the indexing of your site overall.

Table 28.1 lists the tags and attributes covered in this chapter.

| Tag/Attribute | Function |
|---|---|
| <meta /> | Indicates meta-information about this document (information about the document itself). Most commonly used to add a page description and to designate keywords. Used in the document <head>. |
| Attributes | |
| name="name" | Can be used to specify which type of information about the document is in the content attribute. For example, name="keywords" means that keywords for the page are in content. |
| content="value" | The actual message or value for the information specified in http-equiv or name. For example, if the http-equiv attribute is set to refresh, the content attribute should be set to the number of seconds to wait, followed by a semicolon and the address of the page to load. |

## Q&A

Q. I have lots of pages in my site. Do I need to fill out a separate form for each page at each search site?

A. No. If you submit just your home page (which is presumably linked to all the other pages), the search spiders will crawl through all the links on the page (and all the links on the linked pages, and so on) until they have indexed all the pages on your site.

Q. I submitted a request to be listed with a search engine, but when I search for my page, my page never comes up—not even when I enter my company's unique name. What can I do?

A. Most of the big search engines offer a form you can fill out to instantly check whether a specific address is included in their database. If you find that it isn't included, you can submit another request form. Sometimes it takes days or even weeks for the spiders to get around to indexing your pages after you submit a request.

Q. When I put keywords in a <meta /> tag, do I need to include every possible variation of spelling and capitalization?

A. Don't worry about capitalization; almost all searches are entered in all lowercase letters. Do include any obvious variations or common spelling errors as separate keywords. Although simple in concept, there are more advanced strategies available when it comes to manipulating the <meta /> tag than I've been able to cover in this chapter. Visit http://en.wikipedia.org/wiki/Meta_element for good information on the various attributes of this tag and how to use it.

Q. I've heard that I can use the <meta /> tag to make a page automatically reload itself every few seconds or minutes. Is this true?

A. Yes, but there's no point in doing that unless you have some sort of program or script set up on your web server to provide new information on the page. And if that is the case, the chances are good that you can go about that refresh in a different way using AJAX (see Chapter 24, "AJAX: Remote Scripting," for basic information on AJAX). For usability reasons, the use of <meta /> to refresh content is frowned upon by the W3C and users in general.

## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the "Answers" section that follows.

### Quiz

- 1. If you publish a page about puppy adoption, how could you help make sure that the page can be found by users who enter puppy, dog, and/or adoption at all the major Internet search sites?
- 2. Suppose you decide to paste your keywords hundreds of times in your HTML code, using a white font on a white background, so that your readers cannot see them. How would search engine spiders deal with this?
- 3. Is it better to throw all your content in one directory or to organize it into several directories?

### Answers

- 1. Make sure that puppy, dog, and adoption all occur frequently on your main page (as they probably already do) and title your page something along the lines of Puppy Dog Adoption. While you’re at it, put the following <meta /> tags in the <head> portion of the page.

```
<meta name="description"
content="dog adoption information and services" />
<meta name="keywords"
content="puppy, dog, adoption" />
```

Publish your page online, and then visit the site submission page for each major search engine (listed earlier in the chapter) to fill out the site submission forms.

- 2. Search engine spiders would ignore the duplications and possibly blacklist you from their index and label you as a spammer.

- 3. Definitely organize your content into several directories. This will provide easier maintenance of your content, but will also give you the opportunity to create human-readable URLs with directory structures that make sense. It also creates a navigational breadcrumb trail.

### Exercises

> You’ve reached the end of the book. If you have a site that is ready for the world to see, review the content and structure for the best possible optimizations, and then submit the address to all the major search engines.

This page is intentionally left blank

## INDEX

- **Symbols**
- / (forward slashes), HTML and, 124
- + (plus signs) in JavaScript statements, 73
- ++ operator, 327
- (); semicolons, JavaScript statements, 72, 287

- **Numbers**
- 140 cross-browser color names, 143-144

- **A**
- A Small Orange web hosting provider, 7
- <a> tags (HTML), 170
- anchor locations, linking to, 126-129
- naming, 127
- web pages, identifying locations within, 126
- absolute addresses, web pages and, 124-125
- absolute links, web pages and, 124

- absolute positioning, 213
- display property (CSS), 53
- positioning property, 214-217
- accessibility, JavaScript best practices, 439
- Adaptive Path, AJAX, 480
- addEventListener function, 392
- Adjust Hue/Lightness/Saturation tool (GIMP), 154
- Adobe Photoshop, 148
- AJAX, 71, 479. See also JavaScript
- AJAX Frameworks JavaScript library, 456
- debugging applications, 491-496
- examples of, 481
- frameworks, 482
- libraries, 482
- ajaxRequest function, 486
- ajaxResponse function, 486
- creating, 485-486
- quiz building example, 487-491
- using, 486
- limitations of, 482
- live search forms, creating, 496
- front end, 495
- HTML file example, 493
- HTML forms, 492
- JavaScript front end, 494-495
- PHP back end, 493-494

- quiz building example
- HTML files, 487-488
- JavaScript files, 489-490
- testing, 490-491
- XML files, 488-489
- requests
- awaiting responses, 484
- back end, 480, 493-494
- creating, 483
- front end, 480, 494-495
- interpreting response data, 484
- JavaScript client, 480
- sending, 484
- server-side scripts, 480, 493-495
- XML and, 481
- XMLHttpRequest
- awaiting responses to requests, 484
- creating requests, 483
- interpreting request response data, 484
- opening URL, 483
- sending requests, 484
- alert() function, event handlers and, 295
- alerts (dialog boxes), 417-418

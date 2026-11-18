
That is all there is to say, really. We will not be mourning those elements, and if you are using them now, please stop straightaway!

## BEGINNER RECIPE: Wrapping Links Around Elements

A handy new feature of HTML5 is the ability to group several elements into one link. This gives you a much wider click area, something that you may have in the past used JavaScript or a combination of tags to do the job.

In HTML 4, if you were marking up a news or blog home page, with several articles to link to, you may have previously used something like the code in Listing 2.13 to make each item clickable.

```
Listing 2.13 Wrapping Links in HTML 4

<div class="article">
<h2><a href="article.htm"><img alt="article thumbnail" src="thumb.jpg"
height="100" width="100" /> My article title</a></h2>
<p><a href="article.htm">Pellentesque habitant morbi tristique senectus et
netus et malesuada fames ac turpis egestas.</a></p>
</div>
```

Listing 2.14 shows that in HTML5 you can wrap all of that in one a.

```
Listing 2.14 Wrapping Links with HTML5

<article>
<a href="article.htm">
<h2><img alt="article thumbnail" src="thumb.jpg" height="100" width="100" />
My article title</h2>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames
ac turpis egestas.</p>
</a>
</article>
```

You are able to wrap the article in an a element as well; however, this has been known to cause a couple of browser issues, so we advise against that approach.

## INTERMEDIATE RECIPE: Adding Semantic Information with Microdata

The Microdata specification allows authors to add labels to pieces of content to make it machine-readable. Using the Microdata formatting in theory helps “machines” like Google return more accurate information about pages.

You can treat Microdata as a custom element, so you can use it to label things such as a business, a person, products, or an event. Because there is no book element, you can apply Microdata attributes to your existing elements.

Microdata has five attributes: itemid, itemprop, itemref, itemscope, and itemtype. Listing 2.15 shows a basic example, which describes a person.

### Listing 2.15 Microdata Example

```
<article itemscope itemtype="http://data-vocabulary.org/Person">
 <h1 itemprop="name">Tom Leadbetter</h1>
 <p><span itemprop="address" itemscope itemtype="http://data-vocabulary.org/Address"> live in <span itemprop="country-name">United Kingdom</span>, <span itemprop="locality">Leeds</span></span></p>
 <p>I am a <span itemprop="title">Space Cowboy</span> at <span itemprop="affiliation">Space Cowboy Inc.</span>. I also have a website: <a href="http://www.tomleadbetter.co.uk/" itemprop="url">tomleadbetter.co.uk</a></p>
</article>
```

Listing 2.15 says that you have a person whose name is Tom Leadbetter, who lives in the United Kingdom and is a Space Cowboy working for Space Cowboy Inc.

When itemtype is used on an element, the element becomes a Microdata item. itemprop is a property of this Microdata item, and it describes what the content is. The example has two itemtype attributes: one for the overall piece of content (Person) and another for the address itemtype within.

The itemprop values in the example come from http://data-vocabulary.org, which suggests the names for various data types (events, products, and so on). You can make your own values, but for consistent results you should use standard, recognized names. Google also has examples and suggestions at http://google.com/support/webmasters/bin/answer.py?answer=99170. Using the Google webmaster Rich Snippets Testing Tool, you can check your Microdata to see how Google might render it in a search results page, as shown in Figure 2.6.

Figure 2.6 Google search preview

### About Tom Leadbetter

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_78_0.png)

| Item | Type | Details |
|------|------|---------|
| Item | http://data-vocabulary.org/person | name = Tom Leadbetter<br>address = /item (1)<br>title = Space Cowboy<br>affiliation = Tom's Toybox Inc.<br>url = http://www.tomleadbetter.co.uk/ |
| Item 1 | http://data-vocabulary.org/address | region = Liverpool<br>country-name = UK |

Figure 2.7 Additional information Google knows

In June 2011, http://schema.org was launched, a collaboration of shared schemas from Bing, Google, and Yahoo! Schema.org has several examples and a huge selection of example data. In Listing 2.15, we are linking to http://data-vocabulary.org because this is currently supported in the Rich Snippets Testing Tool, but shortly you will be able to use http://schema.org in your Microdata, and it will likely be the destination for developers looking to learn what markup to use.

**Note**

Microformats and RDFa are two other ways of extending your HTML to describe specific information. There are a bit of politics with these options that we will not go into, but both have their strengths and weaknesses. You can actually combine Microdata with Microformats, and although Microdata is the emerging standard, Microformats is currently more popular.

## INTERMEDIATE RECIPE: Using WAI-ARIA with HTML5

Web Accessibility Initiatives Accessible Rich Internet Applications (WAI-ARIA), also known just as ARIA, is a draft specification (http://www.w3.org/TR/wai-aria) that improves the accessibility of web applications and web pages. ARIA enables developers and content authors to develop rich Internet applications and content that can be recognized and used by assistive technology. More often than not, assistive technology does not know what a widget is and rarely are widgets accessible with a keyboard. Also consider when content is updated with an Ajax call, assistive technology does not know that the content has been updated, and so it cannot inform the user. Although we will not be talking about all the possible solutions that ARIA offers, we will be covering the Landmark Roles section of ARIA and how you can add these new roles to your HTML5 document.

Landmark Roles are regions of the page used as navigational landmarks. There are more than 50 of them listed in the specification (http://w3.org/TR/wai-aria/roles#landmark_roles), but here are the more commonly used landmark roles:

- role="article"
- role="banner"
- role="complementary"
- role="contentinfo"
- role="form"
- role="heading"
- role="main"
- role="navigation"
- role="search"

You can add these to your markup easily like this:

```
<form role="search">
...
</form>
```

This signifies that this particular form (there might be several forms on the page) is used for searching.

Looking through the previous list, you can see that some have obvious pairings with new HTML5 elements, and when you add them to the main page structure from the previous chapter, you get a layout similar to that in Figure 2.8.

Because you are using a logical structure to this markup, along with ARIA roles, one day assistive technology will be able to navigate easily to certain areas of the page content. However, at the moment, there is limited screen reader support not only for HTML5 but also for ARIA elements.

You are encouraged to use skip links at the top of a document, very often hidden with CSS, which allow people to navigate with a screen reader, keyboard, or another assistive technology to quickly “skip” or “jump” to important areas, usually the main navigation or the main content. The code would look similar to this:

```
<ul>
<li><a href="#menu">*Skip to navigation</a></li>
<li><a href="#content">*Skip to content</a></li>
</ul>
```

But with ARIA, the landmarks will be highlighted to a user so they can cycle through the options.
HTML5 validation accepts ARIA roles, and you can use the ARIA roles in HTML 4. They will cause a validation error.

These roles also provide you with a nifty CSS hook that adds to your arsenal of selectors. You may have several headers or footers on a page, but you want to style the main page header and footer differently, and you can target them in CSS like this:

```
/* to style all headers */
header {background: red; border: 5px dotted black;}

/* to style our main header, which likely has the site logo */
header[role=banner] {background: black; border: 5px solid red;}

/* to style all footers */
footer {background: blue; border: 5px dotted green;}

/* to style our site footer, which likely has copyright info */
footer[role=contentinfo] {background: green; border: 5px solid blue;}
```

You do not necessarily have to use CSS this way, but it is a nice option to have.
There is so much more to the WAI-ARIA spec and HTML5 accessibility, so we encourage you to do some further reading at the following sites:

- http://w3.org/TR/wai-aria
- http://html5accessibility.com
- http://pacielogroup.com/blog

## ADVANCED RECIPE: Marking Up an Article Page with Comments

Listing 2.16 has the code needed to create an article page with comments (Figure 2.9). It uses several of the new techniques covered in this chapter.

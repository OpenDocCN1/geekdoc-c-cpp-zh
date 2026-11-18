
</footer>
</body>
</html>

Now that you have the basic layout and the code sorted, you need to check the documents outline. The previous code will give you the following outline:

- 1. Loads of News
  - a. Untitled NAV
- 2. Headline article
  - a. This is our most important article
- 3. Sports news
  - a. Sports headline 1
  - b. Sports headline 2
  - c. Sports headline 3
- 4. Entertainment news
  - a. Entertainment headline 1
  - b. Entertainment headline 2
  - c. Entertainment headline 3
- 5. Nerdy news
  - a. Nerdy headline 1
  - b. Nerdy headline 2
  - c. Nerdy headline 3
- 6. Untitled ASIDE

This looks lovely! footer is not sectioning content, unlike section, article, nav, and aside, so it does not show up in the outline. nav and aside are untitled, but that is fine. You could possibly give the aside a title if you wanted, though does an external product advertisement warrant a heading?

## ADVANCED RECIPE:
Using All the New Elements to Build a Search Results Page

In Listing 1.14 you will put together several new HTML5 elements to create the structure of a search results page (Figure 1.14). Bear in mind that there is no CSS for this recipe, just HTML.

- Web
- Images
- Videos
- Maps

## Search company name

Search Advanced search

- Refine search
- Everything
- News
- More
- The web
- Pages from the UK
- Pages from your area
- Any time
- Latest
- Past 2 days
- More search tools

## Results for "test"

About 1,410,000,000 results (0.21 seconds)

## First result

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. Aenean ultricies mi vitae est. Mauris placerat eleifend leo.
- News
- Shopping
- Images
- Sport
- Business
- Entertainment
- More results from pretendwebsite.com

## Second result

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.
www.pretendwebsite.com - Cached

## Third result

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.
www.pretendwebsite.com - Cached

## Searches related to "Test"

- Another site
- Another site
- Another site
- Another site

- 1
- 2
- 3
- 4
- 5
- 6

Search Advanced search

- Terms and conditions
- Privacy policy

### Figure 1.14 A search results page

### Listing 1.14 Elements Combined to Make a Search Results Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Search</title>
</head>
<body>
<nav>
<ul>
<li><a href="#">Web</a></li>
<li><a href="#">Images</a></li>
<li><a href="#">Videos</a></li>
<li><a href="#">Maps</a></li>
<li>... etc ...</li>
</ul>
</nav>
<header>
<h1>Search company name</h1>
</header>
<form>
<fieldset>
<legend>Search</legend>
<label for="search-input">Search</label>
<input type="search" id="searchinput" name="searchinput" />
<input type="submit" value="Search" />
<a href="#">Advanced search</a>
</fieldset>
</form>
<nav>
<h2>Refine search</h2>
<ul>
<li><a href="#">Everything</a></li>
<li><a href="#">News</a></li>
<li><a href="#">More</a></li>
</ul>
<h3>The web</h3>
<ul>
<li><a href="#">Pages from the UK</a></li>
<li><a href="#">Pages from your area</a></li>
</ul>
</nav>
<nav>
<h3>Any time?</h3>
<ul>
<li><a href="#">Latest</a></li>
<li><a href="#">Past 2 days</a></li>
<li><a href="#">More search tools</a></li>
</ul>
</nav>
<section>
<header>
<h1>Results for "test"</h1>
<p>About 1,410,000,000 results (0.21 seconds)</p>
</header>
<article>
<header>
<h1><a href="#">First result</a></h1>
</header>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite.com - <a href="#">Cached</a></p>
<ul>
<li><a href="#">News</a></li>
<li><a href="#">Shopping</a></li>
<li><a href="#">Images</a></li>
<li><a href="#">Sport</a></li>
<li><a href="#">Business</a></li>
<li><a href="#">Entertainment</a></li>
<li><a href="#">More results from pretendwebsite.com</a></li>
</ul>
</footer>
</article>
<article>
<header>
<h1><a href="#">Second result</a></h1>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite2.com - <a href="#">Cached</a></p>
</footer>
</article>
<article>
<header>
<h1><a href="#">Third result</a></h1>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite3.com - <a href="#">Cached</a></p>
</footer>
</article>
<!-- and so on... -->
<aside>
<nav>
<h2>Searches related to "Test"</h2>
<ul>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<!-- etc -->
</ul>
</nav>
</aside>
</section>
<nav>
<ul>
<li class="currentpage">1</li>
<li><a href="#">2</a></li>
<li><a href="#">3</a></li>
<li><a href="#">4</a></li>
<li><a href="#">5</a></li>
<li><a href="#">6</a></li>
<li><!-- and so on... --></li>
</ul>
</nav>
<form>
<fieldset>
<legend>Search</legend>
<label for="searchinput">Search:</label>
<input type="search" id="searchinput" name="searchinput" />
<input type="submit" />
<a href="#">Advanced search</a>
</fieldset>
</form>
<footer>
<ul>
<li><a href="#">Terms and conditions</a></li>
<li><a href="#">Privacy policy</a></li>
<li><!-- etc --></li>
</ul>
</footer>
</body>
</html>
```

You might have other ideas about which markup to use, which is great; you should think about making beautiful HTML. The results are all within a section that has the heading <h1>Results for "test"</h1>. After that, each result is within its own article, each with a header and footer. The search results could go even further and be split into sections or articles again, depending on their content. There is paging toward the bottom of the code that could be considered to be "major navigation" (remember what the HTML5 specification says), because the paging functionality is crucial to how a user navigates through their search results.

## Summary

In this chapter, you learned about the new elements available in HTML5 that you can use when creating the main structure of a web page. Starting with a new doctype and changes to how you call JavaScript and CSS files, you then used header, hgroup, nav, footer, article, section, and aside to create a page layout. Then, by examining the document outline, you checked that your structure made sense and that you used the correct elements.

## Grouping, Text-Level, and Redefined Semantics

In the previous chapter, you learned about several new HTML5 elements. Those elements enable you to create the main structure of the page. In this chapter, you will learn about more new HTML5 elements (namely, figure, time, details, and mark), as well as some elements that have been redefined (address, s, cite, ol, dl, small, b, strong, i, em, abbr, and hr). You will also look at new block-level links and WAI-ARIA. These elements are known as grouping or text-level elements and deal with the content of the page.

## BEGINNER RECIPE:
Marking Up Figures and Captions with the figure and figcaption Elements

The figure element allows you to wrap an image and give it a description. Previously, you would have had to use a div or something similar and then add the text to the page, and doing this meant there was no link between the image and the caption. But now with figure, you can associate images with a caption, using figcaption.

Also, figure not always have to include an image; it could be sections of code, tabular data, audio, or video. Typically, however, figure would be used for an image; Figure 2.1 shows an example. The code used to create Figure 2.1 is provided in Listing 2.1.

```
Listing 2.1 Image with Caption
<figure>
  <img alt="Bar chart" src="analytics.gif" />
  <figcaption>
    Website analytics for October 2010
  </figcaption>
</figure>
```

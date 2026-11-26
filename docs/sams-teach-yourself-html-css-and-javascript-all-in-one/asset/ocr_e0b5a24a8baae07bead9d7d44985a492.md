+   - A very descriptive alt attribute was added to the first `<img />` tag. Not all search engines read and index alt text, but some do.
+   - The quotation marks around technical terms (such as “fractal” and “iterated”) were removed because some search engines consider “fractal” to be a different word than fractal. The quotation marks were replaced with the character entity `&quot;`, which search robots simply disregard. This is also a good idea because XHTML urges web developers to use the `&quot;` entity instead of quotation marks anyway.
+   - The keyword `fractal` was added twice to the text in the order-form box.

It is impossible to quantify how much more frequently users searching for information on fractals and chaos were able to find the page shown in Listing 28.2 versus the page shown in Listing 28.1, but it’s a sure bet that the changes could only improve the page’s visibility to search engines. As is often the case, the improvements made for the benefit of the search spiders probably made the page’s subject easier for humans to recognize and understand as well. This makes optimizing a page for search engines a win-win effort!

# LISTING 28.2. An Improvement on the Page in LISTING 28.1

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Fractal Central: A Guide to Fractals, Chaos, and Complexity</title>
<meta name="description" content="A comprehensive guide to fractal geometry, chaos science and complexity theory." />
<meta name="keywords" content="fractal,fractals,chaos science,chaos theory,content=fractal,fractals,chaos complexity theory" />
</head>

<body>
<div style="text-align:center">
<img src="fractalaccent.gif" alt=" Fractal Central: A Guide to Fractals, Chaos, and Complexity " />
</div>
<div style="width:133px; float:left; padding:6px;
text-align:center; border-width:4px;
border-style:ridge">
Discover the latest fractal software, books and more at the <span style="font-weight:bold">Fractal Central</span> online store </p>
```
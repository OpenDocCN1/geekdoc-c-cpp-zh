11. This does not count text nodes between adjacent elements; this would add nine more nodes but would not change the number of recursive calls to the function.

12. For more on regularization and normalization in TEI, see https://tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#COEDREG.

13. As a reminder, we’re not covering regular expressions in detail in this book, but see the aforementioned reference work on the subject: Friedl, Mastering Regular Expressions.

# Chapter 9

+   1. See www.w3.org/TR/XQuery-update-10.
+   2. See www.w3.org/TR/XQuery-update-30.
+   3. See chapter five if you need a refresher about node identity and making node comparisons.
+   4. See www.w3.org/TR/XQuery-update-30/#id-transform-with. As noted above, XQuery Update Facility 3.0 did not become a recommendation, and not every XQuery processor implements it.
+   5. In BaseX, for instance, you must enter the command set WRITEBACK true for your changes to be committed back to your input file.
+   6. See the full list of these conditions at www.w3.org/TR/xquery-update-10/#id-errors.
+   7. Adapted from the Folger Digital Texts edition at www.folgerdigitaltexts.org. The normal citation is not given because the point of the exercise is to find and add the proper line numbers.

# Chapter 10

+   1. For the full specification, see www.w3.org/TR/XPath-full-text-30. Of the processors we recommend for use with this book, only BaseX implements the Full Text specification. eXist has its own implementation-specific full text search facility, which is discussed in the book’s companion website. Saxon has no full text search capabilities. That said, all three implementations provide excellent support for the string search and pattern-matching capabilities discussed in the first few sections below.
+   2. See www.w3.org/TR/xpath-functions-31/#string-match.
+   3. For an example of a “naïve” approach to splitting a paragraph into sentences, see Joseph Wicentowski, “One Paragraph, Many Sentences,” joewiz.org, June 29, 2013, https://joewiz.org/2013/06/29/one-paragraph-many-sentences/, and the resulting XQuery code: https://gist.github.com/joewiz/5889711. For an example of “highlighting” matches of a regular expressions pattern, see Joseph Wicentowski, “XQuery’s Missing Third Function,” https://joewiz.org, July 6, 2013, https://joewiz
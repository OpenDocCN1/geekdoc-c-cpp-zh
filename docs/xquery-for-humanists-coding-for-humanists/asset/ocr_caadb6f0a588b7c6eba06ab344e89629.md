+   1. What do we mean by “substring searching”? What functions are available for searching substrings? What are the limitations of substring searches as a method of searching text?

+   2. What are “regular expressions”? What functions are available for searching with regular expressions? What are the strengths and limitations of regular expressions as a method of searching text?

+   3. What are the unique abilities of XQuery Full Text Facility? How is a contains text expression similar to and different from the fn:contains() function?

+   4. Describe each of these features of XQuery Full Text: any-all options, cardinality selection, positional filters (including logical full-text operators), and ordered, anchoring, distance, scope, and window selection filters; and match options (case, diacritics, wildcard, stemming, and stop words).

+   5. Which of these facilities would be useful in your own research?

Try these exercises to expand your grasp of the material:

+   1. Take a text from your own research and compare the results when using substring matching, regular expressions, and full-text search—using simple contains text expressions, “Any-All” options, cardinality selections, positional filters, and match options.

+   2. Create a mockup of a “basic search” tool for a document or collection related to your research, in which the hypothetical user (or you your colleague) is able to enter a query into a search box. Creating a web-based form for this is certainly beyond the scope of this chapter, but you can simulate such a tool by pretending that the user’s input finds its way to a let clause like this: let $q := “Taipei”. Create a brief summary of the number of search results, such as, “Found 7 results for your search for “Taipei” , and a listing of the hits sorted by score. For extra credit, display the score for each hit along with its summary.

+   3. Building on this basic search tool, create a mockup of an “advanced search” tool that allows the user to change the “Any-All” options or match options. Again, use variables to represent the levers that a user might actually change. For example, let $case-sensitive := true().
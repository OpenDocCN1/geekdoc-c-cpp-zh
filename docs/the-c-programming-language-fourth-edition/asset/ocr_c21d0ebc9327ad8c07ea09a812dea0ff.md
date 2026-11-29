map<id,facet*> will be optimized to provide array-like fast access. The facets of a locale are accessed by using the use_facet<Facet>(loc) notation; see §39.3.1.

ptg10564057

The standard library provides a rich set of facets. To help the programmer manipulate facets in logical groups, the standard facets are grouped into categories, such as numeric and collate (§39.4): facet Categories (§iso.22.3.1)

+   collate
+   E.g., collate; §39.4.1

+   ctype
+   E.g., ctype; §39.4.5

+   numeric
+   E.g., num_put, num_get, numpunct; §39.4.2

+   monetary
+   money_put, money_get, moneypunct; §39.4.3

+   time
+   E.g., time_put, time_get; §39.4.4

+   messages
+   messages; §39.4.7

+   all
+   collate | ctype | monetary | numeric | time | messages
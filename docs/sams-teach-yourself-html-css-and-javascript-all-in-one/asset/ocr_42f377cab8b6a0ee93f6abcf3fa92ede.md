+   - When possible, use text—not graphical elements—for navigation.
+   - If you have content several levels deep, use a breadcrumb trail so that users can find their way back home. A breadcrumb trail also provides search engines with more words to index. For example, if you are looking at a recipe for biscuits in the Southern Cooking category of a food-related website, the breadcrumb trail for this particular page might look like this:
+     Home > Southern Cooking > Recipes > Biscuits
+   - Within the content of your page, use headings (<h1>, <h2>, <h3>) appropriately.

In addition to providing rich and useful content for your users, you should follow these tips to increase your site’s prominence in page rankings.

# Summary

This chapter covered some extremely important territory by exploring how to provide hints to search engines (such as Google, Bing, and Yahoo!) so that users can find your pages more easily. You also saw an example of the HTML behind a perfectly reasonable web page redo to make it more search engine friendly. Finally, you learned a few more tips to optimize the indexing of your site overall.

Table 28.1 lists the tags and attributes covered in this chapter.

| Tag/Attribute | Function |
|---|---|
| `<meta />` | Indicates meta-information about this document (information about the document itself). Most commonly used to add a page description and to designate keywords. Used in the document `<head>`. |
| **Attributes** | |
| `name="name"` | Can be used to specify which type of information about the document is in the content attribute. For example, `name="keywords"` means that keywords for the page are in content. |
| `content="value"` | The actual message or value for the information specified in `http-equiv` or `name`. For example, if the `http-equiv` attribute is set to refresh, the content attribute should be set to the number of seconds to wait, followed by a semicolon and the address of the page to load. |
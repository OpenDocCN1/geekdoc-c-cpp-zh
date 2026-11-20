Returns: The current URL
Return type: string

+   • uri_string()

Returns: An URI string
Return type: string

This method returns the URI segments of any page that contains it.

# Example:

http://some-site.com/blog/comments/123

+   • index_page()

Returns: "index_page" value
Return type: mixed

Returns the index page for your site, as defined in your config file

# Example:

```
echo index_page();
```

+   • anchor($uri = '', $title = '', $attributes = '')

# Parameters:

+   • Suri (string): URI string

+   • Stitle (string): Anchor title

+   • $attributes (mixed): HTML attributes
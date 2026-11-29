# Missed again!

# 39.4.7.1 Using Messages from Other facets

In addition to being a repository for locale-dependent strings used to communicate with users, messages can be used to hold strings for other facets. For example, the Season_io facet (§39.3.2) could have been written like this:

# Section 39.4.7.1

# Using Messages from Other facets

1153

```
class Season_io : public locale::facet {
const messages<char>& m;
// message directory
messages_base::catalog cat;
// message catalog
public:
class Missing_messages {};
Season_io(size_t i = 0)
: locale::facet(i),
m(use_facet<Season_messages>(locale())),
cat(m.open(message_directory y,locale()))
{
```
# ## 9.2.5 Transform With

There's something a little awkward about transform expressions, isn't there? In particular, the requirement to explicitly make a copy of a node before modifying and returning it can be a bit laborious. If you share this opinion, then you'll like the new transform with expression introduced in XQuery Update Facility 3.0.* The transform with expression allows you to abbreviate the copy/modify/return expressions while achieving the same results.

How does it work? Let's illustrate by walking through the four transform expressions: insert, delete, replace, and rename. Just to keep things lively, we'll switch example documents. Here's an XML document, modeled on a TEI person, representing the theological scholar Alcuin of York.

```
```xml
<person xml:id="alcuin_of_york">
  <persName>Alcuin of York</persName>
  <residence>
    <placeName>
      <place>Northumbria</place>
    </placeName>
  </residence>
  <birth when="0735">c. 735</birth>
  <death when="0804-05-19"/>
</person>
```
```

Let's go ahead now and insert an attribute into the person element, indicating that Alcuin was a man. Since TEI supports encoding a person's sex via the sex attribute, we need to insert a new sex attribute into the <person> element.

```
```xquery
xquery version "3.1";

let $person :=
<person xml:id="alcuin_of_york">
  <persName>Alcuin of York</persName>
  <residence>
    <placeName>
```
```
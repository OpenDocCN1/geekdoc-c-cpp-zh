The DocBook style sheets provide a set of parameters that make it easy to remove numbering and labels for chapters, appendices, sections, and parts. To do this, set the value of the following parameters to 0: chapter.autolabel, appendix.autolabel, section.autolabel, and part.autolabel.

The style sheets do not have parameters to turn off labels and numbering for tables, figures, examples, and glossaries. To do this, you need to add a simple, one-line stylesheet customization. Here is the line:

```
<xsl:template match="table|figure|example|glossary" mode="label.markup"
```

You also need to turn off numbers and labels in the generated text for cross-references. Example E.1 contains a DocBook style sheet customization that modifies the generated text parameters to remove labels and numbers from cross-references.

# Example E.1 – Remove numbering from cross-references generated from DocBook

```
<!-- Remove labels and numbers from xrefs -->
<xsl:param name="local.l10n.xml" select="document('')"/>
<l:118n xmlns:l="http://docbook.sourceforge.net/xmlns/l10n/1.0">
<l:110n language="en">
<l:context name="title">
<l:template name="table" text="§t Table"/>
<l:template name="figure" text="Figure - §t"/>
<l:template name="example" text="Example - §t"/>
</l:context>
<l:context name="xref-number-and-title">
<l:template name="table" text="the &#8220;§t§#8221; table"/>
<l:template name="figure" text="the &#8220;§t§#8221; figure"/>
<l:template name="example" text="the &#8220;§t§#8221; example"
<l:template name="section" text="&#8220;§t§#8221;"/>
<l:template name="appendix" text="&#8220;§t§#8221;"/>
<l:template name="chapter" text="&#8220;§t§#8221;"/>
</l:context>
</l:110n>
</l:118n>
```

If you set these parameters as recommended and use the script shown in Example 6.3 to convert the HTML ToC created by DocBook into a Flare TOC, you should be able to use the resulting TOC as is.

# E.5. CSS parameters

As discussed in Chapter 4, the best practice for handling CSS with Flare is to remove CSS directives from the <head> tag of your HTML files (both links to CSS files and CSS style blocks) and remove all inline CSS directives.

You can direct the DocBook style sheets to do this by setting the following parameter
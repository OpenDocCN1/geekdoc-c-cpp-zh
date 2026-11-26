# ## Q&A

**Q.** Can I use the `media` attribute of the `<link />` tag to create a style sheet specifically for viewing a web page on a handheld device?

**A.** Yes. By setting the `media` attribute of the `<link />` tag to `handheld`, you specifically target handheld devices with a style sheet. You will likely see all mobile websites eventually shift toward this approach to serve mobile pages, as opposed to using specialized markup languages such as WML (Wireless Markup Language).

**Q.** Do I still need to provide printer icons on my pages so that they can be printed?

**A.** No. The linked style sheet technique you learned about in this chapter allows you to support print-friendly web pages without any special links on the page. However, if you want to enable the user to view a printer-friendly version of a page in a browser, you can link to another version of the page that uses the print-specific style sheet as its main (browser) style sheet. Or you can provide some “fine print” on the page that instructs the user to use the browser’s Print Preview feature to view the print-friendly version of the page.

# ## Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

# ## Quiz

+   1. Does having a button to a print-friendly page mean the page is actually print-friendly?

+   2. What happens to an external style sheet that is linked to a page without any `media` attribute specified?

+   3. How would you link a style sheet named `freestyles.css` to a page so that it applies only when the page is viewed on a television?
# Create a second master page

+   11. Create a second master page named CheckOut.Master. The content for this page should be the same as the Site.Master content, but without the aside and nav elements and without the h1 element in the main element. Also, the placeholder should be deleted from the footer and the Label control should display “Check Out Page”. The easiest way to create this content is to copy it from the Site.Master page and then delete the content that isn’t needed.

+   12. Switch the Checkout page to the new master page. Then, delete the Content control for the placeholder for the footer since it’s been deleted from the master. Now, display this page in your browser to see how it looks.

# Use another public property

+   13. Change the class that’s used by the form in the Site.Master page to form-vertical. Then, display the Order and CheckOut pages to see that the formatting doesn’t look as good as it did with horizontal formatting.

+   14. Add a statement to the Page_Load event handler for the Order page that sets the public FormClass property that’s declared by the master page to form-horizontal each time the page is loaded. Do the same for the Cart page. Then, test these pages again to see that they look the way they did before.

+   15. When you’re through experimenting, close the application.
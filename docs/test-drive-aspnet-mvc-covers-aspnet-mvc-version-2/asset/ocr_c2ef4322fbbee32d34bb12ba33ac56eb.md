# Chapter 6

# Enhancing Views with HTML Helpers and Master Pages

Building a successful web application requires excellent design and usability, not just killer functionality. Take Facebook, for example. When Facebook first came out, it had pretty much the same functionality as MySpace, but it was cleaner and more usable. Facebook’s design focused on a simple three-column layout, while MySpace’s had multiple tiles that allowed users to put whatever HTML markup on their home pages that they wanted. Facebook gained popularity in part because MySpace’s design was less usable.¹ Therefore, let’s not neglect design: in this chapter, we’ll work on making our sample application look good.

So far, we’ve used HTML helpers to render, create, and edit model data using common tags such as textboxes and drop-downs. GetOrganized currently leaves a lot to be desired in terms of style. In this chapter, we’ll work on improving the look of the site with Cascading Style Sheets (CSS) and the implementation of master pages. We’ll also work on building our own HTML helper to move presentation logic out of the view and into a testable class. This will feed into how to validate user inputs and display friendly, informative validation messages. Finally, we’ll discuss advanced view helpers, which is the MVC analog of traditional ASP.NET web controls. All of these will make GetOrganized a more user-friendly application.

To start off, we’ll work on learning a new HTML helper method to render radio buttons (Figure 6.1, on the following page).
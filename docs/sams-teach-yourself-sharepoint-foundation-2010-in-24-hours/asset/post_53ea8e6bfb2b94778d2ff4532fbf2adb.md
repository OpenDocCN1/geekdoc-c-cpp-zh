
Now we have enough material to enable us to give an understandable explanation of the differences between a List Type and a List. (The List View Web Part follows.)

- ▶ List Types are what you saw in Figure 6-2. A List Type is a definition of a kind of List. Earlier in the book, we used the List Type “Document Library” to create a Library called “OurDocumentLibrary.” Microsoft, as part of the installation routine, used the List Type “Document Library” to create a Library called “Shared Documents.” Microsoft also in the installation routine used the List Type “Calendar” to create a List called “Calendar.”

- ▶ A List is created using a List Type. Several Lists with different names can be created from the same List Type. Content is added to a List. Each List is a separate entity. If content is added to a List, that content is only in that one List and not in any other List created from the same List Type (unless also added specifically there).

If you dislike the order of items in Quick Launch, you can change it by selecting Search Actions > Site Settings > Quick Launch.

I hope that clears up the difference between a List Type and a List. Microsoft did us no favors by sometimes (Calendar, Tasks) creating as part of the installation Lists with the same names as the List Types they were built from and sometimes (Shared Documents, Team Discussion) creating Libraries/Lists with different names to the List Types they were built on.

## The Difference Between a List and a List View Web Part

If you were watching carefully earlier, you might have spotted one example of a List View Web Part.

A List View Web Part is a representation in web part form of a List or Library.

When we added a file to the Shared Documents Library, we first saw the List containing the file (see Figure 6.5). We then went back to the default site page (see Figure 6.6) and saw the Shared Document (main) section of the default site page also showed the same file. This is because what is visible in the main section of the default site page is the same list in a different form. It is officially called a List View Web Part.

For now, let’s just say that a web part is a function that can be added to a page like the default site page.

Now that we’ve got that straight, let’s create our own simple List View Web Part. We already added an entry to the List called “Calendar” (see Figure 6.4), so let’s create a List View Web Part from that List using the following steps:

- 1. (At Team Site) Click the Edit icon (to the right of the Navigate Up icon), as shown in Figure 6.8.

![](img/8848800c444aaa5bf129d069a35c3822_98_0.png)

FIGURE 6.8 Editing the default page text

By the Way In WSS 3.0, this was less pretty but required far fewer actions to add a List View Web Part. (Is this progress?)

Here for the first time you can see that the 2010 SharePoint products have acquired the same look as Office 2007. (It was there in some other screenshots but hardly noticeable).

This particular set of editing tools that focuses on texts and fonts isn’t what we need this time.

- 2. Click Insert in the top menu line under the Editing Tools heading (see Figure 6.9).

- 3. Click Web Part (see Figure 6.10).

- 4. Click Calendar and OK (see Figure 6.11 in a couple of pages).

As you can see, if you scroll down the page, the Calendar has been added to the main section of the default page just above the “Welcome to the Site” section. We won’t

![](img/8848800c444aaa5bf129d069a35c3822_99_0.png)

FIGURE 6.9 Editing the default page insert

![](img/8848800c444aaa5bf129d069a35c3822_99_1.png)

FIGURE 6.10 Editing the default page—Web Parts

change that location but note that having the whole calendar there takes up a great deal of space.

The following steps show what to do to convert this into a Summary View that will only show appointments (in this case, one):

- 1. Click the downward-facing arrow at the end of the line containing the Calendar heading. This arrow is visible if the mouse is hovering above the line following the calendar text.

- 2. Select Edit Web Part.

FIGURE 6.11 The Calendar has been added to the central section.

![](img/8848800c444aaa5bf129d069a35c3822_100_0.png)

- 3. Move to the right of the screen (see Figure 6.12).

FIGURE 6.12 Modify the Calendar Web Part

![](img/8848800c444aaa5bf129d069a35c3822_100_1.png)

- 4. Change the Current View to Summary View.

- 5. Change Toolbar Type to No Toolbar.

- 6. Click OK (see Figure 6.13).

As you can see in Figure 6.13, the entry we made in the Calendar List is visible in this Calendar List View Web Part (LVWP). That's because this Calendar LVWP was based on the Calendar List, and the View of the List we chose to display did not exclude this particular calendar item. (Views are discussed further later in this hour.)

Finally, we need to save the changes we've made under Edit. There are two alternatives (see steps 7 and 8).

FIGURE 6.13 The Calendar Summary View

![](img/8848800c444aaa5bf129d069a35c3822_101_0.png)

- 7. Save using the diskette icon, which is in the location where the Edit icon previously was.

OR

- 8. Leave Editing (such as via clicking All Site Content in the left-hand-column). Then you will be asked if you want to save your changes.

When you have a screen that looks like Figure 6.13, try clicking some of its sections (Calendar, Shared Documents, and the Image). You can see the menu bar options change accordingly. Figure 6.14, for instance, is part of the menu bar when the image is clicked.

If for some reason you decide you don't want to make changes, following step 8, you can choose No to take you back to the state before the Edit.

FIGURE 6.14 An extended Menu Bar after a single click on the image

![](img/8848800c444aaa5bf129d069a35c3822_102_0.png)

## Summary

The main part of this hour has been learning about the differences among a List Type, a list, and a List View Web Part. These differences are summarized in the following bullets:

- - A List Type is ready-made code supplied with the product that contains certain functions. When you (or the installation routine) create a List, you decide which List Type you are going to use to provide the functionality of that List.
- - The List is the sole one of List Type, List, and List View Web Part that contains data.
- - A List View Web Part is only a representation of a list. Depending on the View chosen for it, it contains all the data from the list or only some of the data of the List.

Views will be covered properly in Hour 8, “Creating and Using Views and Folders.” Here we have just glanced at them.

> **Did you Know?**
> 
> There are two different kinds of List View Web Parts in SPF 2010. The second kind called “XSLT List View Web Parts” or “XLV” will be discussed later. The preceding description (no own content) applies to both kinds of LVWP

## Q&A

**Q.** I lost count of the number of times we did things with Calendars. Why were there so many different things that were Calendars, or were they all the same thing?

**A.** In the present site, there are four things called Calendar.

- 1. There's a Calendar List Type (*code that provides Calendar functionality*).
- 2. There's a Link in the Quick Launch section (*a Link that goes to a List called Calendar that the installation routine created using the Calendar List Type*).
- 3. There's a List called Calendar (*created by the installation routine using the Calendar List Type*).
- 4. There's a List View Web Part called Calendar (*created using the List called Calendar to provide its content*).

**Q.** Are there any differences between the default page of the main site and the default pages of the subsites we created using the default Meeting Workspace template?

**A.** Yes, the default site created by the installation package uses the Team Site template. This— in the 2010 products—creates a default page that uses the Wiki page type. The default page created by the Meeting Workspace uses the Web Part Page type.

The Wiki page type is more powerful but more difficult to use. In this hour, the Summary View of the calendar would have been better located below the Welcome text, but explaining how to do this is beyond the scope of this hour. As we see later, adding and positioning a calendar to a page of the Web Part type is much more straight-forward.

## Workshop

## Quiz

- 1. What is the main difference between a Library and any other kind of List?
- 2. Is Shared Documents the only Document Library that is shareable?

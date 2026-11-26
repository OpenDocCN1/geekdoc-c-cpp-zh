
Q. I want to connect my private website using SPF 2010 to the Internet. Can I just do it?

A. No. Connecting to the Internet involves licensing costs. These costs could drive you to using a commercial web host for your site. If you run SPF 2010, an Internet connection license for the server costs a few thousand dollars. This is on top of the normal licensing requirement for the operating system used on the server (and database licensing costs if a full SQL Server product is used).

## Workshop

## Quiz

- 1. What are the two main groupings of site templates?
- 2. How does the Site Settings page change after a subsite has been created?
- 3. Can we create our own company look and duplicate it?

## Answers

- 1. Collaboration and Meetings.
- 2. There are more options in the Site Collection Administration Column after subsites have been created.
- 3. Yes. One way is to make changes to an existing site, save the result as a template, and then use that newly created template when creating all future sites.

This page intentionally left blank

## HOUR 6

## Using Libraries and Lists

### What You'll Learn in This Hour

- Main areas of the default site page
- Differentiating among a List Type, a List, and a List View Web Part

There is often great confusion even among people who have been using SharePoint sites for a long time as to what the difference is among a List Type, a List, and a List View Web Part. Because of the confusion, this hour, in addition to looking at the basic elements of a site, spends a lot of time looking at the differences among these three kinds of List-related elements of an SPF 2010 site.

### Understanding the Basic Site Elements

To understand the concept of lists and libraries, the first section of this hour focuses on the links to list and libraries in the standard website.

The version of the default site you can see now (Figure 6.1) includes the two subsites that you created. These are neatly placed horizontally next to the original Home. If you click BookSite1, this section of the page vanishes, and you need (as you have previously seen) to click the Navigate Up icon to go back to Team Site.

The section vertically below the word Home is the Quick Launch section.

The Quick Launch section created for the default site consists of three main sections (Documents, List, and Discussions) and within them links to one or more other features. These other features with the exception of the first (Site Pages) are all different kinds of Lists.

If you now go to Site Actions > More Options, you see a list of things that can be created, as shown in Figure 6.2. Most of these (apart from the Pages and Sites) are Lists, too.

**FIGURE 6.1** Looking more closely at the default page

![](img/8848800c444aaa5bf129d069a35c3822_92_0.png)

**FIGURE 6.2** List types that you can create

![](img/8848800c444aaa5bf129d069a35c3822_92_1.png)

This, as stated in the figure caption, is a list of List Types that can be created.

You should especially note here the following: Document Library, Calendar, Tasks, and Discussion Board, because we’ll come back to them after first learning the difference between a List and a Library.

> **Did you Know?**
> 
> This is the look you get if you haven’t installed Silverlight. It’s a clean, practical look (if inexpensive) that is suitable for work done by an Administrator on a server. I therefore don’t recommend that you follow the “Improve the Creation Experience” suggestion and install Silverlight (on your server).

### Differentiating Between a List and a Library

A List is the basic way in which information is stored in a SPF 2010 site.

All the items in Figure 6.2 when accessed generate a List. Columns 2 through 4 are only there to split up the kinds of Lists that are created into logical groups.

But Column 1 is a separate column because all the items listed are for a special kind of List known as a Library.

The main difference between a Library and a List is that an item in a Library must contain a file.

- The main function of a Library is to store files and the accompanying metadata to those files.
- The main function of a List is to store data

The other main difference is that because document libraries always contain a file, it's possible to have versioning of files.

> People new to SharePoint have problems differentiating among a List Type, a List, and a List View Web Part, so don't skip the next section. It will save you a lot of time later!

> You probably already have Silverlight installed on your client machine. In Hour 16, “Using Outlook 2010 with SPF 2010,” Figure 16.16 is a screenshot of what you see in your browser when accessing this same screen from a client system with Silverlight installed. (If you don’t want to hunt for Figure 16.16, it has large icons rather than text, and the columns here are links that appear in the left column in Figure 16.16.)

### Differentiating Among a List Type, List, and List View Web Part

- 1. Look again at Figure 6.1 and click Calendar (see Figure 6.3).
- 2. Now make an entry in the Calendar—say for about 2 weeks from now.

> From now on I’ll use the term “List” for a List that isn’t a Library, “Library” for a type of Library, and “all kinds of Lists” when I mean either a List (that isn’t a Library) or a Library.

**FIGURE 6.3** The Calendar is included in the basic installation.

![](img/8848800c444aaa5bf129d069a35c3822_94_0.png)

**By the Way**

You can add links to one or more files as part of the metadata of Lists. This, while possible, is rare, and the links to the files typically are much less important than the data in the List.

**Did you Know?**

Don't get too enthused by the idea of using SPF 2010 as a Version Control system. That's not what Versioning is for. Versioning (of major and minor versions) is fine for working on a company document and keeping track of amendments to it, but it is not suited for source code.

- 3. Double-click a specific day (see Figure 6.4).

**FIGURE 6.4** My Test Calendar

![](img/8848800c444aaa5bf129d069a35c3822_94_1.png)

- 4. Fill in the New Item form, as shown in Figure 6.4.

- 5. Click Save. The screen now shows a new version of Figure 6.3; this time there is an entry on the 15th of December, 2009 (in my case).

- 6. Go Back to the default page via the Navigation Up icon and Team Site. No change to that page is visible.

> We've done this before in Hour 5, "Planning a Site's Structure," so I won't repeat the screenshots. Look at Figure 5.8, which matches step 3.

Next we'll do a similar action with the entry for Shared Documents. Because this is a Library, we'll add a file to Shared Documents. The following steps are the way to do that:

- 1. Click Shared Documents.
- 2. Click Add a Document.
- 3. Browse for a .txt file and upload it to the site.

We now have a library called Shared Documents that includes a single Text file called weeklyblog.txt (see Figure 6.5).

![](img/8848800c444aaa5bf129d069a35c3822_95_0.png)

**FIGURE 6.5** A list of the files in Shared Documents

Now return to the Team page. Figure 6.6 shows that the section of the main part of the page (the heading "Shared Documents") now includes a file called weeklyblog.

So far we have used a Library called "Shared Documents" and a Calendar called "Calendar," both of which were created by us by the installation routine.

We can also create our own. Let's create our own Library called "OurDocumentLibrary." We can do this using Site Settings > More Options (see Figure 6.2).

- 1. (At Team Site) Click Site Actions > More Options.

**FIGURE 6.6** A home page

![](img/8848800c444aaa5bf129d069a35c3822_96_0.png)

- 2. Click Document Library, as shown in Figure 6.7.

**FIGURE 6.7** Creating a new Document Library

![](img/8848800c444aaa5bf129d069a35c3822_96_1.png)

- 3. Click Create.
- 4. Go back to the Team Site (Navigate Up icon again).

The default page now has an additional entry in the Quick Launch section—at the end despite the name.

> **By the Way**
> 
> Did you notice the text in the description? Despite its name, the already existing document library called “Shared Documents” is not the only document library where documents can be shared. That name has confused users from earlier versions of SharePoint, but it remains.

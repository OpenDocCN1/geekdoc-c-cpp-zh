
content types are concerned, so it is still the best way to gain in-depth knowledge of content types and through that to utilize them correctly and fully.

The book is Using Content Types in SharePoint 2007, and the Amazon U.S. URL for it is http://www.amazon.com/exec/obidos/ASIN/1584506695/homef. Make sure you check to see if there isn't an equally named SharePoint 2010 book out before buying it! An interesting thing about this book is that its main focus after the initial hours is on using content types as a way of redesigning your site through the added functionality provided by content types. Another aspect of redesigning sites is covered in the next section here.

## Branding Your Site

One of the problems with using a SharePoint site just as it comes out of the box is that it always looks like a SharePoint site (and thus like thousands of other sites) in its basic appearance. Doing simple things such as changing the theme used by the site does little to disguise that fact.

Many Internet sites from lots of companies look nothing like SharePoint sites but did start out as SharePoint sites. However, the look of the site was then drastically changed with a branding process. This is often done using SharePoint Designer 2010. Even though this book has three hours about using SharePoint Designer 2010, I kept well away from using that product to change the look of the site, concentrating instead on using SPD 2010 to create workflows and to add content to a site.

One of the reasons that was amending the look of a site can have consequences far beyond what a casual user of SPD 2010 might be aware of. Making certain changes to a master page, for instance, could mean that inheritance (where that master page is used as a basis for other sites for instance) can vanish, whereas other changes will mean that those sites that inherit the master page look will also automatically be affected by the change.

In other words, it was for me a question of either spending several hours on making sure that I provided enough information to make sure that nothing went disastrously wrong for you or writing this section in this hour.

To make sure that you make no terrible errors when changing the look of your sites, look for a specialist SharePoint Designer 2010 book. There are several, so look for one at the level at which you want to work. If however you want to create a site that looks nothing like a SharePoint site, go for the one specialist book, Professional SharePoint 2010 Branding and User Interface Design, available at http://www.amazon.com/exec/obidos/tg/detail/-/0470584645/homef.

The majority of the writers of that 2010 volume were also involved in an equivalent 2007 book that was very good in parts but was only really good for dipping into because it lacked a really sensible chapter order. Despite continuing to have several authors, it seems from what I have been told that lessons have been learned from comments (including mine!) on that previous book, and so the 2010 version builds up knowledge in a much more ordered fashion with hours about the basics, making basic changes, making more advanced changes, and so on and thus more than justifies a recommendation here. The book covers changes to a site using the browser, but most of it is about using SPD 2010 to brand sites.

If the 2010 book isn't released when you are reading this hour, the 2007 version will still be available at http://www.amazon.com/exec/obidos/ASIN/047028580X/homef.

## Reports Using Reporting Services

In the hours on using SPF 2010 with Office 2010 (and 2007/2003) products in this book, there are a couple of sections on creating reports on SharePoint Lists using Access 2010. That is a perfectly good method of creating reports and is perfect for reports that are regularly created by an administrator (or a user with suitable access rights).

Often, however, there is a demand within a company for reports-on-demand where any user in the network can go online, specify certain parameters to be applied to a report, and receive to his PC just that specific report. This kind of problem is usually solved by the use of Reporting Services. This is included in the commercial versions of SQL Server so most large- and medium-sized companies have the product available to them at no extra cost.

Setting up this product to work with SharePoint products is supported, but installation is rather complicated so that if you intend to look further at this kind of report generation, I suggest that you look for a specialist book that deals not just with SQL Server Reporting Services (there are many such books for different versions of SQL Server), but with the combination of SQL Server Reporting Services with SharePoint.

The one book at the moment that matches that requirement is Professional Microsoft SharePoint 2007 Reporting with SQL Server 2008 Reporting Services. As you can see, it's for SharePoint 2007; however, it does use (only) SQL Server 2008 Reporting Services, which is likely to be the version of Reporting services that you will be using with SPF 2010 (and SPS 2010). You can find that book at http://www.amazon.com/exec/obidos/tg/detail/-/0470481897/homef, but do look at my page with SharePoint 2010 books at http://wssv4faq.mindsharp.com/Lists/v4FAQ/%20Books.aspx to see if they have brought out a version of it for SharePoint 2010 by the time you read this hour.

## SharePoint Backup and Restore

SharePoint systems have always offered a vast array of different options for backup and restore using the product itself (various methods); using SharePoint Designer (various methods); using database software (to back up only the database); and techniques such as full-disk backup using third-party software. Some of these methods did backups of everything; some a site plus its subsites, and some just a single site.

It is also possible to use Save List as Template and Save Site as Template to do quick manual ad-hoc copies of Lists and Sites even if those techniques were designed to create models that could be reused elsewhere.

Although I had an hour on Backup and Restore in my equivalent WSS 3.0 book, I was never happy with it because I was aware that it covered only some of the options available. I also was fully aware that in my test installations for that book I used none of those techniques but made regular snapshots of the Virtual Machine in which I was running WSS 3.0 and also regularly copied the entire set of virtual machine files (including those snapshots) to offline locations (USB hard disks to be exact). As for the WSS FAQ sites that were run at hosting companies, I didn't have enough rights there to make use of backup techniques so, apart from relying to a certain extent on the hosts not to lose anything, I made irregular copies of my lists (typically after adding a lot of content) with Save List as Template.

As long as you are testing SPF 2010 to follow this book (and using your own installation of SPF 2010), there are the techniques I would recommend for you, too. Hopefully you are running in a VM because snapshots are a marvelous way of ensuring that you can go back to a particular point in time when things are messed up; however, even snapshots are lost if the disk crashes, so the occasional offline copies of the VMs can be useful, too.

But there are some of you reading this book who are about to be or already are administrators, and if not working in a large company (with dedicated backup staff), you are likely to be responsible for doing backups, too. For you I suggest reading the only book (there are two versions: one for 2007 that I have here on my bookshelf while I'm writing this, and one for 2010 that I hope is out by the time you need it) that concentrates entirely on the various alternatives that you have for SharePoint systems for doing backups so as not to lose content.

The title of the 2010 edition is rather scary: SharePoint 2010 Disaster Recovery Guide (I think “disaster recovery” is a bit excessive). Here's a link to it at Amazon U.S. at

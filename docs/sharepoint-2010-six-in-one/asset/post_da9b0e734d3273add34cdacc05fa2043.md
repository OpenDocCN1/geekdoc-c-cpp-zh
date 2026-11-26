
- Forms: The forms created and used by SharePoint lists can be readily extended, edited, and added to by using SPD. Users can create alternate new item forms that display only certain fields to the submitter — a significant enhancement over earlier versions of SharePoint and SPD.

- Workflows: One of the primary areas of functionality for SharePoint is business process automation or workflows. Though SharePoint makes a handful of workflows available out of the box, users often want more functionality. SPD allows users to create simple workflows based on “for this condition, do this action” that are not available elsewhere.

## Third-Party Add-Ons

As with many popular and established platforms, there is a healthy and expanding market for product add-ons. The unofficial message from Microsoft to partners and the marketplace is that where the product has functionality limitations, it expects partners to fill the gap as consumers identify their needs.

The easy and logical area for partners is custom Web Parts — the building blocks of pages. A number of companies offer a general collection of single or bundled Web Part packages that cover a wide variety of uses. Some “better together” products that integrate their solutions with SharePoint commonly offer Web Parts specific to their products.

Workflow is an area with only a few major players. The products offered by these companies fill the gap between what SharePoint Designer offers for workflow capabilities and what you can create with a fully customized solution. They offer more user-friendly interfaces for power users and business analysts to create workflows, while also offering additional conditions and actions to build more complicated processes.

For the IT professional group, a variety of tools and add-ons can be used to better manage the SharePoint environment. Many of these tools are offered by companies with a history for operational software that has expanded their product lines into the SharePoint space. Some functional examples are shown in Table 3-1.

## TABLE 3-1: Third-Party Software for SharePoint IT Professionals

| CATEGORY | BRIEF DESCRIPTION |
|---|---|
| Monitoring tools | Where tools in the past have allowed for network, database, and server monitoring, new tools offer SharePoint-specific information such as web application, site collection, and search information. |
| Backup and recovery | A number of solutions have been on the market for a while that offer server- and database-specific functionality. SharePoint-specific tools have been added to most vendor products for some time, adding SharePoint-specific database actions and site, list, and item capabilities for backup and restore capabilities. |
| Security management | With the potential complexity of permissions in SharePoint, several companies have produced solutions to view and manage user permissions in a consolidated interface rather than leaving users to dig through the environment manually. These companies also offer tools for adding, removing, and replicating users, which can be handy. |
| PowerShell cmdlets | PowerShell has become a much more important tool to manage and manipulate the SharePoint 2010 platform. Though there haven't been many commercial offerings, a wide range of cmdlets are available for download, configuration, and use. |

Finally, some companies offer additional site and list templates for getting started quickly when building specific solutions. Many of these templates are aligned with specific vertical market types and targeted to specific roles.

## SUMMARY

Plenty of good reasons exist to use SharePoint 2010 as a way to enhance how organizations function and do business day to day. This chapter has offered information on _why_ your organization might adopt it, and _how_ SharePoint would take your way of doing business to the next level. The chapter has also covered ways to measure success in your organization by implementing SharePoint 2010 in the most effective way possible.

With the tools, methods, and approaches described here, you should be able to start matching SharePoint 2010's capabilities with appropriate solutions in your organization. You should be able to understand these prospective SharePoint 2010 solutions and how they come together to shape a consolidated platform strategy. Finally, you should have a variety of methods that can be used to measure the improvements and successes delivered with SharePoint 2010 in your environment.

Now you're prepared to read the remaining chapters of this book to see in much greater detail how the tools Microsoft SharePoint 2010 offers can be used in your organization to make your business and your employees more productive.

## PART II

## Branding with SharePoint 2010

- CHAPTER 4: Master Pages
- CHAPTER 5: SharePoint Themes
- CHAPTER 6: Cascading Style Sheets and SharePoint

![](img/39df14430831d855c0b5afca90612649_96_0.png)

## Master Pages

### WHAT'S IN THIS CHAPTER?

- Why you should brand SharePoint 2010
- Defining SharePoint master pages
- How working with master pages has changed
- What to consider in designing a master page for SharePoint
- What is the Ribbon and how do I deal with it?
- What tool do I use for branding?

Branding, design, and look and feel are all terms commonly used to describe the way a website appears in a visual format. These terms are often used interchangeably and mean much the same thing. With SharePoint Server 2010, master pages are used to facilitate changes to the visual representation of your sites. But before you get to this chapter’s main topic of master pages, it’s essential that you understand branding and that we agree on just what it is. Then you can go ahead with determining which method of branding will work best for your SharePoint Server 2010 sites, and finally proceed with the discussion of master pages.

### WHAT IS BRANDING?

Whether you call it branding or design, it is all about perception. The design of a site is often developed from a company’s brand. Branding is a noun defined as “the promoting of a product or service by identifying it with a particular brand,” according to Webster’s Dictionary online.

Creating a brand is a method of creating a unique image that is identifiable by the public with a particular company or organization. This brand can be created through many avenues, including the Internet. A brand is composed of images, colors, logos, and fonts that make the viewer recognize the particular company or organization.

Branding is much more than just pretty colors and pictures, it is all about making sure that the total end-user experience from start to finish is exceptional. Branding involves a plan for colors, images, content, navigation, and functionality of your site whether it is an intranet, extranet, or public-facing site.

A good branding design will help you connect to your target prospects emotionally. This emotional response will help either increase or decrease your end-user adoption rates. Responses come from the first and last impressions of a SharePoint site; it all boils down to whether it looks nice and helps users achieve their goals.

Branding can also help you motivate the user and cement user loyalty. The end goal of branding is to help promote the company brand while also solving business problems for the company.

If you can achieve each of these branding goals, you will have worked to design and create sites that people will continue to use, thus increasing your end-user adoption.

### Why Do You Need to Brand SharePoint?

You may be asking why you need to create branding for SharePoint. Just as with traditional branding, you should look to brand SharePoint to create a positive impression on your end users. Branding should have a positive effect on the entire experience so that users will continue to use the site.

The branding of SharePoint can be either simple or complex depending on your needs. You can take a brand design for SharePoint in many directions — you can change the logo and colors of the site or you can do a complete branding redesign. You use the same methods to make all these changes to the design of SharePoint. There are many methods to brand SharePoint, the first and most powerful of which is branding SharePoint using the master page.

### Why Brand Using SharePoint Master Pages?

Using master pages in your branding design offers many advantages. Master pages provide designers and developers with a single platform to control many common elements like headers, footers, search, and navigation. Having these elements controlled on one page lets you cut down on the development and design overhead when a change is needed.

When working with SharePoint Server 2010, you'll use master pages to make significant layout changes to the core elements of the SharePoint site. The master page in SharePoint is the basic building block for all the main elements of your site. SharePoint master pages enable you to make changes to the navigation elements and many other out-of-the-box elements as well as add custom design components to your site.

The SharePoint master page combined with the page layout are the two main components for how a page is displayed. The master page controls the components that are standard on all pages, and the page layouts control the placement of the information on the page that is edited at a page level.

SharePoint master pages are similar to ASP.NET master pages, but with a few differences. For example, the biggest difference between a SharePoint master page and an ASP.NET master page is that you cannot nest SharePoint master pages.

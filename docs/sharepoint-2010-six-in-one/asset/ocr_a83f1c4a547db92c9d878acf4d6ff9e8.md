production. Some organizations like to have a waiting period between when code is deployed to test and when it is rolled out to production, to further safeguard the production environment.

Specific standards get to be a bit trickier to nail down because so many kinds of customizations can be done. For example, aside from being deployed both by a solution and feature, a branding customization is going be very different from a BDC connection to a database customization. Additional examples are highlighted throughout the rest of this chapter.

# Tools

The primary tools developers use with SharePoint are SharePoint Designer (SPD), Visual Studio 2010, and possibly a text editor. Each tool has its niche in the development process, with the line between SPD and Visual Studio moving back and forth depending on whom you are talking to. Some developers have found a good balance between the tools, whereas others have biases one way or the other, usually based on their individual skill set and comfort levels with each of the tools. Outside the standard tools, a range of utility applications is available as well, and some developers use these to enhance their workspace.

Other tools fall into something of a gray area for developers — areas where code can certainly be used, but doesn’t need to be. Applications like InfoPath fall into this category where simple digital forms can be created by end users dragging and dropping controls, but more complicated functionality requires development behind the scenes that quickly turns into efforts too complex to justify when better technologies or approaches are also available.

Finally, the reference material and sample code available online is extensive. Even Microsoft has already (early in the SharePoint product cycle) produced more content in MSDN and TechNet than it has in past versions of the product.

# INSTALLATION, CONFIGURATION, AND MIGRATION

Many organizations have existing pre-2010 SharePoint installations they want to migrate to the 2010 platform. A number of upgrade paths are available, each with its own pros and cons. This book won’t go into detail on the migration steps, but does review some of the topics that organizations should consider before proceeding with a migration effort.

# Migration Options

Two primary methods exist for migrating from SharePoint 2007 to SharePoint 2010: in-place and database-attach migrations. These are the approaches recognized and documented by Microsoft. Other variations and more manual and granular data migrations are possible, but are used in so few cases and in such specialized scenarios that they are not considered relevant methods.

The first step in preparing for an upgrade is choosing the appropriate migration approach. In some cases either approach may work just fine, in others there may be factors that eliminate one method or the other. If considering an in-place upgrade, is the hardware up to the requirements for 2010? In many scenarios this is not the case, which makes the decision easier for some.